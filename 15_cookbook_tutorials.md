# 15 — Hands-on tutorials (cookbook)

Eight complete walk-throughs, from smallest to largest. Tutorials 1 and 2 were **executed for real** against a fresh clone of upstream `main` while writing this guide; their outputs (including a real generator panic and how it was fixed) are reproduced verbatim.

Before starting any tutorial:

```bash
git clone https://github.com/CiscoDevNet/terraform-provider-sdwan.git   # keep this directory name! (see §0)
cd terraform-provider-sdwan
git checkout -b my-change
go build . && git status --short   # clean
```

### §0. A gotcha you will hit if you rename the clone directory

`tfplugindocs` derives the provider name from the **directory name** (`terraform-provider-<name>`). In a directory called e.g. `tps`, `make gen` fails at the docs step with:

```
rendering website for provider "tps" (as "tps")
...
Error executing command: unable to generate website: ... unable to render template "data-sources/sdwan_advanced_inspection_profile_policy_definition.md.tmpl": ... executing "docTemplate" at <plainmarkdown>: invalid value; expected string
```

and it has already **deleted/regenerated** `docs/`, after which `doc_category.go` fails with `Error opening documentation: open ./docs/data-sources/cedge_aaa_feature_template.md`. Fix: clone into a directory named `terraform-provider-sdwan`, or run the docs step explicitly as

```bash
go run github.com/hashicorp/terraform-plugin-docs/cmd/tfplugindocs generate \
  --provider-name sdwan --rendered-provider-name terraform-provider-sdwan
go run gen/doc_category.go
```

(Without `--rendered-provider-name`, every doc's `page_title` changes from `... - terraform-provider-sdwan` to `... - sdwan` — 553 changed files.) If `docs/` got mangled: `git checkout -- docs && git clean -fd docs templates`.

---

## Tutorial 1 — Add an attribute to an existing parcel (real run, including a real panic)

**Goal.** The `sdwan_topology_mesh_feature` JSON schema contains a field `siteRule.ruleId` that the definition doesn't expose. Expose it as `site_rule_id`.

### Step 1 — Find the field in the model

```bash
M=gen/models/profile_parcels/topology_mesh.json
jq '.request.properties.data.properties | keys' $M
# ["hierarchyUuid", "siteRule", "sites", "target"]
jq '.request.properties.data.properties.siteRule' $M
```

```json
{
  "type": "object",
  "properties": {
    "ruleId": {
      "properties": {
        "optionType": { "type": "string", "enum": ["global"] },
        "value": { "type": "string", "pattern": "[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-...-[0-9a-fA-F]{12}" }
      },
      "required": ["optionType", "value"]
    }
  },
  "required": ["ruleId"]
}
```

So: payload path `data.siteRule.ruleId`, global-only, a UUID → Terraform `String`, optional, no `_variable`.

### Step 2 — First attempt at the YAML

Append to `gen/definitions/profile_parcels/topology_mesh.yaml` (after `hierarchy_uuids`):

```yaml
  - model_name: ruleId
    data_path: [siteRule]
    tf_name: site_rule_id
    exclude_test: true          # no rule exists in the test lab
    example: 615d948f-34ee-4a2e-810e-a9bd8d3d48ec
```

### Step 3 — Generate… and get a panic

```bash
$ go run gen/generator.go "Topology Mesh"
panic: Could not find element in schema: ruleId
	{
	            "required": [
	              "sites",
	              "target"
	            ]
	          }

goroutine 1 [running]:
main.parseProfileParcelAttribute(...)
	gen/generator.go:1407
main.augmentProfileParcelConfig(...)
	gen/generator.go:1978
```

### Step 4 — Diagnose

The panic prints the JSON node the generator was searching: it only contains `"required": ["sites","target"]`. Why?

```bash
jq '.request.properties.data | keys' $M
# ["additionalProperties", "oneOf", "properties", "type"]
jq '.request.properties.data.oneOf | map(.required)' $M
# [["sites","target"], ["hierarchyUuid","target"], ["siteRule","target"]]
```

`data` has **both** `properties` and a `oneOf` whose branches only carry `required` lists. `augmentProfileParcelConfig` does:

```go
if model.Get("request.properties.data.oneOf").Exists() {
	parseProfileParcelAttribute(&attr, model.Get("request.properties.data.oneOf.0"), false)
}
```

so it augments against `oneOf[0]`, which has no properties at all. That's also why every *existing* attribute in this definition is written with `no_augment_config: true` — the definition's authors hit the same wall.

### Step 5 — Fix: describe the attribute manually

```yaml
  - model_name: ruleId
    data_path: [siteRule]
    tf_name: site_rule_id
    no_augment_config: true
    type: String
    description: Site rule ID
    exclude_test: true
    example: 615d948f-34ee-4a2e-810e-a9bd8d3d48ec
```

(Optionally add `string_patterns` with the UUID regex, and since the field belongs to a newer `oneOf` alternative, consider a `MinVersion` condition and `test_tags: [SDWAN_2018]` if older Managers reject it — verify on a lab.)

### Step 6 — Full pipeline

```bash
make gen NAME="Topology Mesh"
go build .
git diff --stat
```

Real output:

```
 docs/data-sources/topology_mesh_feature.md                |  1 +
 docs/resources/topology_mesh_feature.md                   |  1 +
 gen/definitions/profile_parcels/topology_mesh.yaml        |  8 ++++++++
 .../provider/data_source_sdwan_topology_mesh_feature.go   |  4 ++++
 internal/provider/model_sdwan_topology_mesh_feature.go    | 15 +++++++++++++++
 internal/provider/resource_sdwan_topology_mesh_feature.go |  4 ++++
 6 files changed, 33 insertions(+)
```

The generated Go (real diff):

```diff
 type TopologyMesh struct {
 	...
 	HierarchyUuids   types.Set    `tfsdk:"hierarchy_uuids"`
+	SiteRuleId       types.String `tfsdk:"site_rule_id"`
 }

 func (data TopologyMesh) toBody(ctx context.Context, ver *version.Version) string {
 	...
+	if !data.SiteRuleId.IsNull() {
+		if true {
+			body, _ = sjson.Set(body, path+"siteRule.ruleId.optionType", "global")
+			body, _ = sjson.Set(body, path+"siteRule.ruleId.value", data.SiteRuleId.ValueString())
+		}
+	}
 	return body
 }

 func (data *TopologyMesh) fromBody(ctx context.Context, res gjson.Result, fullRead bool) {
 	...
+	data.SiteRuleId = types.StringNull()
+
+	if t := res.Get(path + "siteRule.ruleId.optionType"); t.Exists() {
+		va := res.Get(path + "siteRule.ruleId.value")
+		if t.String() == "global" {
+			data.SiteRuleId = types.StringValue(va.String())
+		}
+	}
 }
```

```diff
 // resource schema
+			"site_rule_id": schema.StringAttribute{
+				MarkdownDescription: helpers.NewAttributeDescription("Site rule ID").String,
+				Optional:            true,
+			},
```

```diff
 // docs/resources/topology_mesh_feature.md
 - `hierarchy_uuids` (Set of String) Network hierarchy UUIDs, Attribute conditional on SD-WAN Manager version `20.18.1` or higher
+- `site_rule_id` (String) Site rule ID
 - `sites` (Set of String) Site list
```

No example change, because `exclude_test` also excludes the attribute from the example.

### Step 7 — Verify on a Manager, then CHANGELOG

```bash
go install . && (cd ~/sdwan-scratch && terraform apply && terraform plan)   # second plan empty
make test NAME="Topology Mesh"    # this definition skips generated tests (custom tests), run them
```

```markdown
## 0.12.2 (unreleased)

- Add `site_rule_id` attribute to `sdwan_topology_mesh_feature`
```

Regenerate once more (`make gen NAME="Topology Mesh"`) so the docs changelog follows, and commit everything.

---

## Tutorial 2 — Add a brand-new profile parcel

**Goal.** Add a parcel resource `sdwan_<profile>_<thing>_feature` for an API the provider doesn't cover.

### Step 1 — Gather API facts on a lab Manager

1. Create the parcel in the GUI.
2. `GET` it (chapter 13 §3) to see the real payload and the URL pattern, e.g. `/v1/feature-profile/sdwan/system/<fpId>/banner/<parcelId>`.
3. Fetch the POST request schema (e.g. `GET /dataservice/v1/feature-profile/sdwan/<profile>/<parcel>/schema?schemaType=post`; verify on your release) and save it as `gen/models/profile_parcels/<model>.json` wrapped as `{"request": <schema>}`.

### Step 2 — Write the definition

`gen/definitions/profile_parcels/<model>.yaml` — start from the closest existing parcel. Skeleton:

```yaml
---
name: System Banner                                  # → sdwan_system_banner_feature, model system_banner.json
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

Then add each data field: scalars need just `model_name` + `example`; rename with `tf_name`; nested objects use `data_path`; lists need nested `attributes` and an `id: true` key; references use `model_name: refId` + `data_path: [<container>]`; secrets need `sensitive` (+ `encrypted`, `write_only_tf`).

### Step 3 — Generate

```bash
make gen NAME="System Banner"
```

On a brand-new definition the generator **creates** all eight outputs and re-renders `provider.go` so the resource and data source are registered. (Verified: deleting every System Banner output and regenerating from the YAML alone recreated all 8 files byte-for-byte identical to upstream.)

```
internal/provider/model_sdwan_system_banner_feature.go
internal/provider/resource_sdwan_system_banner_feature.go
internal/provider/resource_sdwan_system_banner_feature_test.go
internal/provider/data_source_sdwan_system_banner_feature.go
internal/provider/data_source_sdwan_system_banner_feature_test.go
examples/resources/sdwan_system_banner_feature/resource.tf
examples/resources/sdwan_system_banner_feature/import.sh
examples/data-sources/sdwan_system_banner_feature/data-source.tf
+ internal/provider/provider.go (registration) + docs/resources/… + docs/data-sources/…
```

### Step 4 — Iterate until clean

- Panics → fix `model_name`/`data_path` (or use `no_augment_config` + explicit `type` as in tutorial 1).
- `go build .` errors → usually a template edge case (e.g. a list whose children are all fixed `value`s); look at the generated code around the error.
- Review the generated schema: are Required/Optional right? Enums complete? Defaults sensible?

### Step 5 — Test on the Manager

```bash
go install .
# scratch workspace: apply → plan (must be empty) → change attributes → apply → plan → import → destroy
make test NAME="System Banner"       # with SDWAN_2015=1 or SDWAN_2018=1 in .env
```

### Step 6 — Associate resources, if needed

If the parcel is attached under another parcel (like routing under a VPN), add a generic `..._feature_associate_...` definition (tutorial 3).

### Step 7 — CHANGELOG, regenerate, commit, PR

`- Add sdwan_system_banner_feature resource and data source (SD-WAN Manager 20.15+)`.

---

## Tutorial 3 — Add a new generic resource

**Goal.** Link an existing OSPF parcel under a LAN VPN parcel: a generic "associate" resource.

1. Discover the endpoint: e.g. `POST /v1/feature-profile/sdwan/service/{fpId}/lan/vpn/{vpnId}/routing/ospf` with body `{"parcelId": "<ospf parcel id>"}`, response contains `parcelId` of the association; `GET/DELETE .../routing/ospf/{id}`.
2. Definition `gen/definitions/generic/service_lan_vpn_feature_associate_routing_ospf.yaml`:

```yaml
---
name: Service LAN VPN Feature Associate Routing OSPF Feature
rest_endpoint: /v1/feature-profile/sdwan/service/%v/lan/vpn/%s/routing/ospf/   # trailing slash: generic appends the ID
minimum_version: 20.15.0
has_version: true            # so configuration groups can track it in feature_versions
id_attribute: parcelId
doc_category: Features - Service
test_tags: [SDWAN_2015]
attributes:
  - tf_name: feature_profile_id
    reference: true          # fills %v
    type: String
    mandatory: true
    description: Feature Profile ID
    example: f6dd22c8-0b4f-496c-9a0b-6813d1f8b8ac
    test_value: sdwan_service_feature_profile.test.id
  - tf_name: service_lan_vpn_feature_id
    reference: true          # fills %s
    type: String
    mandatory: true
    description: Service LAN VPN Feature ID
    example: 140331f6-5418-4755-a059-13c77eb96037
    test_value: sdwan_service_lan_vpn_feature.test.id
  - model_name: parcelId     # the only body field
    tf_name: service_routing_ospf_feature_id
    type: String
    mandatory: true
    description: Service Routing OSPF Feature ID
    example: 140331f6-5418-4755-a059-13c77eb96037
    test_value: sdwan_service_routing_ospf_feature.test.id

test_prerequisites: |
  resource "sdwan_service_feature_profile" "test" { ... }
  resource "sdwan_service_lan_vpn_feature" "test" { ... }
  resource "sdwan_service_routing_ospf_feature" "test" { ... }
```

3. `make gen NAME="Service LAN VPN Feature Associate Routing OSPF Feature"` → model with `getPath()` using both references, resource, data source, tests, examples, import `"<id>,<feature_profile_id>,<service_lan_vpn_feature_id>"`.
4. Check generic-specific behaviours you may need: `requires_replace` on the association target if the API can't PUT it; `no_data_source` if a data source makes no sense; `get_before_delete`/`delete_mutex` if deletes race.
5. Test, CHANGELOG, commit.

Remember: for generic definitions **everything** (types, mandatory, descriptions, validators) must be explicit.

---

## Tutorial 4 — Add a new feature template (UX 1.0)

1. Save the Manager's template type definition JSON as `gen/models/feature_templates/<type>.json` (key format: `fields`/`children`, `key`, `dataPath`, `dataType`, `objectType`, `optionType`, `primaryKeys`).
2. Create `gen/definitions/feature_templates/<type>.yaml`:

```yaml
---
name: Cisco Banner              # model defaults to snake_case(name) = cisco_banner
minimum_version: 15.0.0
attributes:
  - model_name: login
    example: My Login Banner
  - model_name: motd
    example: My MOTD Banner
```

For nested trees:

```yaml
  - model_name: server
    tf_name: servers
    attributes:
      - model_name: name
        tf_name: hostname_ip
        id: true
        example: NTP_SERVER1
      - model_name: key
        tf_name: authentication_key_id
        example: 10
```

Ambiguous keys: add `data_path` to disambiguate (the "Non-unique key without data_path" warning tells you which keys are ambiguous in other templates).
3. `make gen NAME="Cisco Banner"`.
4. Verify the vip payload in a scratch apply (`TF_LOG=DEBUG`), attach to a device template, check the device config.
5. CHANGELOG, commit.

---

## Tutorial 5 — Write a hand-written resource

Follow chapter 09 §4 (complete, compiled, tested skeleton). Summary of the files you touch:

```
internal/provider/model_sdwan_<name>.go            (new)
internal/provider/resource_sdwan_<name>.go         (new)
internal/provider/<name>_offline_test.go           (new, plan-only tests)
internal/provider/resource_sdwan_<name>_test.go    (new, acceptance; or another non-colliding name)
gen/templates/provider.go                          (register New<Name>Resource)
internal/provider/provider.go                      (regenerated)
gen/doc_category.go                                (extraDocs entry)
examples/resources/sdwan_<name>/resource.tf        (+ import.sh)
docs/resources/<name>.md                           (regenerated)
CHANGELOG.md
```

Validation sequence used while writing this guide:

```bash
go run gen/generator.go "System Banner"    # re-render provider.go
go run golang.org/x/tools/cmd/goimports -w internal/provider/
go vet ./internal/provider/
TF_ACC=1 go test ./internal/provider/ -run TestExampleWidget -count 1
# ok  	github.com/CiscoDevNet/terraform-provider-sdwan/internal/provider	1.081s
```

---

## Tutorial 6 — Customise one generated section (hybrid)

**Scenario.** An endpoint returns `"Object does not exist"` on GET after out-of-band deletion, which the generic `Read` doesn't recognise, so users get an error instead of a re-create.

Option A (one resource): take over its `read` section.

1. In `internal/provider/resource_sdwan_<x>.go`, delete the two lines

```go
// Section below is generated&owned by "gen/generator.go". //template:begin read
// End of section. //template:end read
```

2. Edit `Read`:

```go
// Read is customised: this endpoint reports deleted objects as "Object does not exist".
func (r *XResource) Read(ctx context.Context, req resource.ReadRequest, resp *resource.ReadResponse) {
	...
	res, err := r.client.Get(state.getPath() + url.QueryEscape(state.Id.ValueString()))
	if strings.Contains(res.Get("error.message").String(), "Object does not exist") ||
		strings.Contains(res.Get("error.message").String(), "Failed to find specified resource") {
		resp.State.RemoveResource(ctx)
		return
	} else if err != nil {
		...
	}
	...
}
```

3. `make gen NAME="<X>"` → `git diff` shows your `Read` unchanged and other sections regenerated.

Option B (all generic resources): add the message to the list in `gen/templates/generic/resource.go`'s `read` section and run `go generate` — but then review that the 100+ regenerated files only changed in that line.

Prefer B when the message is plausibly used by other endpoints; prefer A for a one-off.

---

## Tutorial 7 — Bump a resource to a new Manager release (anatomy of a real PR)

Upstream commit `cbb8c49` "Bump service appqoe feature schema to 20.18.5 (#839)" is a model example. Files it touched:

```
 CHANGELOG.md                                       |   5 +
 docs/data-sources/service_appqoe_feature.md        |   1 +
 docs/guides/changelog.md                           |   5 +
 docs/resources/service_appqoe_feature.md           |   1 +
 gen/definitions/profile_parcels/service_appqoe.yaml|   1 +
 gen/generator.go                                   |  14 +      ← new YAML key `variable_min_version`
 gen/models/profile_parcels/service_appqoe.json     | 467 ++++-   ← new 20.18.5 schema
 gen/schema/schema.yaml                             |   1 +      ← key documented/validated
 gen/templates/profile_parcels/model.go             |   8 +-
 gen/templates/profile_parcels/resource.go          |   8 +-
 internal/provider/data_source_sdwan_service_appqoe_feature.go     |  4 +
 internal/provider/model_sdwan_service_appqoe_feature.go           | 26 +-
 internal/provider/resource_sdwan_service_appqoe_feature.go        | 12 +-
 internal/provider/resource_sdwan_service_appqoe_feature_test.go   | 49 +++
 templates/guides/changelog.md.tmpl                 |   5 +
```

Steps to do the same for another parcel:

1. **Fetch the new schema** from a Manager running the target release; replace `gen/models/profile_parcels/<model>.json`.
2. **Diff old vs new schema** to find what changed:

```bash
git show HEAD:gen/models/profile_parcels/<model>.json > /tmp/old.json
diff <(jq -S '[paths(type=="object" and has("optionType")) | map(tostring) | join(".")]' /tmp/old.json) \
     <(jq -S '[paths(type=="object" and has("optionType")) | map(tostring) | join(".")]' gen/models/profile_parcels/<model>.json)
diff <(jq -S . /tmp/old.json) <(jq -S . gen/models/profile_parcels/<model>.json) | less
```

Look for: new fields, new `variable` option branches, changed defaults, removed `global` options, new enum values, changed `required`.
3. **Regenerate without YAML changes first** (`make gen NAME="..."`). Existing attributes pick up new enums/ranges/descriptions/variable twins automatically. Review this diff carefully — it can change behaviour for users on older Managers.
4. **Add new attributes** to the YAML, each gated for older Managers:

```yaml
  - model_name: newField
    example: 42
    test_tags: [SDWAN_2018]
    conditional_attribute:
      conditions:
        - type: MinVersion
          value: 20.18.5
```

5. **New `_variable` option on an existing attribute** (what #839 did for `service_nodes[].address`):

```yaml
          - model_name: address
            id: true
            example: 192.168.2.2
            variable_min_version: 20.18.5    # address_variable only sent to >= 20.18.5
```

Upstream also used the conditional form for route policies (`service_routing_ospf.yaml`):

```yaml
  - model_name: refId
    tf_name: route_policy_id
    data_path: [routePolicy]
    variable: true
    exclude_test: true
    example: 615d948f-34ee-4a2e-810e-a9bd8d3d48ec
    description: Set either route_policy_id or route_policy_id_variable, not both, and the variable option requires SD-WAN Manager 20.18.5 or later
    conditional_attribute:
      operator: or
      conditions:
        - type: MinVersion
          value: 20.18.5
        - name: route_policy_id
          value: ''
          negate: true
```

6. **Changed defaults** → `version_defaults` (chapter 10 §4).
7. **Tests**: add attribute `test_tags`, run acceptance on **both** releases (`SDWAN_2015=1` lab and `SDWAN_2018=1` lab).
8. **CHANGELOG**: "Bump `sdwan_<x>` to the 20.18.5 schema: add `…` (…, SD-WAN Manager 20.18.5 or later); it is not sent to earlier versions".
9. If the generator needed a new capability (as #839 did), update `gen/generator.go`, the templates, `gen/schema/schema.yaml`, run `go generate` for **all** definitions and review that no unrelated resource changed.

---

## Tutorial 8 — Add a new YAML switch to the generator

**Scenario.** You need a behaviour that several definitions will share (e.g. a new way to treat empty lists).

1. Add the field to `YamlConfigAttribute` (or `YamlConfig`) with a `yaml:"snake_name"` tag in `gen/generator.go`.
2. Document and validate it in `gen/schema/schema.yaml` (with a comment, like every other key).
3. Use it in the templates (`{{- if .MyNewSwitch}} ... {{- end}}`) — all three flavours if relevant, in `toBody`, `fromBody`, schema, tests and examples as needed. If you need a computed decision, add a helper function and register it in the `functions` FuncMap.
4. If augmentation should set it automatically, change `parseProfileParcelAttribute`/`parseFeatureTemplateAttribute`.
5. Use it in one definition.
6. `go generate` → `git diff --stat` must show only the intended definition's files (plus docs) → `go build` → tests.
7. CHANGELOG describes the user-visible effect, not the switch.

---

## Where to go next

- Pick an open issue labelled for new attributes/resources on https://github.com/CiscoDevNet/terraform-provider-sdwan/issues and apply tutorial 1/2/7.
- Read one hand-written resource end to end (`resource_sdwan_configuration_group_devices.go` is the most sophisticated) with chapter 10 open next to it.
