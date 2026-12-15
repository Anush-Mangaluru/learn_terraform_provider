# 03 — Provider bootstrap and the API client

This chapter follows the code from process start to the moment a resource gets its API client: `main.go` → `provider.New` → `Metadata`/`Schema`/`Configure` → `Resources()`/`DataSources()` → each resource's `Configure`. It also explains the `go-sdwan` HTTP client every resource depends on.

---

## 1. `main.go`

```go
package main

import (
	"context"
	"log"

	"github.com/CiscoDevNet/terraform-provider-sdwan/internal/provider"
	"github.com/hashicorp/terraform-plugin-framework/providerserver"
)

// Run the resource and datasource generation tool.
//go:generate go run gen/generator.go

// Format code and cleanup imports
//go:generate go run golang.org/x/tools/cmd/goimports -w internal/provider/

//go:generate terraform fmt -recursive ./examples/

// Run the docs generation tool
//go:generate go run github.com/hashicorp/terraform-plugin-docs/cmd/tfplugindocs

// Update documentation categories.
//go:generate go run gen/doc_category.go

var (
	// these will be set by the goreleaser configuration
	version string = "dev"
)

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

Points to notice:

1. **`//go:generate` directives define the full regeneration pipeline.** Running `go generate` (no arguments) in the repo root executes, in order: the generator for *all* definitions, `goimports`, `terraform fmt` on examples, `tfplugindocs`, and `doc_category.go`. This is exactly what CI runs before `git diff --exit-code`. `make gen NAME="..."` runs the same five steps but passes a definition name to the generator.
2. **`version`** is `"dev"` locally. GoReleaser overrides it at link time with `-ldflags "-X main.version={{.Version}}"`. In acceptance tests the provider is created with `New("test")`.
3. **`Address`** must equal the registry address users put in `required_providers { sdwan = { source = "CiscoDevNet/sdwan" } }`. It is also the key you use in `dev_overrides` (chapter 13).
4. There is **no `-debug` flag** in upstream `main.go`. If you want to attach Delve, add one locally (chapter 13 shows the 6-line patch). Don't commit it unless the maintainers want it.

---

## 2. `internal/provider/provider.go` — generated from `gen/templates/provider.go`

The entire file is one generator section named `provider`. To change provider-level behaviour you edit `gen/templates/provider.go` and regenerate.

### 2.1 Provider types

```go
// SdwanProvider defines the provider implementation.
type SdwanProvider struct {
	version string   // "dev", "test", or the release version
}

// SdwanProviderModel describes the provider configuration block (HCL → Go)
type SdwanProviderModel struct {
	Username          types.String `tfsdk:"username"`
	Password          types.String `tfsdk:"password"`
	URL               types.String `tfsdk:"url"`
	APIToken          types.String `tfsdk:"api_token"`
	Insecure          types.Bool   `tfsdk:"insecure"`
	Retries           types.Int64  `tfsdk:"retries"`
	TaskTimeout       types.Int64  `tfsdk:"task_timeout"`
	DeployOnOutOfDate types.Bool   `tfsdk:"deploy_on_out_of_date"`
}

// SdwanProviderData is what every resource/data source receives in Configure
type SdwanProviderData struct {
	Client            *sdwan.Client
	UpdateMutex       *sync.Mutex
	TaskTimeout       *int64
	DeployOnOutOfDate bool
}
```

`SdwanProviderData` is the single most important type for hand-written code: it is how you get the HTTP client, the shared mutex and the task timeout.

### 2.2 `Metadata`

```go
func (p *SdwanProvider) Metadata(_ context.Context, _ provider.MetadataRequest, resp *provider.MetadataResponse) {
	resp.TypeName = "sdwan"
	resp.Version = p.version
}
```

`TypeName = "sdwan"` is the prefix of every resource type. Resources build their own name as `req.ProviderTypeName + "_system_banner_feature"`.

### 2.3 `Schema` — the provider block

| Attribute | Env var fallback | Default | Notes |
|---|---|---|---|
| `url` | `SDWAN_URL` | — (required one way or the other) | Must **not** end with `/` — `Configure` rejects it |
| `username` | `SDWAN_USERNAME` | — | Required unless `api_token` |
| `password` | `SDWAN_PASSWORD` | — | `Sensitive` |
| `api_token` | `SDWAN_API_TOKEN` | — | `Sensitive`; alternative to username/password (bearer token) |
| `insecure` | `SDWAN_INSECURE` | `true` | Skip TLS verification |
| `retries` | `SDWAN_RETRIES` | `3` | `int64validator.Between(0, 9)` |
| `task_timeout` | `SDWAN_TASK_TIMEOUT` | `1500` (s) | Used by async action polling |
| `deploy_on_out_of_date` | `SDWAN_DEPLOY_ON_OUT_OF_DATE` | `true` | Group devices re-deploy when Manager reports them out of date |

Note: the defaults are **implemented in `Configure`**, not declared in the schema, because provider schemas cannot be `Computed`. This is the canonical pattern for provider configuration.

### 2.4 `Configure` — resolving config, env vars and defaults

For each attribute the template follows the same four-step pattern:

```go
var url string
if config.URL.IsUnknown() {
	// e.g. url = aws_instance.manager.public_ip during the first plan
	resp.Diagnostics.AddWarning("Unable to create client", "Cannot use unknown value as url")
	return
}
if config.URL.IsNull() {
	url = os.Getenv("SDWAN_URL")
} else {
	url = config.URL.ValueString()
}
if url == "" {
	resp.Diagnostics.AddError("Unable to find url", "URL cannot be an empty string")
	return
}
```

1. **Unknown** → return early with a *warning*. Terraform may configure a provider with unknown values during `plan` when the provider block depends on another resource; returning without data makes resources skip API calls during that plan.
2. **Null** → environment variable.
3. **Known** → use it.
4. Validate.

Then the client is created and authenticated **once per Terraform command**:

```go
var authMod func(*sdwan.Client)
if apiToken != "" {
	authMod = sdwan.WithToken(apiToken)
} else {
	authMod = sdwan.WithLogin(username, password)
}
c, err := sdwan.NewClient(url, insecure, authMod, sdwan.MaxRetries(int(retries)))
...
err = c.Authenticate()
...
data := SdwanProviderData{Client: &c, UpdateMutex: &sync.Mutex{}, TaskTimeout: &taskTimeout, DeployOnOutOfDate: deployOnOutOfDate}
resp.DataSourceData = &data
resp.ResourceData = &data
```

`resp.ResourceData` / `resp.DataSourceData` is the framework's dependency-injection channel. Whatever you put there is handed to every resource's and data source's `Configure`.

Also in `Configure`: `slog.SetLogLoggerLevel(slog.LevelDebug)`. The template does not import `log/slog`; `goimports` adds the import during `make gen`. (That is one reason `goimports` is a mandatory step of the pipeline.)

### 2.5 `Resources()` and `DataSources()` — registration

```gotemplate
func (p *SdwanProvider) Resources(ctx context.Context) []func() resource.Resource {
	return []func() resource.Resource{
		{{- range .FeatureTemplates}}
		New{{camelCase .Name}}FeatureTemplateResource,
		{{- end}}
		{{- range .ProfileParcels}}
		New{{camelCase .Name}}ProfileParcelResource,
		{{- end}}
		{{- range .Generic}}
		{{- if not .NoResource}}
		{{- if not (contains .SkipTemplates "resource.go")}}
		New{{camelCase .Name}}Resource,
		{{- end}}
		{{- end}}
		{{- end}}
		NewAttachFeatureDeviceTemplateResource,
		NewActivateCentralizedPolicyResource,
		NewActivateTopologyGroupResource,
		NewNetworkHierarchyNodeResource,
		NewNetworkHierarchyCflowdResource,
		NewNetworkHierarchySecurityLoggingResource,
		NewWANEdgeCertificateValidateResource,
		NewWANEdgeCertificateSendResource,
	}
}
```

Read this carefully, it encodes three registration mechanisms:

1. **Every** feature template and profile parcel definition is registered automatically.
2. Generic definitions are registered automatically **unless** `no_resource: true` **or** `"resource.go"` is in `skip_templates`.
3. Hand-written resources that have **no YAML definition at all** (or whose definition skips `resource.go`) are listed explicitly at the bottom.

Consequences you must remember:

- `sdwan_configuration_group_devices` and `sdwan_policy_group_devices` are fully hand-written, **yet they have a YAML definition** that does *not* skip `resource.go`. The YAML comment explains: "resource.go can't be skipped: that unregisters the resource". The generator does render `resource.go`, but the existing file has no markers, so the merge keeps the hand-written content unchanged (chapter 04, §5). The trick gets them registered and documented without being in the explicit list.
- `sdwan_network_hierarchy_node` **does** skip `resource.go`, so it must be in the explicit list. Its data source is still generated.
- When you add a hand-written resource **without** a YAML definition, add `New<Name>Resource,` to the bottom list **in `gen/templates/provider.go`**, then regenerate. Editing `internal/provider/provider.go` directly is pointless; the next `make gen` overwrites it.

Data sources follow the same pattern (`no_data_source`, `skip_templates: ["data_source.go"]`).

### 2.6 `New`

```go
func New(version string) func() provider.Provider {
	return func() provider.Provider {
		return &SdwanProvider{version: version}
	}
}
```

The framework calls the returned factory whenever it needs a fresh provider instance (once per process in normal use; per test step in acceptance tests).

---

## 3. A resource's `Configure`

```go
// generated (profile parcel)
func (r *SystemBannerProfileParcelResource) Configure(_ context.Context, req resource.ConfigureRequest, _ *resource.ConfigureResponse) {
	if req.ProviderData == nil {
		return
	}
	r.client = req.ProviderData.(*SdwanProviderData).Client
	r.updateMutex = req.ProviderData.(*SdwanProviderData).UpdateMutex
}
```

- `req.ProviderData == nil` happens during validation RPCs, before the provider is configured. **Always** guard it, or `terraform validate` crashes with a nil-pointer panic.
- Hand-written resources pick whatever else they need, e.g. `r.taskTimeout = req.ProviderData.(*SdwanProviderData).TaskTimeout`.

---

## 4. The `go-sdwan` client (`github.com/netascode/go-sdwan v0.2.0`)

A small, generic REST client written by the same team (the "netascode" family, also used by the Catalyst Center/ACI/ISE providers). You will call only a handful of its methods.

### 4.1 API surface you use

```go
func NewClient(url string, insecure bool, mods ...func(*Client)) (Client, error)
func WithLogin(usr, pwd string) func(*Client)
func WithToken(apiToken string) func(*Client)
func MaxRetries(x int) func(*Client)
func RequestTimeout(x time.Duration) func(*Client)

func (c *Client) Authenticate() error            // login (+ fetch XSRF token) or validate token; also fills ManagerVersion
func (c *Client) Get(path string, mods ...func(*Req)) (Res, error)
func (c *Client) Post(path, data string, mods ...func(*Req)) (Res, error)
func (c *Client) Put(path, data string, mods ...func(*Req)) (Res, error)
func (c *Client) Delete(path string, mods ...func(*Req)) (Res, error)
func (c *Client) DeleteBody(path, data string, mods ...func(*Req)) (Res, error)

type Res = gjson.Result
// Client.ManagerVersion string — e.g. "20.15.1", read from /dataservice/client/about
```

### 4.2 Behaviour that matters for provider authors

- **Paths are relative to `/dataservice`.** `client.Get("/v1/tags")` calls `https://<manager>/dataservice/v1/tags`. Every `rest_endpoint:` in YAML is written the same way.
- **Bodies are strings.** That is why models build JSON with `sjson` into a `string`.
- **Responses are `gjson.Result`** even on error. Generated code relies on that to inspect `res.Get("error.message")` *after* an error, e.g. `"Invalid feature Id"` → treat as deleted.
- **Retries:** connection errors, `408`, and `5xx` are retried with exponential backoff up to `MaxRetries` (provider `retries`, default 3). `429` honours `Retry-After` (default 15 s).
- **Any other non-2xx** returns `fmt.Errorf("HTTP Request failed: StatusCode %v", code)` immediately.
- **A 2xx body containing `error.code`** is also turned into an error (`"JSON error: ..."`). The Manager sometimes reports failures that way.
- **Auth:** `X-XSRF-TOKEN` header on every request; `Authorization: Bearer <token>` for API-token auth; session cookie handling and re-login on expiry are inside the client.
- **Logging:** request method + URL, plus request and response payloads, via `slog.Debug`. Payload logging is on by default; pass the request modifier `sdwan.NoLogPayload` (e.g. `client.Post(path, body, sdwan.NoLogPayload)`) for calls whose bodies carry secrets you do not want in `TF_LOG` output.

### 4.3 `ManagerVersion` and version-dependent payloads

`Authenticate()` populates `client.ManagerVersion` (via `GET /client/about`). Generated code turns it into a comparable version when a definition contains version-gated attributes:

```go
ver := version.Must(version.NewVersion(r.client.ManagerVersion))
body := plan.toBody(ctx, ver)
```

and `toBody` contains checks like `ver.GreaterThanOrEqual(version.Must(version.NewVersion("20.18.1")))`. Chapter 10 covers this in depth.

---

## 5. The shared `UpdateMutex`

One `*sync.Mutex` is shared by every resource in a Terraform run. Terraform applies resources in parallel (default `-parallelism=10`), but some Manager APIs do not tolerate concurrent writes (template edits, policy locks). Generated code wraps the risky calls:

```go
// feature templates and generic Update
r.updateMutex.Lock()
res, err := r.client.Put("/template/feature/"+url.QueryEscape(plan.Id.ValueString()), body)
r.updateMutex.Unlock()
```

Generic definitions can additionally opt into serialising creates and deletes with `create_mutex: true` / `delete_mutex: true` (chapter 05). If you write a hand-written resource that edits shared Manager objects, use the same mutex rather than inventing your own; otherwise two resources can still race.

---

## 6. Checklist: adding a provider-level option

If you ever need a new provider attribute (say `request_timeout`):

1. Edit `gen/templates/provider.go`:
   - add the field to `SdwanProviderModel`;
   - add the schema attribute with a `MarkdownDescription` mentioning the env var and default;
   - resolve it in `Configure` with the unknown/null/env/default pattern;
   - pass it to `sdwan.NewClient(..., sdwan.RequestTimeout(...))` or store it in `SdwanProviderData`.
2. If resources need it, add it to `SdwanProviderData` and read it in the relevant resource `Configure`s (templates for generated ones).
3. Update `examples/provider/provider.tf` if it should be shown, and `templates/index.md.tmpl` if it needs prose.
4. `go generate` (full regeneration — this touches `provider.go` and possibly every resource), review the diff, update `CHANGELOG.md`.
