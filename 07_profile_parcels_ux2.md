# 07 — Flavour 2: Profile parcels (UX 2.0)

UX 2.0 is the configuration model of current SD-WAN Manager releases (20.12+; this provider tests 20.15 and 20.18): **configuration groups** contain **feature profiles** (system, transport, service, cli, other, policy-object, application-priority, …) which contain **parcels** (called "features" in the GUI: banner, NTP, OSPF, LAN VPN, …). In this provider, each parcel type is a profile-parcel resource such as `sdwan_system_banner_feature` or `sdwan_transport_routing_ospf_feature`.

Profile parcels are by far the most common thing you will add or modify. This chapter dissects them completely.

Files for `name: System Banner`, `parcel_type: feature`:

```
gen/definitions/profile_parcels/system_banner.yaml
gen/models/profile_parcels/system_banner.json
internal/provider/model_sdwan_system_banner_feature.go
internal/provider/resource_sdwan_system_banner_feature.go
internal/provider/resource_sdwan_system_banner_feature_test.go
internal/provider/data_source_sdwan_system_banner_feature.go
internal/provider/data_source_sdwan_system_banner_feature_test.go
examples/resources/sdwan_system_banner_feature/{resource.tf,import.sh}
examples/data-sources/sdwan_system_banner_feature/data-source.tf
```

---

## 1. The UX 2.0 payload format ("optionType" format)

POST/PUT body:

```json
{
  "name": "MY_BANNER",
  "description": "...",
  "data": {
    "login": { "optionType": "global",   "value": "Authorized access only" },
    "motd":  { "optionType": "variable", "value": "{{motd_text}}" },
    "other": { "optionType": "default",  "value": "" }
  }
}
```

| `optionType` | Meaning | Terraform side |
|---|---|---|
| `global` | A constant value | `login = "..."` |
| `variable` | A device-specific variable, resolved per device in the configuration group (`{{var_name}}`) | `login_variable = "{{motd_text}}"` |
| `default` | Use the Manager's default | attribute left unset (null) |

GET response wraps everything in `payload`:

```json
{ "parcelId": "...", "payload": { "name": "...", "description": "...", "data": { ... } }, ... }
```

That's why `toBody` writes `data.` and `fromBody` reads `payload.data.`.

References to other parcels/objects use an extra level: `{"routePolicy": {"refId": {"optionType": "global", "value": "<uuid>"}}}`.

---

## 2. The JSON model (`gen/models/profile_parcels/*.json`)

The file is `{"request": <JSON Schema (draft 2019-09) of the POST body>}`. For banner:

```json
{
  "request": {
    "$schema": "http://json-schema.org/draft/2019-09/schema",
    "$id": "https://cisco.com/schema/profileparcel/sdwan/system/banner/post/request_schema.json",
    "title": "Banner Parcel Schema",
    "type": "object",
    "properties": {
      "name": { "type": "string", "pattern": "^[^&<>! \"]+$", "minLength": 1, "maxLength": 128 },
      "description": { "type": "string" },
      "data": {
        "type": "object",
        "properties": {
          "login": {
            "type": "object",
            "oneOf": [
              { "properties": { "optionType": {"type":"string","enum":["variable"]},
                                "value": {"type":"string","pattern":"^\\{\\{[.\\/\\[\\]a-zA-Z0-9_-]+\\}\\}$","minLength":1,"maxLength":128} } },
              { "properties": { "optionType": {"type":"string","enum":["global"]},
                                "value": {"type":"string","minLength":1,"maxLength":2048} } },
              { "properties": { "optionType": {"type":"string","enum":["default"]},
                                "value": {"type":"string","enum":[""]} } }
            ]
          },
          "motd": { ... }
        }
      }
    }
  }
}
```

**Where these files come from.** They are the parcel request schemas published by the Manager. On UX 2.0 Managers they are typically available from the parcel's schema endpoint, e.g. `GET /dataservice/v1/feature-profile/sdwan/system/banner/schema?schemaType=post`, and also ship in Cisco's API documentation/DevNet. Wrap the returned schema as `{"request": ...}`. Verify the exact URL for your parcel and release on your Manager. Bumping a resource to a new Manager release starts with replacing this file (chapter 15, tutorial 7).

Useful `jq` one-liners:

```bash
M=gen/models/profile_parcels/transport_routing_ospf.json
jq '.request.properties.data.properties | keys' $M                         # top-level data fields
jq '.request.properties.data.properties.routerId.oneOf[].properties.optionType.enum' $M   # option types
jq '.request.properties.data.properties.area.items.properties | keys' $M   # fields inside list items
jq '.. | objects | select(has("refId")) | keys' $M                         # where references live
```

---

## 3. From YAML to Go: attribute by attribute

### 3.1 The reference to the parent profile (always first)

```yaml
  - tf_name: feature_profile_id
    reference: true
    type: String
    mandatory: true
    description: Feature Profile ID
    example: f6dd22c8-0b4f-496c-9a0b-6813d1f8b8ac
    test_value: sdwan_system_feature_profile.test.id
```

- No `model_name` → not part of the body.
- `reference: true` → fills `%v` in `rest_endpoint: /v1/feature-profile/sdwan/system/%v/banner`:

```go
func (data SystemBanner) getPath() string {
	return fmt.Sprintf("/v1/feature-profile/sdwan/system/%v/banner", url.QueryEscape(data.FeatureProfileId.ValueString()))
}
```

- Import ID format becomes `"<parcel_id>,<feature_profile_id>"`.

### 3.2 A simple scalar with variable + default

YAML: `- model_name: login` (+ `example`). Augmentation finds `global` (string, 1–2048), `variable`, and `default` (`""`). Generated:

```go
// toBody
if !data.LoginVariable.IsNull() {
	if true {
		body, _ = sjson.Set(body, path+"login.optionType", "variable")
		body, _ = sjson.Set(body, path+"login.value", data.LoginVariable.ValueString())
	}
} else if data.Login.IsNull() {
	if true {
		body, _ = sjson.Set(body, path+"login.optionType", "default")
		body, _ = sjson.Set(body, path+"login.value", "")
	}
} else {
	if true {
		body, _ = sjson.Set(body, path+"login.optionType", "global")
		body, _ = sjson.Set(body, path+"login.value", data.Login.ValueString())
	}
}
```

The `if true {` lines are where `conditional_attribute` guards would be inserted (`buildConditionalLogic` returns an empty string when there are no conditions, so the template renders `if true`). Don't be confused by them.

```go
// fromBody
data.Login = types.StringNull()
data.LoginVariable = types.StringNull()
if t := res.Get(path + "login.optionType"); t.Exists() {
	va := res.Get(path + "login.value")
	if t.String() == "variable" {
		data.LoginVariable = types.StringValue(va.String())
	} else if t.String() == "global" {
		data.Login = types.StringValue(va.String())
	}
}
```

`default` from the API → both null → matches a config that doesn't set the attribute → no diff.

### 3.3 Integer with a non-empty default

From OSPF (`maxHold` → `spf_maximum_hold_time`, schema default `10000`):

```go
} else if data.SpfMaximumHoldTime.IsNull() {
	if true {
		body, _ = sjson.Set(body, path+"maxHold.optionType", "default")
		body, _ = sjson.Set(body, path+"maxHold.value", 10000)
	}
} else {
	body, _ = sjson.Set(body, path+"maxHold.optionType", "global")
	body, _ = sjson.Set(body, path+"maxHold.value", data.SpfMaximumHoldTime.ValueInt64())
}
```

Docs gain the bullet "Default value: `10000`" via `.AddDefaultValueDescription("10000")`.

Important: the provider does **not** use Terraform schema defaults. Null in Terraform = "default" in the API. That keeps state minimal and avoids diffs when the Manager changes a default — but it also means that if a user sets `spf_maximum_hold_time = 10000` explicitly, the payload says `global` 10000 (unless `dynamic_default: true`, which sends `default` when the value equals the default).

### 3.4 Attribute without a `default` option → required

If the schema has no `default` branch and the attribute isn't variable-only, augmentation sets `Mandatory = true` → `Required: true` in Terraform. Use `ignore_mandatory: true` or `optional: true` to override when you know the API accepts omission.

### 3.5 Attribute with **only** a default → fixed value

If the schema has a `default` branch but **no** `global` branch, the attribute can't be configured. Augmentation turns its default into a hard-coded `Value`; it's sent in every body and not exposed in Terraform (`{{- if not .Value}}` in the schema template). Use `write_as_default: true` to expose it anyway (sent as `optionType: default`).

### 3.6 References to other objects (`refId`)

```yaml
  - model_name: refId
    tf_name: route_policy_id
    data_path: [routePolicy]
    exclude_test: true
    example: 615d948f-34ee-4a2e-810e-a9bd8d3d48ec
```

Generated:

```go
if !data.RoutePolicyId.IsNull() {
	if true {
		body, _ = sjson.Set(body, path+"routePolicy.refId.optionType", "global")
		body, _ = sjson.Set(body, path+"routePolicy.refId.value", data.RoutePolicyId.ValueString())
	}
}
```

(No variable and no default branch → no `else`.) `exclude_test: true` because the referenced object doesn't exist in the generic test config; add it in `test_prerequisites` and use `test_value` if you want it tested.

### 3.7 Nested lists

```yaml
  - model_name: redistribute
    tf_name: redistributes
    attributes:
    - model_name: protocol
      id: true
      example: static
    - model_name: dia
      tf_name: nat_dia
      example: true
    - model_name: refId
      tf_name: route_policy_id
      data_path: [routePolicy]
      exclude_test: true
      example: 615d948f-34ee-4a2e-810e-a9bd8d3d48ec
```

Generated Go type:

```go
type TransportRoutingOSPFRedistributes struct {
	Protocol         types.String `tfsdk:"protocol"`
	ProtocolVariable types.String `tfsdk:"protocol_variable"`
	NatDia           types.Bool   `tfsdk:"nat_dia"`
	NatDiaVariable   types.String `tfsdk:"nat_dia_variable"`
	RoutePolicyId    types.String `tfsdk:"route_policy_id"`
}
// parent struct field:
Redistributes []TransportRoutingOSPFRedistributes `tfsdk:"redistributes"`
```

`toBody` builds an empty array then appends each item:

```go
if true {
	body, _ = sjson.Set(body, path+"redistribute", []interface{}{})
	for _, item := range data.Redistributes {
		itemBody := ""
		... per-attribute variable/default/global logic into itemBody ...
		body, _ = sjson.SetRaw(body, path+"redistribute.-1", itemBody)
	}
}
```

Inside list items, attributes **without** a default skip the `else default` branch (nothing is sent when null).

### 3.8 How `fromBody` keeps list order stable (`id: true`) — the most important subtlety

APIs often return list items in a different order than they were sent. If `Read` stored them in API order, the user would see a perpetual diff. So `fromBody(ctx, res, fullRead)`:

1. Saves the prior state list: `oldRedistributes := data.Redistributes`.
2. Parses the API list into a new slice.
3. If `!fullRead` (normal refresh), **re-orders** the new items to follow the old order, matching items by the `id: true` attributes (or their `_variable` twins), then appends unmatched items at the end:

```go
if !fullRead && data.Redistributes != nil {
	resultRedistributes := make([]TransportRoutingOSPFRedistributes, 0, len(data.Redistributes))
	matchedRedistributes := make([]bool, len(data.Redistributes))
	for _, oldItem := range oldRedistributes {
		for ni := range data.Redistributes {
			if matchedRedistributes[ni] { continue }
			keyMatch := true
			if keyMatch && (oldItem.ProtocolVariable.ValueString() != "" || data.Redistributes[ni].ProtocolVariable.ValueString() != "") {
				if oldItem.ProtocolVariable.ValueString() != data.Redistributes[ni].ProtocolVariable.ValueString() { keyMatch = false }
			} else if keyMatch {
				if oldItem.Protocol.ValueString() != data.Redistributes[ni].Protocol.ValueString() { keyMatch = false }
			}
			if keyMatch {
				matchedRedistributes[ni] = true
				resultRedistributes = append(resultRedistributes, data.Redistributes[ni])
				break
			}
		}
	}
	for ni := range data.Redistributes {
		if !matchedRedistributes[ni] {
			resultRedistributes = append(resultRedistributes, data.Redistributes[ni])
		}
	}
	data.Redistributes = resultRedistributes
}
```

Rules of thumb:
- **Always mark at least one attribute per list with `id: true`**, choosing something unique per item (`protocol`, `ipAddress`, `aNum`, `name`, `vpnId`). Without any `id`, every item "matches" the first one and order instability returns.
- Combined keys: mark several attributes `id: true`; all must match.
- If the API omits the key in responses for some items, use `positional_fallback: true`.
- During **import** (`fullRead == true`) there is no prior state, so the API order is used as is.

### 3.9 Encrypted values in lists

For secrets the Manager returns masked (`$CRYPT_CLUSTER$…`). With `encrypted: true` (and/or `write_only_tf`), generated `fromBody` refuses to put ciphertext in state on refresh:

```go
} else if t.String() == "global" {
	// Masked secrets returned by the Manager must never be written into state.
	if fullRead || !helpers.IsEncryptedValue(va.String()) {
		cItem.MessageDigestKey = types.StringValue(va.String())
	}
}
```

…and the re-ordering pass copies the old cleartext from the matched prior item. On import (`fullRead`) the ciphertext *is* stored (there's nothing better), and the user's first apply re-sends the cleartext.

---

## 4. Resource CRUD (generated)

| Method | Call | Details |
|---|---|---|
| `Create` | `POST getPath()` | `id = res.parcelId` (or `id_attribute`), `version = 0`, saves plan. Copies write-only values from config first (if any). Resets import flag. |
| `Read` | `GET getPath()/<id>` | `error.message == "Invalid feature Id"` → `RemoveResource`. `fromBody(ctx, res, imp)` where `imp` is the private import flag (or always `true` with `full_update`). |
| `Update` | `PUT getPath()/<id>` | `version = state.version + 1` on every update. If write-only secrets exist: skip the PUT when `JSONEqual(plan.toBody, state.toBody)` (moving `x` → `x_wo` is a no-op) to avoid a version bump that would redeploy every device. |
| `Delete` | `DELETE getPath()/<id>` | |
| `ImportState` | — | ID `"<parcel_id>,<ref1>,..."` split by commas into `id` and each `reference` attribute; sets the import flag. |

Version-gated parcels (any `MinVersion` condition, `variable_min_version` or `version_defaults`) build the body with the Manager version:

```go
ver := version.Must(version.NewVersion(r.client.ManagerVersion))
body := plan.toBody(ctx, ver)
```

### Why parcel `version` bumps on every update

Configuration groups (`sdwan_configuration_group`, generic) take `feature_versions = [sdwan_system_banner_feature.x.version, ...]`. Any parcel change → unknown version → the group's computed `version` changes → `sdwan_configuration_group_devices` sees `configuration_group_version` change → re-deploys devices in the same apply. Chapter 08 and 10 detail the group side.

---

## 5. The parcel data source

Generated `data_source_sdwan_system_banner_feature.go`:

- Schema: every attribute `Computed`; `feature_profile_id` `Required`; `id` and `name` `Optional + Computed`.
- `ConfigValidators`: `datasourcevalidator.ExactlyOneOf(path.MatchRoot("id"), path.MatchRoot("name"))` (unless `no_data_source_name_query`).
- `Read`: if `name` is given, `GET getPath()` (list) and find `payload.name == name` → `parcelId`; then `GET getPath()/<id>` and `fromBody(ctx, res, true)`.

```hcl
data "sdwan_system_banner_feature" "example" {
  name               = "MY_BANNER"
  feature_profile_id = sdwan_system_feature_profile.sys.id
}
```

---

## 6. The parcel acceptance test

Generated `resource_sdwan_system_banner_feature_test.go`:

```go
func TestAccSdwanSystemBannerProfileParcel(t *testing.T) {
	if os.Getenv("SDWAN_2015") == "" && os.Getenv("SDWAN_2018") == "" {
		t.Skip("skipping test, set environment variable SDWAN_2015 or SDWAN_2018")
	}
	var checks []resource.TestCheckFunc
	checks = append(checks, resource.TestCheckResourceAttr("sdwan_system_banner_feature.test", "login", "My login banner"))
	checks = append(checks, resource.TestCheckResourceAttr("sdwan_system_banner_feature.test", "motd", "My motd banner"))
	resource.Test(t, resource.TestCase{
		PreCheck:                 func() { testAccPreCheck(t) },
		ProtoV6ProviderFactories: testAccProtoV6ProviderFactories,
		Steps: []resource.TestStep{
			{ Config: testAccSdwanSystemBannerPrerequisitesProfileParcelConfig + testAccSdwanSystemBannerProfileParcelConfig_minimum() },
			{ Config: testAccSdwanSystemBannerPrerequisitesProfileParcelConfig + testAccSdwanSystemBannerProfileParcelConfig_all(), Check: resource.ComposeTestCheckFunc(checks...) },
		},
	})
}
```

- Gated by `test_tags`.
- Step 1 "minimum": only mandatory attributes (`minimum_test_value` when given).
- Step 2 "all": every attribute not `exclude_test`, with `example`/`test_value`; checks each value.
- Prerequisites come from `test_prerequisites`.
- The parcel data source test (`data_source_sdwan_system_banner_feature_test.go`) has an extra section, `testAccDataSourceByNameConfig`, that looks the parcel up by `name` as well as by `id`.

---

## 7. A full worked example: what `sdwan_transport_routing_ospf_feature` users write

```hcl
resource "sdwan_transport_feature_profile" "tp" {
  name        = "TRANSPORT_FP"
  description = "Transport"
}

resource "sdwan_transport_routing_ospf_feature" "ospf" {
  name                  = "OSPF_1"
  feature_profile_id    = sdwan_transport_feature_profile.tp.id
  router_id             = "1.2.3.4"
  reference_bandwidth   = 101
  spf_maximum_hold_time = 10000
  redistributes = [{
    protocol = "static"
    nat_dia  = true
  }]
  areas = [{
    area_number = 0
    interfaces = [{
      name                       = "GigabitEthernet1"
      message_digest_key_id      = 7
      message_digest_key_wo      = var.ospf_md5     # write-only, never in state
      message_digest_key_wo_version = 1
    }]
  }]
}
```

Map each line back to a YAML attribute and to `toBody` code — that exercise is the fastest way to internalise this chapter.

---

## 8. Checklist for a new or changed parcel

- [ ] JSON model present/updated in `gen/models/profile_parcels/`.
- [ ] `rest_endpoint` correct, `%v` count = number of `reference` attributes.
- [ ] `parcel_type` correct (`feature` / `policy` / `policy_object`).
- [ ] `doc_category` set for `feature` parcels (policies/policy objects are categorised automatically).
- [ ] Every list has an `id: true` attribute.
- [ ] Secrets: `sensitive: true` (+ `encrypted`/`write_only_tf` as appropriate).
- [ ] `example` values valid on a real Manager; `exclude_test` for non-existent UUIDs.
- [ ] `test_tags` and `test_prerequisites`.
- [ ] `make gen NAME="..."`, `go build .`, acceptance test, `CHANGELOG.md`.
