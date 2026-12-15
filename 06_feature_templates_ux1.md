# 06 — Flavour 1: Feature templates (UX 1.0 / "Classic")

Feature templates are the oldest SD-WAN configuration model. Each feature template (`cisco_banner`, `cisco_ntp`, `cisco_vpn_interface`, …) is a JSON document posted to `/template/feature`, and device templates (`sdwan_feature_device_template`) bundle them per device. This chapter explains how one YAML file becomes a full resource, using `Cisco Banner` and `Cisco NTP` as the running examples.

Files involved for `name: Cisco Banner`:

```
gen/definitions/feature_templates/cisco_banner.yaml            ← you write
gen/models/feature_templates/cisco_banner.json                 ← copied from the Manager
internal/provider/model_sdwan_cisco_banner_feature_template.go ← generated
internal/provider/resource_sdwan_cisco_banner_feature_template.go
internal/provider/resource_sdwan_cisco_banner_feature_template_test.go
internal/provider/data_source_sdwan_cisco_banner_feature_template.go
internal/provider/data_source_sdwan_cisco_banner_feature_template_test.go
examples/resources/sdwan_cisco_banner_feature_template/{resource.tf,import.sh}
examples/data-sources/sdwan_cisco_banner_feature_template/data-source.tf
docs/resources/cisco_banner_feature_template.md                ← tfplugindocs
```

---

## 1. The UX 1.0 payload format ("vip" format)

Every leaf value is wrapped in an object with `vip*` keys:

| Key | Meaning |
|---|---|
| `vipObjectType` | `object` (scalar), `list` (list of scalars), `tree` (list of objects), `node-only` (presence flag) |
| `vipType` | `constant` (a value), `variableName` (device-specific variable), `ignore` (not configured, use device default) |
| `vipValue` | the value (or array of item objects for `tree`) |
| `vipVariableName` | the variable name when `vipType == variableName` |
| `vipPrimaryKey` | for `tree`: the list of key fields that identify an item |
| `priority-order` | for tree items: the ordered list of field names present in the item |

The envelope around it:

```json
{
  "templateName": "...", "templateDescription": "...",
  "templateType": "cisco_banner", "templateMinVersion": "15.0.0",
  "deviceType": ["vedge-C8000V", ...],
  "factoryDefault": false,
  "templateDefinition": { "login": { "vipObjectType": "object", "vipType": "constant", "vipValue": "..." }, ... }
}
```

---

## 2. The JSON model (`gen/models/feature_templates/*.json`)

The model is the Manager's own description of the template's fields. For `cisco_banner`:

```json
{
  "fields": [
    {
      "dataPath": [],
      "dataType": { "maxLength": 2048, "minLength": 1, "type": "string" },
      "defaultOption": "ignore",
      "description": "Login Banner",
      "details": "Set message to display before login prompt",
      "key": "login",
      "objectType": "object",
      "optionType": ["constant", "variable", "ignore"]
    },
    { "key": "motd", ... }
  ],
  "name": "cisco_banner",
  "nameSpace": "http://viptela.com/system",
  "xmlPath": [],
  "xmlRootTag": "banner"
}
```

Nested structures use `children` instead of `fields`, `objectType: "tree"`, and `primaryKeys`.

**Where these files come from.** They are the feature template type definitions served by the Manager (the same data the GUI uses to render the template form). On a Manager you can typically fetch them with `GET /dataservice/template/feature/types/definition/<templateType>/<version>`; verify the exact path and version string on your Manager release before relying on it. When a newer Manager adds fields, you replace the JSON file and add the new `model_name`s to the YAML.

---

## 3. From YAML to schema (what augmentation infers)

```yaml
name: Cisco Banner
minimum_version: 15.0.0
attributes:
  - model_name: login
    example: My Login Banner
```

Augmentation (chapter 04 §4.1) looks up `key == "login"`:

- `dataType.type: string` → `Type: String`, `StringMinLength: 1`, `StringMaxLength: 2048`
- `optionType` contains `ignore` → **not** mandatory → `Optional: true`
- `optionType` contains `variable` → `Variable: true` → extra attribute `login_variable`
- `details` → description "Set message to display before login prompt"
- `tf_name` → `login`

Generated schema (from `resource_sdwan_cisco_banner_feature_template.go`, section `model`):

```go
"login": schema.StringAttribute{
	MarkdownDescription: helpers.NewAttributeDescription("Set message to display before login prompt").String,
	Optional:            true,
	Validators: []validator.String{
		stringvalidator.LengthBetween(1, 2048),
	},
},
"login_variable": schema.StringAttribute{
	MarkdownDescription: helpers.NewAttributeDescription("Variable name").String,
	Optional:            true,
},
```

Every feature template resource also gets fixed attributes from the template: `id` (computed), `version` (computed), `template_type` (computed), `name` (required), `description` (required), `device_types` (required `Set` of strings, with the list of supported device types in the docs).

---

## 4. The generated model

### 4.1 `types` section

```go
type CiscoBanner struct {
	Id            types.String `tfsdk:"id"`
	Version       types.Int64  `tfsdk:"version"`
	TemplateType  types.String `tfsdk:"template_type"`
	Name          types.String `tfsdk:"name"`
	Description   types.String `tfsdk:"description"`
	DeviceTypes   types.Set    `tfsdk:"device_types"`
	Login         types.String `tfsdk:"login"`
	LoginVariable types.String `tfsdk:"login_variable"`
	Motd          types.String `tfsdk:"motd"`
	MotdVariable  types.String `tfsdk:"motd_variable"`
}
```

For nested lists you also get item structs, e.g. `CiscoNTPServers` with fields per nested attribute, and `[]CiscoNTPServers` in the parent.

### 4.2 `getModel` section

```go
func (data CiscoBanner) getModel() string {
	return "cisco_banner"
}
```

Used as `templateType` and stored in the computed `template_type`.

### 4.3 `toBody` section — scalar attributes

```go
func (data CiscoBanner) toBody(ctx context.Context) string {
	body := ""

	var device_types []string
	data.DeviceTypes.ElementsAs(ctx, &device_types, false)
	body, _ = sjson.Set(body, "deviceType", device_types)
	body, _ = sjson.Set(body, "factoryDefault", false)
	body, _ = sjson.Set(body, "templateDescription", data.Description.ValueString())
	body, _ = sjson.Set(body, "templateMinVersion", "15.0.0")
	body, _ = sjson.Set(body, "templateName", data.Name.ValueString())
	body, _ = sjson.Set(body, "templateType", "cisco_banner")
	body, _ = sjson.Set(body, "templateDefinition", map[string]interface{}{})

	path := "templateDefinition."

	if !data.LoginVariable.IsNull() {
		body, _ = sjson.Set(body, path+"login."+"vipObjectType", "object")
		body, _ = sjson.Set(body, path+"login."+"vipType", "variableName")
		body, _ = sjson.Set(body, path+"login."+"vipVariableName", data.LoginVariable.ValueString())
	} else if data.Login.IsNull() {
		body, _ = sjson.Set(body, path+"login."+"vipObjectType", "object")
		body, _ = sjson.Set(body, path+"login."+"vipType", "ignore")
	} else {
		body, _ = sjson.Set(body, path+"login."+"vipObjectType", "object")
		body, _ = sjson.Set(body, path+"login."+"vipType", "constant")
		body, _ = sjson.Set(body, path+"login."+"vipValue", data.Login.ValueString())
	}
	...
	return body
}
```

The three-way branch **variable → ignore → constant** is the core pattern. Precedence: if both `login` and `login_variable` are set, the variable wins.

### 4.4 `toBody` — nested lists ("tree")

From `model_sdwan_cisco_ntp_feature_template.go`:

```go
if len(data.Servers) > 0 {
	body, _ = sjson.Set(body, path+"server."+"vipObjectType", "tree")
	body, _ = sjson.Set(body, path+"server."+"vipType", "constant")
	body, _ = sjson.Set(body, path+"server."+"vipPrimaryKey", []string{"name"})
	body, _ = sjson.Set(body, path+"server."+"vipValue", []interface{}{})
} else {
	body, _ = sjson.Set(body, path+"server."+"vipObjectType", "tree")
	body, _ = sjson.Set(body, path+"server."+"vipType", "ignore")
	body, _ = sjson.Set(body, path+"server."+"vipPrimaryKey", []string{"name"})
	body, _ = sjson.Set(body, path+"server."+"vipValue", []interface{}{})
}
for _, item := range data.Servers {
	itemBody := ""
	itemAttributes := make([]string, 0)
	itemAttributes = append(itemAttributes, "name")
	if !item.HostnameIpVariable.IsNull() {
		itemBody, _ = sjson.Set(itemBody, "name."+"vipObjectType", "object")
		... variableName / constant like scalars ...
	}
	...
	itemBody, _ = sjson.Set(itemBody, "priority-order", itemAttributes)
	body, _ = sjson.SetRaw(body, path+"server."+"vipValue.-1", itemBody)   // ".-1" = append to array
}
```

Note `sjson.SetRaw(..., "vipValue.-1", itemBody)` — the `-1` index appends.

### 4.5 `fromBody` section

```go
func (data *CiscoBanner) fromBody(ctx context.Context, res gjson.Result) {
	if value := res.Get("deviceType"); value.Exists() {
		data.DeviceTypes = helpers.GetStringSet(value.Array())
	} else {
		data.DeviceTypes = types.SetNull(types.StringType)
	}
	... templateDescription / templateName / templateType ...

	path := "templateDefinition."
	if value := res.Get(path + "login.vipType"); value.Exists() {
		if value.String() == "variableName" {
			data.Login = types.StringNull()
			v := res.Get(path + "login.vipVariableName")
			data.LoginVariable = types.StringValue(v.String())
		} else if value.String() == "ignore" {
			data.Login = types.StringNull()
			data.LoginVariable = types.StringNull()
		} else if value.String() == "constant" {
			v := res.Get(path + "login.vipValue")
			data.Login = types.StringValue(v.String())
			data.LoginVariable = types.StringNull()
		}
	} else {
		data.Login = types.StringNull()
		data.LoginVariable = types.StringNull()
	}
}
```

It is the exact inverse of `toBody`, which is what makes import and drift detection work.

### 4.6 `hasChanges` section

```go
func (data *CiscoBanner) hasChanges(ctx context.Context, state *CiscoBanner) bool {
	hasChanges := false
	if !data.Login.Equal(state.Login) {
		hasChanges = true
	}
	if !data.Motd.Equal(state.Motd) {
		hasChanges = true
	}
	return hasChanges
}
```

Used by `Update` to decide whether to increment `version`. Changing only `name` or `description` does **not** bump the version, so attached device templates are not pushed to devices for a cosmetic change.

---

## 5. The generated resource CRUD

| Method | API call | Notes |
|---|---|---|
| `Create` | `POST /template/feature` with `toBody` | ID from `templateId`; `version = 0`; `template_type = getModel()` |
| `Read` | `GET /template/feature/object/<id>` | `error.message == "Invalid Template Id"` → `RemoveResource` (deleted out-of-band) |
| `Update` | `PUT /template/feature/<id>` **under `updateMutex`** | `"Template locked in edit mode."` → **warning** (not error), re-run apply; `version++` only if `hasChanges` |
| `Delete` | `DELETE /template/feature/<id>` | ignores "Invalid Template Id" |
| `ImportState` | `ImportStatePassthroughID` | import by template ID only |

Update excerpt:

```go
body := plan.toBody(ctx)
r.updateMutex.Lock()
res, err := r.client.Put("/template/feature/"+url.QueryEscape(plan.Id.ValueString()), body)
r.updateMutex.Unlock()
if err != nil {
	if res.Get("error.message").String() == "Template locked in edit mode." {
		resp.Diagnostics.AddWarning("Client Warning", fmt.Sprintf("Failed to modify template due to template being locked by another change. Template changes will not be applied. Re-run 'terraform apply' to try again."))
	} else {
		resp.Diagnostics.AddError("Client Error", ...)
		return
	}
}
if plan.hasChanges(ctx, &state) {
	plan.Version = types.Int64Value(state.Version.ValueInt64() + 1)
} else {
	plan.Version = state.Version
}
```

Why the mutex? When a feature template attached to devices is edited, the Manager locks it while it pushes to devices; concurrent edits of templates that share devices fail. Serialising PUTs avoids most of that.

---

## 6. How `version` ties templates to devices

`sdwan_feature_device_template` (generic) has, per referenced feature template, a `tf_only` attribute of `type: Version`:

```yaml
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

Users write `version = sdwan_cisco_banner_feature_template.banner.version`. When the banner's content changes, its `version` becomes unknown → the device template plans an update → `sdwan_attach_feature_device_template` (hand-written) re-attaches → configuration reaches the devices in the same apply. This "version propagation" pattern recurs in UX 2.0 (`feature_versions` on configuration groups) — chapter 08 and 10.

---

## 7. Adding a feature template — summary

(Full walk-through: chapter 15, tutorial 4.)

1. Put the Manager's definition JSON in `gen/models/feature_templates/<model>.json`.
2. Create `gen/definitions/feature_templates/<model>.yaml` with `name`, `minimum_version` and the attributes you want (`model_name` + `example`, plus `tf_name`, `data_path`, nested `attributes` as needed). Feature template definitions on `main` carry **no** `doc_category` and **no** `test_tags`: `gen/doc_category.go` puts every feature template doc under `(Classic) Feature Templates`, and the generated feature template tests are not gated by an env var (they run whenever `TF_ACC=1`).
3. `make gen NAME="<Name>"`.
4. Fix panics (`Could not find element in schema`) by correcting `model_name`/`data_path`.
5. `go build .` and run the acceptance test against a Manager that still supports classic templates: `make test NAME="<Name>"`.
6. Add a `CHANGELOG.md` entry.
