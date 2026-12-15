# 09 — Non-generator (hand-written) and hybrid resources

Not everything fits "one REST object ↔ one Terraform resource". This chapter teaches the three ways to go beyond the generator, from lightest to heaviest:

1. **Hybrid** — keep the generated resource but take over one or more *sections* (e.g. just `Create`).
2. **Definition + hand-written Go** — keep a YAML definition (for registration, data source, docs, examples) but skip/own the Go files.
3. **Fully hand-written** — no YAML at all; you write everything and register it in the provider template.

Then it walks you step by step through writing a complete hand-written resource. The skeleton in §4 was compiled, vetted and tested (offline) against the real repository before being put in this guide.

---

## 1. Inventory: what is hand-written today and why

| Resource | Why it can't be generated |
|---|---|
| `sdwan_attach_feature_device_template` | Asynchronous: POST attach → poll `/device/action/status/<id>`; before attaching, it reads the device template and its feature templates and asks the Manager for the per-device input structure (`POST /template/device/config/input`) to build the variable payloads; `devices` is a **map**; has `UpgradeState` (list → set → map) |
| `sdwan_activate_centralized_policy` | Async activate/deactivate action, not an object |
| `sdwan_activate_topology_group` | Async deploy of a topology group |
| `sdwan_configuration_group_devices`, `sdwan_policy_group_devices` | Map keyed by device ID; associate/disassociate deltas; variable typing from schema; deploy + wait + retry while "deploy in progress"; `retain_devices` hand-over between states; encrypted variable handling; `ValidateConfig` |
| `sdwan_network_hierarchy_node` | Payload shape differs for `group` / `region` / `site`; `ValidateConfig` per type |
| `sdwan_network_hierarchy_cflowd`, `sdwan_network_hierarchy_security_logging` | Singleton settings on hierarchy nodes with custom payloads |
| `sdwan_wan_edge_certificate_validate` | Action on devices' certificate state |
| `sdwan_send_wan_edge_list_to_controllers` | Pure action with drift detection via `ModifyPlan` |

Hybrids (generated files with some sections owned by hand): `sdwan_tag` (device association with overlap handling), `sdwan_configuration_group` / `sdwan_policy_group` / `sdwan_topology_group` (versioning and delete safety), `sdwan_cisco_system_feature_template`, the `*_vpn_interface_ethernet_feature` parcels, `sdwan_policy_object_feature_profile`, and others.

---

## 2. Approach 1 — Hybrid: take over a generated section

### 2.1 How it works

Recall the merge rules (chapter 04 §5.1): code between `//template:begin X` and `//template:end X` is replaced on regeneration; everything else is preserved. So:

1. Open the generated file, e.g. `internal/provider/resource_sdwan_tag.go`.
2. Find the section you want to own, e.g.

```go
// Section below is generated&owned by "gen/generator.go". //template:begin create
func (r *TagResource) Create(ctx context.Context, req resource.CreateRequest, resp *resource.CreateResponse) {
	...
}
// End of section. //template:end create
```

3. **Delete the two marker lines** (keep the function).
4. Edit the function freely.
5. Regenerate (`make gen NAME="Tag"`) and confirm with `git diff` that your function survived and other sections were still updated.

That is exactly what `sdwan_tag` did. After customisation, `resource_sdwan_tag.go` has only three generated sections left (`imports`, `model`, `import`), and between them hand-written `deviceTagOverlap`, `Create`, `Read`, `Update`, `Delete`:

```go
// End of section. //template:end model

// A single associate call fully replaces a named device's tag membership
// with whatever it names for that device, so we must find which other
// tags currently sit on the devices we're touching and re-assert those
func (r *TagResource) deviceTagOverlap(ctx context.Context, selfId string, deviceIds []string) (map[string][]string, error) {
	...
}

func (r *TagResource) Create(ctx context.Context, req resource.CreateRequest, resp *resource.CreateResponse) {
	...
	r.updateMutex.Lock()
	defer r.updateMutex.Unlock()

	body := plan.toBody(ctx)
	res, err := r.client.Post(plan.getPath(), body)
	...
	existingTags, err := r.client.Get(plan.getPath())
	...
	plan.Id = types.StringValue(existingTags.Get("#(name==\"" + plan.Name.ValueString() + "\").id").String())

	if len(plan.Devices.Elements()) > 0 {
		... compute overlap, POST /v1/tags/associate, roll back the tag on failure,
		... wait for the returned taskId with helpers.WaitForActionToComplete
	}
	diags = resp.State.Set(ctx, &plan)
	resp.Diagnostics.Append(diags...)
}
```

and `model_sdwan_tag.go` kept `types`, `getPath`, `hasChanges`, `updateVersions` generated while `toBody`, `fromBody`, `getPathById`, `toBodyDeviceAssociation`, `deviceIds`, … are hand-written.

### 2.2 Rules and pitfalls

- **Imports**: the `imports` section is still generated. If your custom code needs an import the template doesn't emit, `goimports` (part of `make gen`) adds it — but the next regeneration replaces the `imports` section with the template's list and `goimports` adds it back. That works, but it's fragile. If it keeps breaking, take over `imports` too.
- **Schema changes still flow** through the `model` section (schema) and `types` section (struct). If you add an attribute to the YAML, the struct and schema update automatically, but **your** hand-written `toBody`/`fromBody` won't know about it. Update them by hand.
- **New template sections aren't added** to files that lack them. If a template gains a section later, hybrid files won't get it automatically.
- Prefer taking over the **smallest** section that solves the problem. Owning `toBody` alone is much cheaper to maintain than owning all CRUD.
- Leave a comment above the taken-over function explaining **why** it's custom; future maintainers will thank you.

### 2.3 Getting a section back

Paste the two marker lines back around the function (exact text `//template:begin <name>` / `//template:end <name>`) and regenerate; the generator will replace the content. Or delete the file and regenerate it from scratch, then re-apply any other customisations.

---

## 3. Approach 2 — Keep a YAML definition, own the Go code

Why keep YAML for a hand-written resource?

- **Registration** in `provider.go` happens automatically for generic definitions (unless `resource.go`/`data_source.go` is skipped).
- The **data source** may still be perfectly generatable.
- **Examples** and docs categories come for free.
- The YAML documents the API mapping for readers.

Two variants are in use:

### 3.1 Skip the templates you own

```yaml
# network_hierarchy_node.yaml
# Model and Resource files are created manually since there are some custom logic involved in
# handling the different payload structure for group/region/site.
---
name: Network Hierarchy Node
rest_endpoint: /v1/network-hierarchy/%s
id_attribute: created.0.uuid
doc_category: Network Hierarchy
minimum_version: "20.15"
skip_templates: ["model.go", "resource.go", "data_source_test.go"]
attributes: ...
```

Effects: no `model.go`/`resource.go`/`data_source_test.go` rendered; **`resource.go` skipped ⇒ not registered automatically** ⇒ `NewNetworkHierarchyNodeResource` is listed explicitly at the bottom of `Resources()` in `gen/templates/provider.go`. The data source (`data_source.go`) is still rendered from the template… but in this case the hand-written data source file has no markers, so it is left untouched (and still registered, since `data_source.go` isn't skipped).

### 3.2 Don't skip, rely on "no markers ⇒ untouched"

```yaml
# configuration_group_devices.yaml
# Hand-written: devices is a map keyed by device ID, which the generator can't express. The Go
# files have no generator sections (resource.go can't be skipped: that unregisters the resource).
# The attributes below document the API mapping only.
skip_templates: ["model.go", "resource_test.go", "resource.tf"]
no_data_source: true
```

`resource.go` is rendered but the existing hand-written file has no markers, so the merge keeps it verbatim. The resource is auto-registered. `resource.tf` (example) and `resource_test.go` are skipped because they're hand-written too.

> ⚠️ If you ever **delete** the hand-written `resource_sdwan_configuration_group_devices.go`, the next `make gen` will create a *generated* one in its place (which won't compile against the hand-written model). Keep that in mind when refactoring.

---

## 4. Approach 3 — Fully hand-written resource, step by step

We'll build `sdwan_example_widget`, a CRUD resource for a hypothetical `/v1/example/widgets/` endpoint, using exactly the conventions of this repo. Then we'll look at how the real action-style resource `sdwan_send_wan_edge_list_to_controllers` differs.

### Step 0 — Decide the Terraform shape

Write the HCL you want users to write **first**:

```hcl
resource "sdwan_example_widget" "w" {
  name        = "W1"
  description = "My widget"
  enabled     = true
  tags        = ["blue", "green"]
}
```

Decide for each attribute: Required/Optional/Computed, type, validation, does changing it force replacement, what's the import ID, how do you detect deletion.

### Step 1 — License header

Every Go file in the repo starts with the MPL-2.0 header used by the generated files (copy it from any file, lines 1–16). Keep it for consistency and CI/legal hygiene.

### Step 2 — The model file `internal/provider/model_sdwan_example_widget.go`

```go
package provider

import (
	"context"
	"net/url"

	"github.com/CiscoDevNet/terraform-provider-sdwan/internal/provider/helpers"
	"github.com/hashicorp/terraform-plugin-framework/types"
	"github.com/tidwall/gjson"
	"github.com/tidwall/sjson"
)

// ExampleWidget is the Terraform model of sdwan_example_widget.
type ExampleWidget struct {
	Id          types.String `tfsdk:"id"`
	Name        types.String `tfsdk:"name"`
	Description types.String `tfsdk:"description"`
	Enabled     types.Bool   `tfsdk:"enabled"`
	Tags        types.Set    `tfsdk:"tags"`
}

func (data ExampleWidget) getPath() string {
	return "/v1/example/widgets/"
}

func (data ExampleWidget) getPathById() string {
	return data.getPath() + url.QueryEscape(data.Id.ValueString())
}

func (data ExampleWidget) toBody(ctx context.Context) string {
	body := ""
	body, _ = sjson.Set(body, "name", data.Name.ValueString())
	if !data.Description.IsNull() {
		body, _ = sjson.Set(body, "description", data.Description.ValueString())
	}
	if !data.Enabled.IsNull() {
		body, _ = sjson.Set(body, "enabled", data.Enabled.ValueBool())
	}
	if !data.Tags.IsNull() {
		var tags []string
		data.Tags.ElementsAs(ctx, &tags, false)
		body, _ = sjson.Set(body, "tags", tags)
	}
	return body
}

func (data *ExampleWidget) fromBody(ctx context.Context, res gjson.Result) {
	data.Name = types.StringValue(res.Get("name").String())
	if v := res.Get("description"); v.Exists() && v.String() != "" {
		data.Description = types.StringValue(v.String())
	} else {
		data.Description = types.StringNull()
	}
	if v := res.Get("enabled"); v.Exists() {
		data.Enabled = types.BoolValue(v.Bool())
	} else {
		data.Enabled = types.BoolNull()
	}
	if v := res.Get("tags"); v.Exists() && len(v.Array()) > 0 {
		data.Tags = helpers.GetStringSet(v.Array())
	} else {
		data.Tags = types.SetNull(types.StringType)
	}
}
```

Conventions mirrored from generated models:
- Value receiver for readers, pointer receiver for `fromBody`.
- `fromBody` maps **absent or empty** to **null**, so an unset optional attribute never shows a diff (`""` vs null).
- No `Id` in `fromBody` — the ID comes from state.

### Step 3 — The resource file `internal/provider/resource_sdwan_example_widget.go`

```go
package provider

import (
	"context"
	"fmt"
	"strings"
	"sync"

	"github.com/CiscoDevNet/terraform-provider-sdwan/internal/provider/helpers"
	"github.com/hashicorp/terraform-plugin-framework-validators/stringvalidator"
	"github.com/hashicorp/terraform-plugin-framework/path"
	"github.com/hashicorp/terraform-plugin-framework/resource"
	"github.com/hashicorp/terraform-plugin-framework/resource/schema"
	"github.com/hashicorp/terraform-plugin-framework/resource/schema/planmodifier"
	"github.com/hashicorp/terraform-plugin-framework/resource/schema/stringplanmodifier"
	"github.com/hashicorp/terraform-plugin-framework/schema/validator"
	"github.com/hashicorp/terraform-plugin-framework/types"
	"github.com/hashicorp/terraform-plugin-log/tflog"
	"github.com/netascode/go-sdwan"
)

// Compile-time interface checks
var _ resource.Resource = &ExampleWidgetResource{}
var _ resource.ResourceWithImportState = &ExampleWidgetResource{}
var _ resource.ResourceWithValidateConfig = &ExampleWidgetResource{}

func NewExampleWidgetResource() resource.Resource {
	return &ExampleWidgetResource{}
}

type ExampleWidgetResource struct {
	client      *sdwan.Client
	updateMutex *sync.Mutex
}

func (r *ExampleWidgetResource) Metadata(ctx context.Context, req resource.MetadataRequest, resp *resource.MetadataResponse) {
	resp.TypeName = req.ProviderTypeName + "_example_widget"
}

func (r *ExampleWidgetResource) Schema(ctx context.Context, req resource.SchemaRequest, resp *resource.SchemaResponse) {
	resp.Schema = schema.Schema{
		MarkdownDescription: helpers.NewAttributeDescription("This resource can manage an Example Widget.").AddMinimumVersionDescription("20.15.0").String,
		Attributes: map[string]schema.Attribute{
			"id": schema.StringAttribute{
				MarkdownDescription: "The id of the object",
				Computed:            true,
				PlanModifiers: []planmodifier.String{
					stringplanmodifier.UseStateForUnknown(),
				},
			},
			"name": schema.StringAttribute{
				MarkdownDescription: "The name of the widget",
				Required:            true,
				PlanModifiers: []planmodifier.String{
					stringplanmodifier.RequiresReplace(),
				},
				Validators: []validator.String{
					stringvalidator.LengthBetween(1, 128),
				},
			},
			"description": schema.StringAttribute{
				MarkdownDescription: "The description of the widget",
				Optional:            true,
			},
			"enabled": schema.BoolAttribute{
				MarkdownDescription: "Whether the widget is enabled",
				Optional:            true,
			},
			"tags": schema.SetAttribute{
				MarkdownDescription: "Tags attached to the widget",
				ElementType:         types.StringType,
				Optional:            true,
			},
		},
	}
}

func (r *ExampleWidgetResource) Configure(_ context.Context, req resource.ConfigureRequest, _ *resource.ConfigureResponse) {
	if req.ProviderData == nil {
		return
	}
	r.client = req.ProviderData.(*SdwanProviderData).Client
	r.updateMutex = req.ProviderData.(*SdwanProviderData).UpdateMutex
}

// ValidateConfig runs before the provider is configured: no API calls possible here.
func (r *ExampleWidgetResource) ValidateConfig(ctx context.Context, req resource.ValidateConfigRequest, resp *resource.ValidateConfigResponse) {
	var config ExampleWidget
	resp.Diagnostics.Append(req.Config.Get(ctx, &config)...)
	if resp.Diagnostics.HasError() {
		return
	}
	// Unknown values (e.g. from other resources) are "not decided yet": never error on them.
	if !config.Enabled.IsNull() && !config.Enabled.IsUnknown() && !config.Enabled.ValueBool() &&
		!config.Tags.IsNull() && !config.Tags.IsUnknown() && len(config.Tags.Elements()) > 0 {
		resp.Diagnostics.AddAttributeError(path.Root("tags"), "Invalid Attribute Combination", "`tags` cannot be set on a disabled widget.")
	}
}

func (r *ExampleWidgetResource) Create(ctx context.Context, req resource.CreateRequest, resp *resource.CreateResponse) {
	var plan ExampleWidget
	resp.Diagnostics.Append(req.Plan.Get(ctx, &plan)...)
	if resp.Diagnostics.HasError() {
		return
	}
	tflog.Debug(ctx, fmt.Sprintf("%s: Beginning Create", plan.Name.ValueString()))

	res, err := r.client.Post(plan.getPath(), plan.toBody(ctx))
	if err != nil {
		resp.Diagnostics.AddError("Client Error", fmt.Sprintf("Failed to configure object (POST), got error: %s, %s", err, res.String()))
		return
	}
	plan.Id = types.StringValue(res.Get("id").String())

	tflog.Debug(ctx, fmt.Sprintf("%s: Create finished successfully", plan.Name.ValueString()))
	resp.Diagnostics.Append(resp.State.Set(ctx, &plan)...)
}

func (r *ExampleWidgetResource) Read(ctx context.Context, req resource.ReadRequest, resp *resource.ReadResponse) {
	var state ExampleWidget
	resp.Diagnostics.Append(req.State.Get(ctx, &state)...)
	if resp.Diagnostics.HasError() {
		return
	}
	res, err := r.client.Get(state.getPathById())
	if strings.Contains(res.Get("error.message").String(), "not found") {
		resp.State.RemoveResource(ctx) // deleted outside Terraform → plan will re-create
		return
	} else if err != nil {
		resp.Diagnostics.AddError("Client Error", fmt.Sprintf("Failed to retrieve object (GET), got error: %s, %s", err, res.String()))
		return
	}
	state.fromBody(ctx, res)
	resp.Diagnostics.Append(resp.State.Set(ctx, &state)...)
}

func (r *ExampleWidgetResource) Update(ctx context.Context, req resource.UpdateRequest, resp *resource.UpdateResponse) {
	var plan, state ExampleWidget
	resp.Diagnostics.Append(req.Plan.Get(ctx, &plan)...)
	resp.Diagnostics.Append(req.State.Get(ctx, &state)...)
	if resp.Diagnostics.HasError() {
		return
	}
	r.updateMutex.Lock()
	res, err := r.client.Put(plan.getPathById(), plan.toBody(ctx))
	r.updateMutex.Unlock()
	if err != nil {
		resp.Diagnostics.AddError("Client Error", fmt.Sprintf("Failed to configure object (PUT), got error: %s, %s", err, res.String()))
		return
	}
	resp.Diagnostics.Append(resp.State.Set(ctx, &plan)...)
}

func (r *ExampleWidgetResource) Delete(ctx context.Context, req resource.DeleteRequest, resp *resource.DeleteResponse) {
	var state ExampleWidget
	resp.Diagnostics.Append(req.State.Get(ctx, &state)...)
	if resp.Diagnostics.HasError() {
		return
	}
	res, err := r.client.Delete(state.getPathById())
	if err != nil && !strings.Contains(res.Get("error.message").String(), "not found") {
		resp.Diagnostics.AddError("Client Error", fmt.Sprintf("Failed to delete object (DELETE), got error: %s, %s", err, res.String()))
		return
	}
	resp.State.RemoveResource(ctx)
}

func (r *ExampleWidgetResource) ImportState(ctx context.Context, req resource.ImportStateRequest, resp *resource.ImportStateResponse) {
	resource.ImportStatePassthroughID(ctx, path.Root("id"), req, resp)
}
```

Design notes:
- `Create`/`Update` save the **plan**, not the API response, to obey "state must equal plan for known values".
- `Read` is the only place that trusts the API, and it's what import relies on.
- `ValidateConfig` uses `AddAttributeError` here because nothing is secret; for secrets use resource-scoped `AddError` (chapter 10).
- The real "not found" message of your endpoint must be discovered on a Manager (`curl` it with a bogus ID).

### Step 4 — Register it

Edit **`gen/templates/provider.go`** (not `internal/provider/provider.go`) and add the constructor to the explicit list:

```go
		NewWANEdgeCertificateValidateResource,
		NewWANEdgeCertificateSendResource,
		NewExampleWidgetResource,          // ← new
	}
```

Regenerate so `internal/provider/provider.go` picks it up:

```bash
go run gen/generator.go "System Banner"   # any name; provider.go is always re-rendered
go run golang.org/x/tools/cmd/goimports -w internal/provider/
go vet ./internal/provider/
```

(A data source would go into `DataSources()` the same way.)

### Step 5 — Example and docs

1. Create `examples/resources/sdwan_example_widget/resource.tf` (the HCL from step 0) and, if importable, `examples/resources/sdwan_example_widget/import.sh`:

```bash
terraform import sdwan_example_widget.example "f6b2c44c-693c-4763-b010-895aa3d236bd"
```

2. Give it a registry sub-category: add it to `extraDocs` in `gen/doc_category.go`:

```go
var extraDocs = map[string]string{
	"attach_feature_device_template":    "(Classic) Device Templates",
	...
	"example_widget":                    "Inventory",
}
```

3. Run `tfplugindocs` and `doc_category` (or `make gen`), then check `docs/resources/example_widget.md`.

### Step 6 — Tests

Offline test for `ValidateConfig` (no Manager; this exact test was run and passes):

```go
// internal/provider/example_widget_offline_test.go  — NOT named like generated tests
package provider

import (
	"regexp"
	"testing"

	"github.com/hashicorp/terraform-plugin-testing/helper/resource"
)

func TestExampleWidgetDisabledWithTags(t *testing.T) {
	resource.Test(t, resource.TestCase{
		ProtoV6ProviderFactories: testAccProtoV6ProviderFactories,
		Steps: []resource.TestStep{{
			Config: `
resource "sdwan_example_widget" "test" {
  name    = "w1"
  enabled = false
  tags    = ["a"]
}
`,
			PlanOnly:    true,
			ExpectError: regexp.MustCompile("cannot be set on a disabled widget"),
		}},
	})
}
```

```bash
TF_ACC=1 go test ./internal/provider/ -run TestExampleWidget -count 1
```

Plus a real acceptance test (`resource_sdwan_example_widget_test.go`, gated by an env var tag like the generated ones, with `PreCheck: func() { testAccPreCheck(t) }`, a create step, an update step with checks, and an `ImportState: true, ImportStateVerify: true` step). See chapter 11.

### Step 7 — CHANGELOG

Add `- Add sdwan_example_widget resource` under the unreleased version in `CHANGELOG.md`.

---

## 5. The real thing: an action resource with drift detection

`sdwan_send_wan_edge_list_to_controllers` shows how to model an **action** (push the WAN edge list to controllers) as a resource.

Schema: `id` (computed, placeholder `"push"`), `version` (optional, user-bumped trigger), `synced` (computed, server sync status).

Key ideas:

```go
var _ resource.ResourceWithModifyPlan = &WANEdgeCertificateSendResource{}

// ModifyPlan queries the Manager for pending controller drift at plan time. When controllers are
// out of sync it marks the computed synced attribute unknown, which plans an update and triggers a
// new push even if the version input did not change.
func (r *WANEdgeCertificateSendResource) ModifyPlan(ctx context.Context, req resource.ModifyPlanRequest, resp *resource.ModifyPlanResponse) {
	if req.State.Raw.IsNull() || req.Plan.Raw.IsNull() {   // create or destroy: nothing to do
		return
	}
	if r.client == nil {                                   // provider not configured (e.g. unknown URL)
		return
	}
	var plan, state WANEdgeCertificatePush
	resp.Diagnostics.Append(req.Plan.Get(ctx, &plan)...)
	resp.Diagnostics.Append(req.State.Get(ctx, &state)...)
	if resp.Diagnostics.HasError() {
		return
	}
	// If version is changing the update is already planned; don't query live drift (non-deterministic
	// between plan and apply → "inconsistent final plan").
	if plan.Version.IsUnknown() || !plan.Version.Equal(state.Version) {
		return
	}
	outOfSync, err := helpers.GetControllersOutOfSyncCount(ctx, r.client)
	if err != nil {
		tflog.Warn(ctx, fmt.Sprintf("Failed to read controller sync status during plan, got error: %s", err))
		return   // never block planning on a transient read failure
	}
	if outOfSync > 0 {
		resp.Diagnostics.Append(resp.Plan.SetAttribute(ctx, path.Root("synced"), types.BoolUnknown())...)
	}
}
```

- **Read** refreshes `synced` from the Manager (and keeps prior state on a transient failure).
- **Create/Update** push only when needed (`outOfSync > 0 || versionChanged`), wait with `helpers.WaitForActionToComplete`, then re-read and **warn** if still out of sync.
- **Delete** only removes from state ("Removing this resource does not un-push").
- The push itself lives in the model (`model_sdwan_wan_edge_certificate_push.go`):

```go
func (data WANEdgeCertificatePush) push(ctx context.Context, client *sdwan.Client, taskTimeout *int64) error {
	res, err := client.Post("/certificate/vedge/list?action=push", "{}")
	if err != nil {
		return fmt.Errorf("%s, %s", err, res.String())
	}
	actionId := res.Get("sendToControllerId").String()
	if actionId == "" {
		actionId = res.Get("id").String()
	}
	if actionId == "" {
		return fmt.Errorf("certificate push returned no action ID: %s", res.String())
	}
	err, _ = helpers.WaitForActionToComplete(ctx, client, actionId, taskTimeout)
	return err
}
```

Pattern to copy for any "action" resource:
1. A user-controlled trigger attribute (`version`), à la `null_resource.triggers`.
2. A computed status attribute refreshed in `Read`.
3. `ModifyPlan` that marks the status unknown when the live system drifted.
4. Idempotent apply: check before acting.
5. `Delete` = forget.

---

## 6. Checklist for hand-written resources

- [ ] License header.
- [ ] Compile-time interface assertions (`var _ resource.ResourceWith... = &X{}`).
- [ ] `Configure` guards `req.ProviderData == nil`.
- [ ] `Create`/`Update` return state equal to plan for every known attribute; computed attributes set explicitly.
- [ ] `Read` maps absent/empty to null; removes resource on the endpoint's real "not found" message.
- [ ] `Read` can rebuild everything from the API alone (import works).
- [ ] Long-running operations polled with `helpers.WaitForActionToComplete` (respecting `task_timeout`) and warnings surfaced.
- [ ] Shared `UpdateMutex` around writes that conflict with other resources.
- [ ] Registered in `gen/templates/provider.go` (or via a YAML definition) and regenerated.
- [ ] Example `resource.tf` (+ `import.sh`), docs category (`extraDocs` or YAML `doc_category`).
- [ ] Offline tests for validation logic, acceptance test for CRUD + import.
- [ ] File names don't collide with generated name patterns.
- [ ] `CHANGELOG.md` entry.
