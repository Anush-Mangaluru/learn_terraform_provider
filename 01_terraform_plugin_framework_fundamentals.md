# 01 — Terraform Plugin Framework fundamentals

Before you can understand *why* the generated code looks the way it does, you need a precise mental model of what Terraform asks a provider to do, and in which order. This chapter teaches the framework concepts using snippets from this repository.

---

## 1. How Terraform and a provider talk

1. Terraform Core (the `terraform` binary) **starts the provider binary as a child process**.
2. They speak **gRPC** over a local socket using the **Terraform Plugin Protocol**. This provider uses **protocol version 6** (see `terraform-registry-manifest.json`: `"protocol_versions": ["6.0"]`).
3. The provider binary is a long-running gRPC server for the duration of one Terraform command (`plan`, `apply`, `import`, ...). Each Terraform command starts a fresh provider process.
4. You never write gRPC code. The **terraform-plugin-framework** library implements the protocol and calls *your* Go methods.

```go
// main.go (abridged)
func main() {
	opts := providerserver.ServeOpts{
		Address: "registry.terraform.io/CiscoDevNet/sdwan",
	}
	err := providerserver.Serve(context.Background(), provider.New(version), opts)
	if err != nil {
		log.Fatal(err.Error())
	}
}
```

`providerserver.Serve` starts the gRPC server; `provider.New(version)` returns a factory for the provider object (chapter 03).

### SDKv2 vs Plugin Framework

There are two HashiCorp libraries for writing providers:
- **terraform-plugin-sdk/v2** (older, `schema.Resource{ Create: ..., Schema: map[string]*schema.Schema{...} }`, `d.Get("x")`, `d.Set("x", ...)`).
- **terraform-plugin-framework** (newer, typed `types.String`, explicit null/unknown, plan modifiers, nested attributes, write-only attributes, protocol 6).

This provider uses **only the Plugin Framework**. When you search the internet for examples, make sure they are for the framework (imports start with `github.com/hashicorp/terraform-plugin-framework/...`), otherwise the code will not apply.

---

## 2. The objects you implement

| Object | Interface | In this repo |
|---|---|---|
| Provider | `provider.Provider` | `SdwanProvider` in `internal/provider/provider.go` |
| Resource | `resource.Resource` | e.g. `SystemBannerProfileParcelResource` → `sdwan_system_banner_feature` |
| Data source | `datasource.DataSource` | e.g. `SystemBannerProfileParcelDataSource` → `data "sdwan_system_banner_feature"` |

(The framework also supports ephemeral resources, functions, actions and list resources; this provider does not use them.)

### 2.1 Mandatory methods of a resource

```go
Metadata(ctx, resource.MetadataRequest, *resource.MetadataResponse)   // sets the type name, e.g. "sdwan_system_banner_feature"
Schema(ctx, resource.SchemaRequest, *resource.SchemaResponse)         // declares attributes
Create(ctx, resource.CreateRequest, *resource.CreateResponse)
Read(ctx, resource.ReadRequest, *resource.ReadResponse)
Update(ctx, resource.UpdateRequest, *resource.UpdateResponse)
Delete(ctx, resource.DeleteRequest, *resource.DeleteResponse)
```

### 2.2 Optional capabilities used in this repo

| Interface | Method | Used for | Example in repo |
|---|---|---|---|
| `ResourceWithConfigure` | `Configure` | Receive the API client created by the provider | every resource |
| `ResourceWithImportState` | `ImportState` | `terraform import` / `import {}` blocks | almost every resource |
| `ResourceWithValidateConfig` | `ValidateConfig` | Cross-attribute validation that cannot be expressed as a single-attribute validator | write-only secret rules, `sdwan_network_hierarchy_node`, `*_group_devices` |
| `ResourceWithModifyPlan` | `ModifyPlan` | Change the plan before it is shown (e.g. force an update when the remote side drifted) | `sdwan_send_wan_edge_list_to_controllers` |
| `ResourceWithUpgradeState` | `UpgradeState` | Migrate state written by an older schema version | `sdwan_attach_feature_device_template` (list → set → map) |
| `DataSourceWithConfigValidators` | `ConfigValidators` | Declarative rules like "exactly one of `id`/`name`" | every parcel data source |

---

## 3. Lifecycle: what happens on `terraform plan` and `terraform apply`

Below is the exact sequence of provider calls (simplified), and which method in this repo handles it.

### `terraform plan` (resource already exists in state)

1. `GetProviderSchema` → framework calls `Schema` on the provider and on every resource/data source.
2. `ValidateProviderConfig`, `ValidateResourceConfig` → schema validators run, then your `ValidateConfig` (if implemented). **The provider is not configured yet, no API client exists.** That is why the offline tests in `write_only_test.go` work without a Manager.
3. `ConfigureProvider` → `SdwanProvider.Configure` builds the `go-sdwan` client and logs in.
4. `ReadResource` (refresh) → your `Read` is called with the **prior state**; you call the API and return the **new state**. If the object is gone you call `resp.State.RemoveResource(ctx)` and Terraform plans a create.
5. `PlanResourceChange` → the framework computes a plan from config + refreshed state, applies **plan modifiers** and then calls your `ModifyPlan` (if implemented).
6. Terraform prints the diff.

### `terraform apply`

Steps 1–5 again, then:

7. `ApplyResourceChange` → one of `Create`, `Update` or `Delete` is called with the **planned new state** (`req.Plan`), the **prior state** (`req.State`) and the **raw configuration** (`req.Config`).
8. You call the API and write the resulting state with `resp.State.Set(ctx, &plan)`.

### `terraform import` / `import {}` blocks

1. `ImportResourceState` → your `ImportState` puts the minimum needed (usually just `id`, plus parent IDs) into state.
2. `ReadResource` → your `Read` fills in everything else from the API.

This is why import correctness depends entirely on `Read` being able to rebuild *all* attributes from the API response alone — see the "import flag" in chapter 10.

---

## 4. Config, plan and state

| Name | Where you get it | Contents |
|---|---|---|
| **Config** | `req.Config` | Exactly what the user wrote in HCL. Computed-only attributes are null. Write-only values are **only** available here. |
| **Plan** | `req.Plan` | Proposed new state: config values + computed values (possibly unknown) + plan modifier effects. |
| **State** | `req.State` (prior), `resp.State` (new) | What Terraform will persist in the `.tfstate` file. |

The golden rule enforced by Terraform after `Create`/`Update`:

> Every attribute that was **known** in the plan must have **exactly the same value** in the state you return. Only attributes that were **unknown** in the plan may be filled in freely.

If you break it, Terraform fails with **"Provider produced inconsistent result after apply"**. This is why generated `Create` simply saves the plan back (`resp.State.Set(ctx, &plan)`) after setting the computed `id` and `version`, instead of re-reading and saving what the API returned.

The complementary rule for `Read`:

> Whatever `Read` returns is compared with the config on the next plan. If `Read` returns something that differs from the config (e.g. the API normalised `"10.0.0.1/24"` to `"10.0.0.0/24"`, re-ordered a list, or returned a masked password), the user gets a **perpetual diff**.

Most of the complexity in the generated `fromBody` functions (list re-ordering by `id` keys, restoring encrypted values from state, ignoring empty strings) exists only to satisfy this rule.

---

## 5. Values: null, unknown and known

Every framework value type (`types.String`, `types.Int64`, `types.Bool`, `types.Float64`, `types.List`, `types.Set`, …) can be in one of three states:

| State | Meaning | Create with | Check with |
|---|---|---|---|
| **Null** | Not set / absent | `types.StringNull()` | `v.IsNull()` |
| **Unknown** | Will be known only after apply (e.g. depends on another resource's `id`) | `types.StringUnknown()` | `v.IsUnknown()` |
| **Known** | Has a value | `types.StringValue("x")` | `v.ValueString()` |

`ValueString()` on a null or unknown value returns `""` — it does **not** panic. This is convenient but dangerous: always check `IsNull()` first when "empty" and "absent" mean different things to the API.

How the generated code uses null to decide what to send (UX 2.0 example):

```go
// generated: model_sdwan_system_banner_feature.go → toBody
if !data.LoginVariable.IsNull() {               // user set login_variable → send a device variable
	body, _ = sjson.Set(body, path+"login.optionType", "variable")
	body, _ = sjson.Set(body, path+"login.value", data.LoginVariable.ValueString())
} else if data.Login.IsNull() {                 // user set nothing → send the default
	body, _ = sjson.Set(body, path+"login.optionType", "default")
	body, _ = sjson.Set(body, path+"login.value", "")
} else {                                        // user set login → send a global (constant) value
	body, _ = sjson.Set(body, path+"login.optionType", "global")
	body, _ = sjson.Set(body, path+"login.value", data.Login.ValueString())
}
```

---

## 6. Schemas

A schema is a `map[string]schema.Attribute`. Each attribute is one of:

- **Primitive**: `schema.StringAttribute`, `Int64Attribute`, `BoolAttribute`, `Float64Attribute`.
- **Collection of primitives**: `schema.ListAttribute{ElementType: types.StringType}`, `schema.SetAttribute{...}`, `schema.MapAttribute{...}`.
- **Nested**: `schema.ListNestedAttribute{NestedObject: schema.NestedAttributeObject{Attributes: ...}}`, `SetNestedAttribute`, `MapNestedAttribute`, `SingleNestedAttribute`.

This provider uses nested *attributes* (`redistributes = [{ protocol = "static" }]`), not nested *blocks* (`redistribute { protocol = "static" }`). Nested attributes are the modern framework style.

Attribute flags:

| Flag | Meaning |
|---|---|
| `Required: true` | Must be in config |
| `Optional: true` | May be in config |
| `Computed: true` | Provider sets it (can combine with `Optional` for "user may set, otherwise provider fills it") |
| `Sensitive: true` | Redacted in plan/apply output. **Still stored in state.** |
| `WriteOnly: true` | Never stored in plan or state; only available in `req.Config`. Requires Terraform ≥ 1.11. |
| `MarkdownDescription` | Rendered into the registry docs by `tfplugindocs` |
| `Validators` | Per-attribute validation |
| `PlanModifiers` | Adjust the plan for this attribute |
| `Default` | Static default (this repo does **not** use framework defaults; defaults are sent in the payload instead — see chapter 07) |

A real generated schema fragment:

```go
// generated: resource_sdwan_system_banner_feature.go
"id": schema.StringAttribute{
	MarkdownDescription: "The id of the Feature",
	Computed:            true,
	PlanModifiers: []planmodifier.String{
		stringplanmodifier.UseStateForUnknown(),
	},
},
"login": schema.StringAttribute{
	MarkdownDescription: helpers.NewAttributeDescription("").String,
	Optional:            true,
	Validators: []validator.String{
		stringvalidator.LengthBetween(1, 2048),
	},
},
```

---

## 7. Plan modifiers you will meet

| Modifier | Effect | Where it appears |
|---|---|---|
| `stringplanmodifier.UseStateForUnknown()` | For a computed attribute, reuse the prior state value instead of showing `(known after apply)` on every update | `id` of every resource |
| `stringplanmodifier.RequiresReplace()` (and the Int64/Bool/Set variants) | Changing this attribute destroys and re-creates the resource | generated from `requires_replace: true` in YAML, e.g. `sdwan_tag.name` |

Note that `version` (computed) has **no** `UseStateForUnknown`, so on every update Terraform shows `version = 3 -> (known after apply)`. That is intentional: other resources (configuration groups, device templates) reference `.version` to detect that a dependency changed (chapter 08 and 10).

---

## 8. Validators

From `github.com/hashicorp/terraform-plugin-framework-validators`:

| Validator | Generated from YAML |
|---|---|
| `stringvalidator.OneOf("a","b")` | `enum_values` (or enums discovered in the JSON schema) |
| `stringvalidator.LengthBetween(min,max)` / `LengthAtLeast` / `LengthAtMost` | `string_min_length` / `string_max_length` (or `minLength`/`maxLength` in the JSON schema) |
| `stringvalidator.RegexMatches(regexp.MustCompile(...), "")` | `string_patterns` (or `pattern` in the JSON schema) |
| `int64validator.Between(min,max)` / `AtLeast` / `AtMost` | `min_int` / `max_int` |
| `int64validator.Any(int64validator.Between(...), ...)` | `int_ranges` (disjoint ranges, from JSON schema `anyOf`) |
| `float64validator.Between` | `min_float` / `max_float` |
| `listvalidator.SizeAtLeast/SizeAtMost`, `setvalidator.…` | `min_list` / `max_list` |
| `datasourcevalidator.ExactlyOneOf(path.MatchRoot("id"), path.MatchRoot("name"))` | Data sources that support lookup by name |

---

## 9. Diagnostics: errors vs warnings

```go
resp.Diagnostics.AddError("Client Error", "...")      // aborts the operation, Terraform exits non-zero
resp.Diagnostics.AddWarning("Client Warning", "...")  // printed, operation continues
resp.Diagnostics.AddAttributeError(path.Root("x"), "...", "...") // points at a config line
```

This repo deliberately uses `AddError`/`AddWarning` (resource-scoped), **never** `AddAttributeError`, in `ValidateConfig` for secrets, because Terraform prints the offending configuration line next to an attribute-scoped diagnostic — which would leak the secret into CI logs even when the attribute is `Sensitive`. That reasoning is spelled out in a comment in every generated `ValidateConfig`.

---

## 10. Private state

Besides user-visible state, a resource can store opaque bytes in **private state** (`resp.Private.SetKey(ctx, "k", []byte("v"))`, `req.Private.GetKey(ctx, "k")`). Users never see it, but it survives between operations.

This provider uses private state for one important flag — "this `Read` is happening right after an import":

```go
// internal/provider/helpers/flag.go
func IsFlagImporting(ctx context.Context, req resource.ReadRequest) (bool, diag.Diagnostics) {
	v, diags := req.Private.GetKey(ctx, "importing")
	return slices.Equal(v, []byte("1")), diags
}
```

`ImportState` sets it to `"1"`; `Create` and `Read` reset it to `"0"`. Chapter 10 explains why `Read` behaves differently during import.

---

## 11. Logging

```go
tflog.Debug(ctx, fmt.Sprintf("%s: Beginning Create", plan.Name.ValueString()))
```

`tflog` (from `terraform-plugin-log`) writes structured logs that Terraform shows when `TF_LOG=DEBUG` (or `TF_LOG_PROVIDER=DEBUG`) is set. The HTTP client uses Go's `log/slog` instead; `SdwanProvider.Configure` calls `slog.SetLogLoggerLevel(slog.LevelDebug)` so the client's "HTTP Request: GET …" lines also show up in Terraform's debug log. See chapter 13.

---

## 12. Write-only attributes (Terraform ≥ 1.11)

A write-only attribute (`WriteOnly: true`) is a value that Terraform passes to the provider during apply but **never persists** in plan or state. The provider can only read it from `req.Config`:

```go
// generated pattern (profile parcel Update)
resp.Diagnostics.Append(req.Config.GetAttribute(ctx, path.Root("device_password_wo"), &plan.DevicePasswordWo)...)
```

Because Terraform cannot diff a value it never stores, you pair a write-only attribute with a normal "version" attribute that the user bumps to trigger an update (`device_password_wo_version`). This provider generates the trio `<attr>`, `<attr>_wo`, `<attr>_wo_version` automatically from `write_only_tf: true` — see chapter 10.

---

## 13. Acceptance testing in one paragraph

`terraform-plugin-testing` runs **real** Terraform against an in-process instance of your provider:

```go
resource.Test(t, resource.TestCase{
	PreCheck:                 func() { testAccPreCheck(t) },
	ProtoV6ProviderFactories: testAccProtoV6ProviderFactories,
	Steps: []resource.TestStep{
		{ Config: "...minimum HCL..." },
		{ Config: "...all attributes HCL...", Check: resource.ComposeTestCheckFunc(checks...) },
	},
})
```

Each step does `apply`, then `plan` again and fails if the second plan is not empty (perpetual diff detection), and finally destroys everything. `resource.Test` is skipped unless `TF_ACC=1`. Chapter 11 covers this repo's test conventions.

---

## 14. Further reading (official)

- Plugin Framework docs: https://developer.hashicorp.com/terraform/plugin/framework
  - Resources: …/framework/resources (Create/Read/Update/Delete/Import/ModifyPlan/UpgradeState/ValidateConfig pages)
  - Handling data: …/framework/handling-data (types, null/unknown, paths)
  - Write-only arguments: …/framework/resources/write-only-arguments
- Tutorial: "Implement a provider with the Terraform Plugin Framework" (HashiCups)
- Testing: https://developer.hashicorp.com/terraform/plugin/testing
- Docs generation: https://github.com/hashicorp/terraform-plugin-docs
