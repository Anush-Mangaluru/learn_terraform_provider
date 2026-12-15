# 00 — Prerequisites: Go and tooling

This chapter lists exactly which Go language features and which tools you need to be productive in `terraform-provider-sdwan`, and nothing more. If you already write Go daily, skim the tables and jump to "Clone and build".

---

## 1. Tools to install

| Tool | Version used by the repo | Why you need it | How to check |
|---|---|---|---|
| Go | `go 1.26.0` (see `go.mod`) | Compiles the provider, runs the generator (`go run gen/generator.go`), runs tests | `go version` |
| Terraform CLI | ≥ 1.11 (CI pins `1.14.6` for docs; acceptance matrix covers `1.10.*`, `1.11.*`, `1.14.6`) | `terraform fmt` of examples, `tfplugindocs` needs it to read the provider schema, acceptance tests drive it | `terraform version` |
| Git | any | Obviously | `git --version` |
| Python 3 + `yamale` | Python 3.10 in CI | CI validates every YAML definition against `gen/schema/schema.yaml` | `pip install yamale` then `yamale -s gen/schema/schema.yaml gen/definitions/` |
| `make` | any | `make gen` and `make test` wrappers in `GNUmakefile` | `make --version` |
| (optional) Delve `dlv` | latest | Step-through debugging of the provider (chapter 13) | `go install github.com/go-delve/delve/cmd/dlv@latest` |
| (optional) `jq` | any | Inspecting the JSON schema models in `gen/models/` | `jq --version` |

> Why Terraform ≥ 1.11 specifically? Since 0.12.0 the provider has write-only attributes (`*_wo`). `tfplugindocs` asks the Terraform binary for the provider schema; Terraform older than 1.11 does not understand write-only attributes, so the regenerated documentation would not match what is committed and CI's `git diff --exit-code` would fail. The comment in `.github/workflows/test.yml` says exactly this.

Go tools that are **not** installed globally but are pinned through `go.mod` and invoked with `go run`:

```go
// tools/tools.go
//go:build tools

package tools

import (
	// Documentation generation
	_ "github.com/hashicorp/terraform-plugin-docs/cmd/tfplugindocs"
	// Code generation
	_ "golang.org/x/tools/cmd/goimports"
	_ "gopkg.in/yaml.v3"
)
```

This is the standard Go "tools.go" pattern: the blank imports behind a build tag that is never set make `go mod tidy` keep these modules in `go.mod`/`go.sum`, so `go run github.com/hashicorp/terraform-plugin-docs/cmd/tfplugindocs` always runs the exact pinned version for every contributor and in CI.

---

## 2. The Go you actually need

You do not need generics, channels, or goroutines to work on 99 % of this codebase. You do need the following, and you will see each of them hundreds of times.

### 2.1 Packages, modules and the `internal/` rule

- The module path is `github.com/CiscoDevNet/terraform-provider-sdwan`.
- Everything Terraform-related lives in package `provider` under `internal/provider/`. Because the directory is called `internal`, no other module can import it — it is private to this repository.
- Helper functions live in a sub-package `internal/provider/helpers` and are imported as `"github.com/CiscoDevNet/terraform-provider-sdwan/internal/provider/helpers"`.
- All ~1,390 files in `internal/provider/` share **one** package namespace. That is why every generated type has a unique, CamelCased name (`SystemBanner`, `SystemBannerProfileParcelResource`, `SystemBannerProfileParcelDataSource`) — two definitions with the same name would not compile.

### 2.2 Structs with tags

The Terraform framework maps Terraform attributes to Go struct fields through the `tfsdk` struct tag:

```go
// generated: internal/provider/model_sdwan_system_banner_feature.go
type SystemBanner struct {
	Id               types.String `tfsdk:"id"`
	Version          types.Int64  `tfsdk:"version"`
	Name             types.String `tfsdk:"name"`
	Description      types.String `tfsdk:"description"`
	FeatureProfileId types.String `tfsdk:"feature_profile_id"`
	Login            types.String `tfsdk:"login"`
	LoginVariable    types.String `tfsdk:"login_variable"`
	Motd             types.String `tfsdk:"motd"`
	MotdVariable     types.String `tfsdk:"motd_variable"`
}
```

Rules you must respect (the framework checks them at runtime and errors otherwise):
- Every attribute in the schema must have exactly one struct field with a matching `tfsdk` tag, and vice versa.
- Field types must match the schema type: `types.String` ↔ `schema.StringAttribute`, `types.Int64` ↔ `Int64Attribute`, `types.Bool` ↔ `BoolAttribute`, `types.Float64` ↔ `Float64Attribute`, `types.Set`/`types.List` ↔ `SetAttribute`/`ListAttribute` of primitives, and a Go slice of structs (`[]TransportRoutingOSPFRedistributes`) ↔ `ListNestedAttribute`/`SetNestedAttribute`.

### 2.3 Methods with value vs pointer receivers

```go
func (data SystemBanner) toBody(ctx context.Context) string { ... }             // value receiver: reads only
func (data *SystemBanner) fromBody(ctx context.Context, res gjson.Result, fullRead bool) { ... } // pointer receiver: mutates
```

Generated models consistently use a **value receiver** for anything that only reads (`toBody`, `getPath`, `getModel`) and a **pointer receiver** for anything that writes into the struct (`fromBody`, `updateVersions`, `processImport`). When you write custom code, follow the same rule or your mutations will silently be lost on a copy.

### 2.4 Interfaces and compile-time assertions

The framework is interface-driven. A resource is "any type that implements `resource.Resource`". Optional capabilities are separate interfaces. The repo asserts them at compile time with blank variables:

```go
var _ resource.Resource = &SystemBannerProfileParcelResource{}
var _ resource.ResourceWithImportState = &SystemBannerProfileParcelResource{}
var _ resource.ResourceWithValidateConfig = &TransportRoutingOSPFProfileParcelResource{}
var _ resource.ResourceWithModifyPlan = &WANEdgeCertificateSendResource{}
var _ resource.ResourceWithUpgradeState = &AttachFeatureDeviceTemplateResource{}
```

If you forget to implement a method, the build fails right there instead of Terraform silently ignoring your capability. Always add these lines when writing a resource by hand.

### 2.5 Error handling and "diagnostics"

Go functions return `error`. The framework, however, collects problems in `diag.Diagnostics` (a slice of errors and warnings that Terraform will print). The idiom you will see in every CRUD function:

```go
diags := req.Plan.Get(ctx, &plan)
resp.Diagnostics.Append(diags...)
if resp.Diagnostics.HasError() {
	return
}
```

and for API errors:

```go
res, err := r.client.Post(plan.getPath(), body)
if err != nil {
	resp.Diagnostics.AddError("Client Error", fmt.Sprintf("Failed to configure object (POST), got error: %s, %s", err, res.String()))
	return
}
```

### 2.6 `context.Context`

Every framework method receives a `ctx`. You pass it along (to `req.Plan.Get(ctx, ...)`, `tflog.Debug(ctx, ...)`, etc.). You rarely need to do anything else with it.

### 2.7 `text/template`

The generator is just Go's standard `text/template` package with a custom function map. You need to be able to read:

```gotemplate
{{- range .Attributes}}           // loop
{{- if .Mandatory}} ... {{- end}} // condition
{{camelCase .Name}}               // call a helper function from the FuncMap
{{$parentGo := toGoName .TfName}} // template variable
{{.}} / {{$}}                      // current item / root object
```

The leading/trailing `-` in `{{-` / `-}}` trims whitespace. Chapter 04 explains the full function map.

### 2.8 JSON without structs: `gjson` and `sjson`

This provider never unmarshals API responses into Go structs. Instead:

- **`github.com/tidwall/sjson`** builds JSON request bodies by path: `body, _ = sjson.Set(body, "data.login.optionType", "global")`.
- **`github.com/tidwall/gjson`** reads response JSON by path: `res.Get("payload.data.login.value").String()`. Paths use dots; `#` means array length / iterate; `#(key=="x")` is a query.

The `go-sdwan` client's response type is literally `type Res = gjson.Result`, so every `res` you see in CRUD code is a gjson result.

Spend 20 minutes on the README of each library (https://github.com/tidwall/gjson, https://github.com/tidwall/sjson) — it will pay back immediately.

---

## 3. Clone and build

```bash
git clone https://github.com/CiscoDevNet/terraform-provider-sdwan.git
cd terraform-provider-sdwan

# Download modules (first time only)
go mod download

# Compile (≈10 s on an M-series Mac after modules are cached)
go build -o ./terraform-provider-sdwan .

# Or install into $(go env GOPATH)/bin so Terraform dev_overrides can find it
go install .
ls "$(go env GOPATH)/bin/terraform-provider-sdwan"
```

Sanity checks that need no SD-WAN Manager:

```bash
# Pure Go unit tests of helper functions
go test ./internal/provider/helpers/

# Offline "plan-only" provider tests (they exercise ValidateConfig; no Manager needed)
TF_ACC=1 go test ./internal/provider/ -run 'TestWriteOnly' -count 1

# Regenerate one definition and make sure the tree stays clean
go run gen/generator.go "System Banner"
go run golang.org/x/tools/cmd/goimports -w internal/provider/
terraform fmt -recursive ./examples/
git status --short     # should print nothing
```

If `git status` is not empty after regenerating an untouched definition, either your Terraform/Go versions differ from CI's, or you skipped a step (most often `terraform fmt`; see chapter 16).

---

## 4. Editor setup (VS Code)

- Install the official **Go** extension (gopls). The repo is large; the first index takes a minute.
- Install **HashiCorp Terraform** for the HCL examples.
- Install a **YAML** extension; you can point it at `gen/schema/schema.yaml`, although that file is a `yamale` schema, not JSON Schema, so treat it as documentation for the keys.
- Generated `.go` templates under `gen/templates/` start with `//go:build ignore`, so gopls will not try to compile them (they are not valid Go until rendered). The same build tag is on `gen/generator.go` and `gen/doc_category.go`, which is why you run them with `go run <file>` instead of `go build`.
