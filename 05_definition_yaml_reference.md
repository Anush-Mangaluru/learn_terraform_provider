# 05 — Definition YAML reference

This is the complete reference of every key you can put in a definition file under `gen/definitions/**`. The authoritative, CI-enforced list is `gen/schema/schema.yaml` (validated with `yamale` in CI). The Go struct that receives the values is `YamlConfig` / `YamlConfigAttribute` in `gen/generator.go`.

Columns: **FT** = feature templates, **PP** = profile parcels, **GEN** = generic. ✔ = meaningful, (✔) = accepted but rarely used, — = ignored.

---

## 1. Minimal examples, one per flavour

### Feature template (`gen/definitions/feature_templates/cisco_banner.yaml`)

```yaml
---
name: Cisco Banner
minimum_version: 15.0.0
attributes:
  - model_name: login
    example: My Login Banner
  - model_name: motd
    example: My MOTD Banner
```

Everything else (type `String`, length 1–2048, `_variable` twin, optional, description) comes from `gen/models/feature_templates/cisco_banner.json`.

### Profile parcel (`gen/definitions/profile_parcels/system_banner.yaml`)

```yaml
---
name: System Banner
rest_endpoint: /v1/feature-profile/sdwan/system/%v/banner
minimum_version: 20.15.0
test_tags: [SDWAN_2015, SDWAN_2018]
parcel_type: feature
doc_category: Features - System
attributes:
  - tf_name: feature_profile_id
    reference: true
    type: String
    mandatory: true
    description: Feature Profile ID
    example: f6dd22c8-0b4f-496c-9a0b-6813d1f8b8ac
    test_value: sdwan_system_feature_profile.test.id
  - model_name: login
    example: My login banner
  - model_name: motd
    example: My motd banner

test_prerequisites: |
  resource "sdwan_system_feature_profile" "test" {
    name = "TF_TEST"
    description = "Terraform test"
  }
```

### Generic (`gen/definitions/generic/tag.yaml`)

```yaml
---
name: Tag
rest_endpoint: /v1/tags
minimum_version: 20.15.0
id_attribute: id
doc_category: Inventory
test_tags: [SDWAN_2015, SDWAN_2018]
attributes:
  - model_name: name
    mandatory: true
    type: String
    requires_replace: true
    description: Tag name
    example: TAG_1
  - model_name: description
    tf_name: description
    mandatory: true
    type: String
    requires_replace: true
    description: Tag description
    example: My tag
  - model_name: tagAssociation
    tf_name: devices
    type: Set
    element_type: String
    description: List of associated devices
    example: C8K-40C0CCFD-9EA8-2B2E-E73B-32C5924EC79B
    test_value: '["C8K-40C0CCFD-9EA8-2B2E-E73B-32C5924EC79B", "C8K-E94D7B88-4B9E-3323-C6C3-F29079FAAC3B"]'
```

Note how the generic definition spells out `type`, `mandatory` and `description` — there is no JSON model to infer them from.

---

## 2. Resource-level keys

| Key | FT | PP | GEN | Meaning and effect on generated code |
|---|---|---|---|---|
| `name` | ✔ | ✔ | ✔ | **Required.** Human name. Drives file names (`snakeCase`), Go type names (`camelCase`), Terraform type name, `make gen NAME=...` and `make test NAME=...`. |
| `model` | ✔ | ✔ | — | File name (without `.json`) of the JSON model in `gen/models/<flavour>/`. Default `snakeCase(name)`. Use when several definitions share one model or the name differs. |
| `rest_endpoint` | — | ✔ | ✔ | API path relative to `/dataservice`. `%v`/`%s` placeholders are filled, **in order**, from `reference: true` attributes (URL-escaped). Generic paths usually end with `/` because the ID is appended directly (`getPath() + url.QueryEscape(id)`); parcel paths don't, because the template adds `"/" + id`. |
| `get_rest_endpoint` | — | — | ✔ | Override path for `Read` (GET). |
| `post_rest_endpoint` | — | — | ✔ | Override path for `Create` (POST). |
| `minimum_version` | ✔ | ✔ | ✔ | Minimum Manager version. Feature templates send it as `templateMinVersion`; for all flavours it's appended to the resource description (`Minimum SD-WAN Manager version: 20.15.0`). It is documentation, not an enforced check. |
| `ds_description` / `res_description` | ✔ | ✔ | ✔ | Override default descriptions (rendered in docs). |
| `doc_category` | ✔ | ✔ | ✔ | Registry docs sub-category (e.g. `Features - System`, `(Classic) Feature Templates`, `Inventory`). Applied by `gen/doc_category.go`. Generic templates also use it: a category **starting with `(Classic)`** means "UX 1.0" for `isUx20Feature`. |
| `parcel_type` | — | ✔ | — | `feature` → suffix `_feature`; `policy` → `_policy`; `policy_object` → no suffix. Also used in descriptions ("Feature", "Policy"). |
| `id_attribute` | — | ✔ | ✔ | Path in the **POST response** where the new ID is. Parcels default to `parcelId`. Generic resources need either this or `id_from_query_path` or `remove_id`. Can be nested, e.g. `created.0.uuid`. |
| `id_from_query_path` | — | — | ✔ | When POST returns no ID: after POST, `GET getPath()` and find the item in array `<id_from_query_path>` whose `id: true` attribute equals the planned value. (e.g. `sdwan_scope`: `id_from_query_path: data`.) |
| `id_from_query_path_attribute` | — | — | ✔ | Name of the ID field inside the found item (default `id`). |
| `remove_id` | — | — | ✔ | Resource has no ID in URLs (singletons / settings). The ID becomes a fixed string `snakeCase(name)`; GET/PUT/DELETE go to `getPath()` without ID. |
| `has_version` | — | — | ✔ | Add a computed `version` attribute: `0` on create, `+1` on each update. Other resources reference it to propagate changes. (Parcels and feature templates always have `version`.) |
| `type_value` | — | (✔) | ✔ | Generic: adds a computed read-only `type` attribute with this value and sends it in the body (e.g. `type_value: appRoute` for policy definitions). Parcels: added to the body. |
| `root_element` | — | — | ✔ | Path under which all attributes are nested in the payload. |
| `feature_template_is_global` | ✔ | — | — | Send `"isGlobal": true` (e.g. `cisco_sig_credentials`). |
| `skip_templates` | ✔ | ✔ | ✔ | List of template file names to skip (substring match against the template path). Common: `["model.go", "resource.go"]` for partly hand-written resources. Skipping `resource.go`/`data_source.go` also unregisters it in `provider.go` (generic). |
| `no_resource` | — | — | ✔ | Data source only (also not registered as resource). |
| `no_data_source` | — | — | ✔ | Resource only. |
| `no_import` | — | — | ✔ | No `ImportState`, no `import.sh`. |
| `no_delete` | — | — | ✔ | `Delete` only removes from state (API has no DELETE). |
| `data_source_name_query` | — | — | ✔ | Generic data source can be looked up by `name` (resolves via list endpoint) in addition to `id`. |
| `list_id_attribute` | — | — | ✔ | With `data_source_name_query`: key of the ID in list responses (e.g. feature profiles use `profileId`). |
| `no_data_source_name_query` | — | ✔ | — | Parcel data source supports only `id` (for singleton parcels without a list endpoint). |
| `data_source_filters` | — | — | ✔ | Client-side filters for list-returning generic data sources (`tf_name`, `model_name`, `list_attribute`, `type: String|Set`, `item_attribute`). |
| `get_before_delete` | — | — | ✔ | Do a `GET getPath()` before DELETE (works around an API reference-count bug). |
| `delete_mutex` / `create_mutex` | — | — | ✔ | Serialise DELETE / POST across resources using the shared `UpdateMutex`. |
| `full_update` | — | ✔ | — | `Read` always calls `fromBody(..., fullRead=true)`: no list re-ordering/encrypted-restore. For parcels that are fully replaced on update (policy objects). |
| `test_tags` | ✔ | ✔ | ✔ | Env vars gating the acceptance test: test runs only if **one** of them is set (e.g. `SDWAN_2015=1`). |
| `test_prerequisites` | ✔ | ✔ | ✔ | HCL prepended to every test config (parent feature profile, referenced objects…). |
| `skip_minimum_test` | ✔ | ✔ | ✔ | Don't generate the "minimum attributes" test step. |
| `attributes` | ✔ | ✔ | ✔ | The attribute list (section 3). |

---

## 3. Attribute-level keys

### 3.1 Identity and mapping

| Key | Meaning |
|---|---|
| `model_name` | Field name in the API payload (and in the JSON model). Omit for Terraform-only attributes (`tf_only`) and URL references. |
| `tf_name` | Terraform attribute name. Default `snakeCase(model_name)`. Use to make names friendlier (`rfc1583` → `rfc_1583_compatible`) or plural for lists (`redistribute` → `redistributes`). |
| `response_model_name` | Field name when **reading** differs from writing (e.g. feature profiles POST `name` but list/GET returns `profileName`). |
| `data_path` | List of path segments from the parent to the field: `data_path: [routePolicy]` + `model_name: refId` ⇒ payload `routePolicy.refId`. Also used to disambiguate non-unique keys in FT models. |
| `response_data_path` | Same as `data_path` but for reading. |
| `type` | `String`, `Int64`, `Float64`, `Bool`, `List`, `Set`, `StringInt64` (Terraform string, payload number), and for generic version tracking: `Version` (single Int64), `Versions` (list of Int64, parallel to a list of IDs), `VersionString`. Inferred for FT/PP; **required for GEN**. |
| `element_type` | `String` or `Int64` for `List`/`Set` of primitives. Absent ⇒ list/set of nested objects (`attributes:` required). |
| `attributes` | Nested attributes for a `List`/`Set` of objects. Recursive. |
| `object_type` | FT only: override `object` / `tree` / `list`. |
| `keys` | FT only: primary keys of a list (`vipPrimaryKey`). Usually inferred. |
| `id` | Marks the attribute as (part of) the **identity of a list item**. `fromBody` uses it to re-order items read from the API to match prior state (no spurious diffs when the API re-orders), and to match items for version tracking. Top-level `id: true` is used by `id_from_query_path`. Secrets may never be `id: true` (generator panics). |
| `reference` | The attribute fills a `%v` placeholder in `rest_endpoint` (parent IDs like `feature_profile_id`). Also forms the import ID: `"<id>,<ref1>,<ref2>"`. Mandatory references are usually also `mandatory: true`. |
| `query_param` | GEN data sources: attribute is sent as a URL query parameter (e.g. `sdwan_device` filters by `serial_number`/`name`). |
| `tf_only` | Exists only in Terraform, never sent in the payload (e.g. `configuration_group_version`, `*_wo_version`, `Version` trackers). |
| `value` | **Hard-coded** payload value; the attribute is **not** exposed in Terraform. PP: also produced automatically when the schema only allows a default. |
| `value_type` | Type override for a hard-coded `value`. |
| `model_type_string` | Send the value as a JSON string even if the Terraform type is a number/bool. |
| `bool_empty_string` | Express `true` as `""` in the payload (some classic policy APIs). |
| `no_option_type` | PP: send a bare value instead of `{"optionType":"global","value":...}`. |
| `element_option_type` | PP: each element of a primitive list is itself `{optionType, value}`. |
| `node_only_container` | FT: a node-only element that's also a container. |
| `no_augment_config` | Skip augmentation from the JSON model for this attribute (write everything by hand). |

### 3.2 Requiredness and Terraform behaviour

| Key | Meaning |
|---|---|
| `mandatory` | `Required: true` in the schema (inferred for FT/PP when the API has no default/ignore option). |
| `optional` | Force `Optional` even if `mandatory` was inferred. |
| `ignore_mandatory` | PP: ignore the schema's "no default ⇒ mandatory" inference. |
| `requires_replace` | Adds `RequiresReplace()` plan modifier: changing it destroys and re-creates. |
| `variable` | Generate a `<tf_name>_variable` twin (device variable name). Inferred for FT/PP. |
| `variable_min_version` | Only the `_variable` twin is gated to Managers ≥ this version (the value itself is not). |
| `requires_const_and_var` | FT: send both constant and variable fields. |

### 3.3 Validation and documentation

| Key | Effect |
|---|---|
| `description` | `MarkdownDescription`. PP: the JSON schema's description **wins**; YAML is the fallback. FT: YAML wins over `details`. |
| `example` | Value used in the generated `examples/.../resource.tf` **and** in the "all attributes" acceptance test (unless `test_value` is set). Strings are quoted automatically. |
| `enum_values` | `stringvalidator.OneOf(...)` + "Choices: …" in docs. |
| `ignore_enum` | Don't generate the `OneOf` validator (enum in schema is not exhaustive). |
| `min_int`/`max_int`, `int_ranges` | `int64validator.Between/AtLeast/AtMost` or `Any(Between...)`. |
| `min_float`/`max_float` | `float64validator.Between`. |
| `string_min_length`/`string_max_length`, `string_patterns` | `stringvalidator.LengthBetween/AtLeast/AtMost`, `RegexMatches`. |
| `min_list`/`max_list` | `listvalidator`/`setvalidator.SizeAtLeast/SizeAtMost`. |

### 3.4 Defaults and payload inclusion

| Key | Effect in `toBody` |
|---|---|
| `default_value` | PP: when the attribute is null, send `{"optionType":"default","value":<default_value>}`; docs gain the bullet "Default value: `…`". FT: default used with `ignore`/defaults. |
| `default_value_present` | PP: schema has a `default` option (set by augmentation; set manually for GEN-like behaviour). |
| `default_value_empty_string` | PP: default is `""`. |
| `dynamic_default` | PP: if the user's value **equals** the default, send `optionType: default` instead of `global`. |
| `include_default_option` | Always include the default option type when null. |
| `version_defaults` | List of `{min_version, value}`: the default sent when null depends on the Manager version (`helpers.DefaultForVersion`). E.g. IPSec `shutdown` default changed to `false` in 20.18.5. |
| `write_as_default` | PP: schema has no `global` option (only `default`/`variable`), but expose the attribute anyway and send it as `default`. |
| `always_include` | Emit even when null (as empty/default). |
| `always_include_parent` | Emit the parent container even when null. |
| `force_include` | Always emit: lists as `{optionType:"global", value:[]}`; scalars as `{optionType:"global"}`. |
| `exclude_null` | Don't emit when null (set automatically inside `oneOf` alternatives). |
| `exclude_ignore` | FT: don't emit at all when `vipType` would be `ignore`. |
| `conditional_attribute` | Emit only when a condition holds (other attribute equal/not equal/contains/null, or Manager `MinVersion`). Supports `operator: and|or`, `negate`, nested `and`. Also documented automatically. |
| `conditional_list_length` | Emit only if the referenced list is non-empty. |
| `priority_order_always` | FT: always send `priority-order`. |
| `include_variable_check` | FT: in `fromBody`, accept both `variableName` and `variable` vipTypes. |
| `reset_container_if_ignore` | FT: reset the container on read if vipType is `ignore`. |
| `positional_fallback` | PP: if key matching of list items fails on refresh, match by index. |
| `optional_null_empty` | PP: on refresh, treat API `[]` as null when the user didn't set it (prevents perpetual diff). |

### 3.5 Secrets

| Key | Read behaviour | Display | State | Notes |
|---|---|---|---|---|
| `sensitive` | normal | redacted (`Sensitive: true`) | stored | Excluded from examples/tests |
| `write_only` | **not read back** (API never returns it) | — | stored | Value kept from plan |
| `encrypted` | read on import; on refresh **prior state value restored** if API returns masked ciphertext (`$CRYPT…`) | — | stored | For secrets returned masked |
| `write_only_tf` | expands into `x` (legacy), `x_wo` (Terraform write-only), `x_wo_version` | — | `x_wo` never stored | Requires `sensitive`, String only, not under a Set; generates `ValidateConfig` |

See chapter 10 for the full story.

### 3.6 Tests

| Key | Effect |
|---|---|
| `test_value` | Raw HCL used in tests instead of `example` (references like `sdwan_system_feature_profile.test.id`, lists `'["a","b"]'`). |
| `secondary_test_value` | Second value for list-item tests. |
| `minimum_test_value` | Value used for this attribute in the "minimum" test (mandatory attributes). |
| `exclude_test` | Not in tests nor examples (e.g. UUIDs of objects that don't exist in the lab). |
| `exclude_example` | Not in the docs example (still tested). |
| `test_tags` | Attribute is included in the test config only if one of these env vars is set (e.g. new 20.18 attributes: `test_tags: [SDWAN_2018]`). |

---

## 4. `conditional_attribute` grammar

```yaml
conditional_attribute:
  operator: or            # optional: and (default) | or — joins top-level conditions
  conditions:
    - name: gateway       # tf_name of a sibling attribute (snake-cased automatically)
      value: nextHop      # compare value; empty string means "is null"
      type: String        # String (default) | Bool | StringContains | MinVersion
      negate: false       # invert
      and:                # optional nested AND group → enables OR-of-ANDs
        - name: other
          value: x
```

Real examples:

```yaml
# service_lan_vpn.yaml — only send next-hop fields when gateway == nextHop
conditional_attribute:
  conditions:
    - name: gateway
      value: nextHop

# application_priority_traffic_policy.yaml — only send to Managers >= 20.18.1
conditional_attribute:
  conditions:
    - type: MinVersion
      value: 20.18.1
```

Generated guard (MinVersion): `ver.GreaterThanOrEqual(version.Must(version.NewVersion("20.18.1")))`; docs gain ", Attribute conditional on SD-WAN Manager version `20.18.1` or higher".

---

## 5. `version_defaults` example

```yaml
# service_lan_vpn_interface_ipsec.yaml
  - model_name: shutdown
    example: true
    # SD-WAN Manager 20.18.5 changed the default to false and rejects true
    version_defaults:
      - min_version: 20.18.5
        value: false
```

When `shutdown` is null, `toBody` sends `helpers.DefaultForVersion(ver, <schema default>, helpers.VersionDefault{MinVersion: "20.18.5", Value: false})`.

---

## 6. Naming and style conventions in definitions

- Plural `tf_name` for lists (`redistributes`, `areas`, `ranges`).
- `_id` suffix for references to other objects (`route_policy_id`, `feature_profile_id`), `_ids` for lists of IDs.
- Use `example` values that are valid on a real Manager, because they become acceptance-test values.
- Mark UUIDs of objects that don't exist in the test lab with `exclude_test: true`, or create them in `test_prerequisites` and use `test_value`.
- New attributes for a newer Manager release: `test_tags: [SDWAN_2018]` (and often a `MinVersion` condition).
- Keep definitions sorted by API order; the generated schema and docs follow definition order.

---

## 7. Validating your YAML locally

```bash
pip install yamale
yamale -s gen/schema/schema.yaml gen/definitions/
```

CI runs exactly this before generating. Typical failures: a typo'd key (`requires_replac`), wrong type (`min_int: "5"`), or a new key you added to the generator but not to `schema.yaml`.
