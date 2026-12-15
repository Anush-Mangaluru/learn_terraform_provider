# 08 — Flavour 3: Generic resources

"Generic" is everything that is neither a classic feature template nor a profile parcel: classic policy objects and definitions (`sdwan_site_list_policy_object`, `sdwan_route_policy_definition`, `sdwan_centralized_policy`), device templates (`sdwan_feature_device_template`, `sdwan_cli_device_template`), UX 2.0 containers (`sdwan_system_feature_profile`, `sdwan_configuration_group`, `sdwan_policy_group`, `sdwan_topology_group`), "associate" resources that link two parcels, inventory (`sdwan_tag`, `sdwan_device`, `sdwan_vedge_inventory`), `sdwan_scope`, and more. There are 113 generic definitions.

Generic definitions have **no JSON model**. You describe every attribute explicitly. In exchange, they are the most flexible flavour.

---

## 1. What you must spell out (vs parcels)

| Concern | Parcels | Generic |
|---|---|---|
| Attribute `type` | inferred | **required** |
| `mandatory` | inferred | explicit |
| `description` | inferred | explicit (shows in docs) |
| Validators (enums, ranges, lengths) | inferred | explicit (`enum_values`, `min_int`, …) |
| Payload wrapping | `{"optionType","value"}` | **raw JSON values** at `model_name`/`data_path` |
| ID after create | `parcelId` | `id_attribute`, or `id_from_query_path`, or `remove_id` |
| Version | always | only with `has_version: true` |
| Change detection | always PUT + `version++` | PUT only if `hasChanges` |

---

## 2. Anatomy of a simple generic resource: `sdwan_tag`

Definition:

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

Generic `toBody` writes raw values:

```go
// sketch of what the generic template emits for these attributes
if !data.Name.IsNull() {
	body, _ = sjson.Set(body, "name", data.Name.ValueString())
}
if !data.Devices.IsNull() {
	var values []string
	data.Devices.ElementsAs(ctx, &values, false)
	body, _ = sjson.Set(body, "tagAssociation", values)
}
```

(`sdwan_tag` itself is a **hybrid** — its `toBody`/`fromBody` and CRUD were taken over by hand to manage device association separately; see chapter 09. It's still a good example of the definition style.)

---

## 3. Generic CRUD (generated) — the switches that change it

From `gen/templates/generic/resource.go`:

### Create

```gotemplate
body := plan.toBody(ctx)                       // or toBody(ctx, ver) if version-gated
{{if .CreateMutex}} r.updateMutex.Lock() {{end}}
res, err := r.client.Post({{if .PostRestEndpoint}}"{{.PostRestEndpoint}}"{{else}}plan.getPath(){{end}}, body)
{{if .CreateMutex}} r.updateMutex.Unlock() {{end}}
...
{{- if not .RemoveId}}
	{{- if .IdAttribute}}
	plan.Id = types.StringValue(res.Get("{{.IdAttribute}}").String())
	{{- else if .IdFromQueryPath}}
	res, err = r.client.Get(plan.getPath())
	plan.Id = types.StringValue(res.Get("{{.IdFromQueryPath}}.#(<idModelName>==\""+ plan.<IdField>.ValueString() +"\").{{or .IdFromQueryPathAttribute "id"}}").String())
	{{- end}}
{{- else}}
	plan.Id = types.StringValue("{{snakeCase .Name}}")
{{- end}}
{{- if .HasVersion}} plan.Version = types.Int64Value(0) {{end}}
{{- if .TypeValue}}  plan.Type = types.StringValue("{{.TypeValue}}") {{end}}
```

Three ID strategies:

| Strategy | YAML | When |
|---|---|---|
| ID in POST response | `id_attribute: id` (or `parcelId`, `profileId`, `created.0.uuid`, …) | Most modern endpoints |
| ID must be looked up | `id_from_query_path: data` + an attribute with `id: true` (+ `id_from_query_path_attribute`) | POST returns nothing useful; e.g. `sdwan_scope` finds `data[?name==<name>].id` |
| No ID (singleton) | `remove_id: true` | Settings-like endpoints; `id` = `"<snake_name>"`, URLs without ID |

### Read

```go
res, err := r.client.Get(state.getPath() + url.QueryEscape(state.Id.ValueString()))   // or get_rest_endpoint
if strings.Contains(res.Get("error.message").String(), "Failed to find specified resource") ||
   strings.Contains(..., "Invalid template type") || strings.Contains(..., "Template definition not found") ||
   strings.Contains(..., "Invalid Profile Id") || strings.Contains(..., "Invalid feature Id") ||
   strings.Contains(..., "Invalid config group passed") {
	resp.State.RemoveResource(ctx)
	return
}
...
state.fromBody(ctx, res)
// for classic resources with versions/type: if importing → state.processImport(ctx)
```

**Note the ID concatenation: `getPath() + id` with no slash.** That's why generic `rest_endpoint`s usually end with `/` (e.g. `/v1/resource-domain/`, `/v1/feature-profile/sdwan/system/`).

If an API returns a *different* "not found" message, the resource will error instead of being re-created. Add the message to the list in the template (affects all generic resources) or customise the `read` section of that one resource.

### Update

```go
if plan.hasChanges(ctx, &state) {
	body := plan.toBody(ctx)
	r.updateMutex.Lock()
	res, err := r.client.Put(plan.getPath() + url.QueryEscape(plan.Id.ValueString()), body)
	r.updateMutex.Unlock()
	if err != nil {
		if strings.Contains(res.Get("error.message").String(), "Failed to acquire lock") { → warning
		} else if strings.Contains(..., "Template locked in edit mode") { → warning
		} else { → error }
	}
} else {
	tflog.Debug(ctx, "... No changes detected")
}
{{- if .HasVersion}} plan.Version = types.Int64Value(state.Version.ValueInt64()+1) {{end}}
```

`hasChanges` compares every non-`tf_only` attribute (recursively for nested lists). Changing only a `tf_only` attribute (e.g. a `*_version` tracker) does **not** send a PUT — but still bumps `version` when `has_version` is set. That's the mechanism that lets a change propagate through a chain of resources without an API call at every hop.

### Delete

```gotemplate
{{if .GetBeforeDelete}} _, _ = r.client.Get(state.getPath()) {{end}}
{{if .DeleteMutex}} r.updateMutex.Lock() {{end}}
{{if .NoDelete}} // remove from state only
{{else}} res, err := r.client.Delete(state.getPath() + url.QueryEscape(state.Id.ValueString())) {{end}}
```

### Import

Same scheme as parcels: `"<id>,<ref1>,<ref2>"` when there are `reference` attributes, otherwise passthrough. Omitted entirely with `no_import: true`.

---

## 4. Version tracking types: `Version`, `Versions`, `VersionString`

Classic policies and device templates reference other objects by ID, and must be re-pushed when a referenced object changes. Generic definitions model that with `tf_only` version attributes placed **next to** the ID they track:

```yaml
# centralized_policy.yaml (excerpt)
          - model_name: siteLists
            tf_name: site_list_ids
            type: Set
            element_type: String
            id: true
            ...
          - tf_name: site_list_versions
            tf_only: true
            type: Versions
            description: List of site list versions
            exclude_test: true
```

```yaml
# feature_device_template.yaml (excerpt)
  - model_name: generalTemplates
    tf_name: general_templates
    attributes:
      - model_name: templateId
        tf_name: id
        ...
      - tf_name: version
        tf_only: true
        type: Version
        description: Feature template version
```

| Type | Terraform type | Tracks |
|---|---|---|
| `Version` | Int64 | One referenced object |
| `Versions` | List of strings | A list of referenced IDs (parallel list) |
| `VersionString` | String ("0 0 0") | Space-separated legacy form |

Naming convention used by `toVersionName`: the ID field for `foo_version(s)` is `foo_id(s)`.

Generated helpers:

- **`updateVersions(ctx, state)`** — called at the end of `fromBody`. The API never returns these tf-only versions, so after reading, it copies them from prior state, matching nested items by their ID keys (code excerpt from `model_sdwan_feature_device_template.go`):

```go
func (data *FeatureDeviceTemplate) updateVersions(ctx context.Context, state *FeatureDeviceTemplate) {
	data.PolicyVersion = state.PolicyVersion
	data.SecurityPolicyVersion = state.SecurityPolicyVersion
	for i := range data.GeneralTemplates {
		dataKeys := [...]string{fmt.Sprintf("%v", data.GeneralTemplates[i].Id.ValueString())}
		stateIndex := -1
		for j := range state.GeneralTemplates {
			stateKeys := [...]string{fmt.Sprintf("%v", state.GeneralTemplates[j].Id.ValueString())}
			if dataKeys == stateKeys { stateIndex = j; break }
		}
		if stateIndex > -1 {
			data.GeneralTemplates[i].Version = state.GeneralTemplates[stateIndex].Version
		} else {
			data.GeneralTemplates[i].Version = types.Int64Null()
		}
		...
```

- **`processImport(ctx)`** — on import there is no prior state, so versions for every referenced ID are set to `0` (and `version`/`type` are initialised), producing a clean import.

---

## 5. UX 2.0 containers modelled as generic resources

### 5.1 Feature profiles

```yaml
# system_feature_profile.yaml
name: System Feature Profile
rest_endpoint: /v1/feature-profile/sdwan/system/
minimum_version: 20.15.0
id_attribute: id
data_source_name_query: true
list_id_attribute: profileId
doc_category: Feature Profiles
attributes:
  - model_name: name
    response_model_name: profileName       # GET returns "profileName"
    type: String
    mandatory: true
    ...
  - model_name: description
    type: String
    mandatory: true
    ...
```

`response_model_name` handles the POST-vs-GET naming mismatch; `data_source_name_query` + `list_id_attribute` let users write `data "sdwan_system_feature_profile" "x" { name = "..." }`.

### 5.2 "Associate" resources

Some parcels are linked under another parcel via a sub-resource URL (e.g. an OSPF parcel attached to a LAN VPN parcel). Each link is its own generic resource:

```yaml
---
name: Service LAN VPN Feature Associate Routing OSPF Feature
rest_endpoint: /v1/feature-profile/sdwan/service/%v/lan/vpn/%s/routing/ospf/
minimum_version: 20.15.0
has_version: true
id_attribute: parcelId
doc_category: Features - Service
test_tags: [SDWAN_2015]
attributes:
  - tf_name: feature_profile_id
    reference: true
    type: String
    mandatory: true
    ...
  - tf_name: service_lan_vpn_feature_id
    reference: true
    type: String
    mandatory: true
    ...
  - model_name: parcelId
    tf_name: service_routing_ospf_feature_id
    type: String
    mandatory: true
    ...
```

Generated `getPath`, two references filling `%v` and `%s` in order:

```go
func (data ServiceLANVPNFeatureAssociateRoutingOSPFFeature) getPath() string {
	return fmt.Sprintf("/v1/feature-profile/sdwan/service/%v/lan/vpn/%s/routing/ospf/", url.QueryEscape(data.FeatureProfileId.ValueString()), url.QueryEscape(data.ServiceLanVpnFeatureId.ValueString()))
}
```

Import ID: `"<association_id>,<feature_profile_id>,<service_lan_vpn_feature_id>"`.

Note the file name `service_lan_vpn_feature_associate_mulitcast.yaml` (sic) — file names don't matter, only `name:` does.

### 5.3 Configuration groups and policy groups

`sdwan_configuration_group` (generic, hybrid) carries the group body, the feature profiles, a `tf_only` `feature_versions` (type `Versions`) and a computed `version` that increments whenever the body or `feature_versions` change. Device association, variables and deployment moved (0.12.0) to the **hand-written** `sdwan_configuration_group_devices`, which takes `configuration_group_version = sdwan_configuration_group.x.version` to know when to re-deploy. `sdwan_policy_group` / `sdwan_policy_group_devices` mirror this. Read their YAML (it documents the API mapping even though the Go is hand-written) and chapter 09/10.

---

## 6. Data-source-only and resource-only generic definitions

```yaml
# device.yaml — data source only, filtered by query parameters
name: Device
rest_endpoint: /device
doc_category: Inventory
remove_id: true
skip_templates: ["resource.go", "resource_test.go", "resource.tf", "import.sh"]
test_tags: [SDWAN_209]
attributes:
  - model_name: board-serial
    tf_name: serial_number
    type: String
    query_param: true          # sent as ?board-serial=...
    ...
  - model_name: host-name
    tf_name: name
    type: String
    query_param: true
  - model_name: data
    tf_name: devices
    type: List
    attributes:
      - model_name: deviceId
        ...
      - model_name: uuid
        id: true
        ...
```

Keys: `no_resource`/`no_data_source`/`skip_templates` to drop parts; `query_param` for filters; `data_source_filters` for client-side filters on list results (e.g. `sdwan_policy_object_feature_profile_parcels` filtering by `parcel_type` / `parcel_names`).

---

## 7. When generic is the wrong tool

Use a **hand-written** (or hybrid) resource instead when:

- The Terraform shape is not a straightforward mirror of one REST object (e.g. a **map** keyed by device ID — the generator has no Map type; that's why `*_group_devices` are hand-written).
- The operation is **asynchronous** (returns a task/action ID you must poll) — attach, deploy, activate, push.
- Create/Update/Delete need **several API calls** or ordering logic (associate + deploy + verify).
- The resource is an **action**, not an object (`sdwan_send_wan_edge_list_to_controllers`).
- The payload **shape changes** depending on an attribute (e.g. network hierarchy group vs region vs site).

Chapter 09 shows how.
