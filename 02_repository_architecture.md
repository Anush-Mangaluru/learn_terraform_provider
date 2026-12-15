# 02 — Repository architecture tour

This chapter walks through every folder in the repository, says what lives there, **who owns it** (you, the generator, `tfplugindocs`, or CI), and whether you should ever edit it by hand.

---

## 1. Top-level layout

```
terraform-provider-sdwan/
├── main.go                         # binary entry point (hand-written)
├── go.mod / go.sum                 # Go module + pinned dependencies
├── GNUmakefile                     # `make gen`, `make test`
├── tools/tools.go                  # pins tfplugindocs, goimports, yaml.v3 as Go tool deps
├── terraform-registry-manifest.json# tells the registry this provider speaks protocol 6.0
├── .goreleaser.yml                 # cross-compilation, zip, checksum, GPG signing
├── .github/workflows/test.yml      # CI: yamale, go generate, git diff --exit-code, go build
├── .github/workflows/release.yml   # tag v* → GoReleaser + SBOMs
├── .env.sample                     # template for acceptance test credentials
├── CHANGELOG.md                    # hand-written changelog (also rendered into docs)
├── CONTRIBUTING.md                 # official short contributor guide
│
├── gen/                            # ★ the code generator and its inputs
│   ├── generator.go                # the generator (≈2,250 lines, run with `go run`)
│   ├── doc_category.go             # post-processes docs to set the registry subcategory
│   ├── schema/schema.yaml          # yamale schema documenting & validating every YAML key
│   ├── definitions/
│   │   ├── feature_templates/*.yaml   # 42 UX 1.0 feature template definitions
│   │   ├── profile_parcels/*.yaml     # 120 UX 2.0 parcel definitions
│   │   └── generic/*.yaml             # 113 generic definitions
│   ├── models/
│   │   ├── feature_templates/*.json   # Manager's feature template field definitions
│   │   └── profile_parcels/*.json     # Manager's JSON Schemas for parcel POST requests
│   └── templates/
│       ├── provider.go                 # template for internal/provider/provider.go
│       ├── changelog.md.tmpl           # template that wraps CHANGELOG.md into a docs guide
│       ├── feature_templates/          # 8 templates (model, resource, data source, tests, examples, import)
│       ├── profile_parcels/            # 8 templates
│       └── generic/                    # 8 templates
│
├── internal/provider/              # ★ the provider code (package `provider`)
│   ├── provider.go                 # generated from gen/templates/provider.go
│   ├── provider_test.go            # hand-written test bootstrap
│   ├── model_sdwan_*.go            # generated (or hand-written) models + JSON (de)serialisers
│   ├── resource_sdwan_*.go         # generated (or hand-written) resources
│   ├── resource_sdwan_*_test.go    # generated (or hand-written) acceptance tests
│   ├── data_source_sdwan_*.go      # generated (or hand-written) data sources
│   ├── data_source_sdwan_*_test.go # generated data source tests
│   ├── *_test.go (other names)     # hand-written focused tests (write_only_test.go, group_devices_map_test.go, …)
│   └── helpers/                    # hand-written shared helpers (+ unit tests)
│
├── examples/                       # HCL examples consumed by tfplugindocs
│   ├── provider/*.tf               # hand-written provider examples
│   ├── resources/sdwan_<x>/resource.tf + import.sh   # mostly generated
│   └── data-sources/sdwan_<x>/data-source.tf         # mostly generated
│
├── templates/                      # tfplugindocs templates (hand-written)
│   ├── index.md.tmpl               # provider landing page
│   └── guides/*.md.tmpl            # guides; changelog.md.tmpl is generated from CHANGELOG.md
│
├── docs/                           # ★ OUTPUT of tfplugindocs — never edit by hand
│   ├── index.md
│   ├── resources/*.md
│   ├── data-sources/*.md
│   └── guides/*.md
│
├── sbom/                           # SBOMs committed by the release workflow
└── SBOM.md, SECURITY.md, LICENSE (MPL-2.0), CODE_OF_CONDUCT.md
```

---

## 2. Who owns what

| Path | Owner | Edit by hand? |
|---|---|---|
| `gen/definitions/**/*.yaml` | **You** | **Yes — this is where 90 % of your changes go** |
| `gen/models/**/*.json` | Copied from the Manager | Replace when bumping to a new Manager release; never "hand-tune" |
| `gen/templates/**` | You (rarely) | Yes, but every change affects hundreds of resources — regenerate everything and review the diff |
| `gen/generator.go` | You (rarely) | Yes, same caveat |
| `internal/provider/provider.go` | Generator | Only via `gen/templates/provider.go` (it is one big `//template:begin provider` section) |
| `internal/provider/{model,resource,data_source}_sdwan_*.go` | Generator, *section by section* | Only **outside** of `//template:begin … //template:end` markers, or after removing the markers for a section (chapter 09) |
| `internal/provider/*_test.go` matching the generated name pattern | Generator | Same rule |
| `internal/provider/helpers/**` | You | Yes |
| Hand-written resource files (no markers) | You | Yes |
| `examples/resources/**`, `examples/data-sources/**` | Generator (for generated resources), you (for hand-written ones or when the template is skipped) | Generated example files are **overwritten entirely** (non-`.go` files have no section merging) |
| `examples/provider/*.tf` | You | Yes |
| `templates/index.md.tmpl`, `templates/guides/*.tmpl` (except changelog) | You | Yes |
| `templates/guides/changelog.md.tmpl` | Generator (from `CHANGELOG.md`) | No — edit `CHANGELOG.md` |
| `docs/**` | `tfplugindocs` + `gen/doc_category.go` | **Never** — CI regenerates and fails on diff |
| `CHANGELOG.md` | You | Yes, add an entry for every user-visible change |

---

## 3. File naming conventions (and why they matter)

The generator derives every output file name from the definition's `name:` field. For `name: System Banner` with `parcel_type: feature`:

| Template | Output |
|---|---|
| `gen/templates/profile_parcels/model.go` | `internal/provider/model_sdwan_system_banner_feature.go` |
| `gen/templates/profile_parcels/resource.go` | `internal/provider/resource_sdwan_system_banner_feature.go` |
| `gen/templates/profile_parcels/resource_test.go` | `internal/provider/resource_sdwan_system_banner_feature_test.go` |
| `gen/templates/profile_parcels/data_source.go` | `internal/provider/data_source_sdwan_system_banner_feature.go` |
| `gen/templates/profile_parcels/data_source_test.go` | `internal/provider/data_source_sdwan_system_banner_feature_test.go` |
| `gen/templates/profile_parcels/resource.tf` | `examples/resources/sdwan_system_banner_feature/resource.tf` |
| `gen/templates/profile_parcels/data-source.tf` | `examples/data-sources/sdwan_system_banner_feature/data-source.tf` |
| `gen/templates/profile_parcels/import.sh` | `examples/resources/sdwan_system_banner_feature/import.sh` |

Suffix rules per flavour:

| Flavour | Suffix | Example `name` → Terraform type |
|---|---|---|
| Feature template | always `_feature_template` | `Cisco Banner` → `sdwan_cisco_banner_feature_template` |
| Profile parcel, `parcel_type: feature` | `_feature` | `System Banner` → `sdwan_system_banner_feature` |
| Profile parcel, `parcel_type: policy` | `_policy` | `Application Priority QoS` → `sdwan_application_priority_qos_policy` |
| Profile parcel, `parcel_type: policy_object` | none | `Policy Object Security FQDN List` → `sdwan_policy_object_security_fqdn_list` |
| Generic | none | `Tag` → `sdwan_tag` |

Go type names are `CamelCase(name)`:
- Model struct: `SystemBanner`
- Resource struct: `SystemBannerProfileParcelResource` (`…FeatureTemplateResource` / `…Resource` for the other flavours)
- Constructor registered in `provider.go`: `NewSystemBannerProfileParcelResource`

> Gotcha: because hand-written test files share the `internal/provider` directory, **do not name a hand-written file like a generated one** (e.g. `resource_sdwan_foo_test.go` for a generated `foo`) or the generator will overwrite it. `write_only_test.go` carries a comment warning about exactly this.

---

## 4. The two kinds of Go files in `internal/provider/`

### 4.1 Generated files with sections

Every generated `.go` file is a sequence of **sections**:

```go
// Section below is generated&owned by "gen/generator.go". //template:begin imports
import ( ... )
// End of section. //template:end imports

// Section below is generated&owned by "gen/generator.go". //template:begin types
type SystemBanner struct { ... }
// End of section. //template:end types
```

On regeneration, the generator replaces the content **between** markers with the freshly rendered section of the same name, and keeps everything **outside** markers untouched. Remove a section's markers and that section becomes yours forever. Chapter 04 shows the merge algorithm; chapter 09 shows how to use it.

Section names per template (verified from the templates):

| Template | Sections |
|---|---|
| `feature_templates/model.go` | `imports types getModel toBody fromBody hasChanges` |
| `feature_templates/resource.go` | `imports model create read update delete import` |
| `profile_parcels/model.go` | `imports types getModel getPath toBody fromBody` |
| `profile_parcels/resource.go` | `imports model create read update delete import` |
| `generic/model.go` | `imports types getPath toBody fromBody hasChanges updateVersions processImport applyFilters` |
| `generic/resource.go` | `imports model create read update delete import` |
| `*/data_source.go` | `imports model read` |
| `*/resource_test.go` | `imports testAcc testPrerequisites testAccConfigMinimum testAccConfigAll` (generic has no minimum) |
| `provider.go` | `provider` |

Note that the `model` section in `resource.go` contains the struct, constructor, `Metadata`, `Schema`, `Configure` **and** (when needed) `ValidateConfig`.

### 4.2 Hand-written files

Files with no markers at all. Verified list on `main` (resources/models/data sources):

```
resource_sdwan_activate_centralized_policy.go        model_sdwan_activate_centralized_policy.go
resource_sdwan_activate_topology_group.go            model_sdwan_activate_topology_group.go
resource_sdwan_attach_feature_device_template.go     model_sdwan_attach_feature_device_template.go
resource_sdwan_configuration_group_devices.go        model_sdwan_configuration_group_devices.go
resource_sdwan_policy_group_devices.go               model_sdwan_policy_group_devices.go
resource_sdwan_network_hierarchy_node.go             model_sdwan_network_hierarchy_node.go
resource_sdwan_network_hierarchy_cflowd.go           model_sdwan_network_hierarchy_cflowd.go
resource_sdwan_network_hierarchy_security_logging.go model_sdwan_network_hierarchy_security_logging.go
resource_sdwan_send_wan_edge_list_to_controllers.go  model_sdwan_wan_edge_certificate_push.go
resource_sdwan_wan_edge_certificate_validate.go      model_sdwan_wan_edge_certificate.go
data_source_sdwan_network_hierarchy_{node,nodes,cflowd,security_logging}.go
```

Plus hand-written tests: `provider_test.go`, `write_only_test.go`, `group_devices_map_test.go`, `group_version_changes_test.go`, `attach_feature_device_template_map_test.go`, `policy_group_devices_adopt_test.go`, `policy_group_devices_encrypted_test.go`, `model_sdwan_policy_object_feature_profile_parcels_filters_test.go`, …

### 4.3 Hybrid files

Generated files where some sections lost their markers and were rewritten by hand. You can spot them by counting sections. Examples on `main`:

| File | Generated sections left | What was customised |
|---|---|---|
| `resource_sdwan_tag.go` | 3 (`imports`, `model`, `import`) | `Create`/`Read`/`Update`/`Delete` hand-written to handle device-tag association with overlap detection |
| `model_sdwan_tag.go` | `imports types getPath hasChanges updateVersions` | `toBody`, `fromBody` and extra helpers hand-written |
| `resource_sdwan_configuration_group.go`, `resource_sdwan_policy_group.go`, `resource_sdwan_topology_group.go` | 3 | Group version tracking and delete safety |
| `resource_sdwan_cisco_system_feature_template.go`, `resource_sdwan_*_vpn_interface_ethernet_feature.go`, `resource_sdwan_policy_object_feature_profile.go` | 5 | One CRUD method customised |

Command to list them yourself:

```bash
cd internal/provider
for f in resource_sdwan_*.go; do [[ $f == *_test.go ]] && continue; echo "$(grep -c 'template:begin' $f) $f"; done | sort -n | head -30
```

---

## 5. `internal/provider/helpers/`

Hand-written, unit-tested, shared code. Function inventory (from `grep '^func'`):

| File | Key functions | Used by |
|---|---|---|
| `utils.go` | `Contains`, `GetStringList/Set`, `GetInt64List/Set` (gjson → framework collections), `WaitForActionToComplete` (polls `/device/action/status/<id>`), `GetControllersOutOfSyncCount`, `IsEncryptedValue` (detects `$CRYPT_CLUSTER$…`), `JSONEqual`, `Must[T]` | everywhere |
| `description_builder.go` | `NewAttributeDescription(s).AddMinimumVersionDescription(v).AddStringEnumDescription(...).AddIntegerRangeDescription(...).AddDefaultValueDescription(...).AddNote(...).String` | every generated `Schema` |
| `flag.go` | `IsFlagImporting`, `SetFlagImporting` (private-state import flag) | parcel & generic `Create/Read/ImportState` |
| `version_default.go` | `DefaultForVersion(ver, base, VersionDefault{MinVersion, Value}...)` | `version_defaults` YAML key |
| `deploy_retry.go` | `DeployAndWait`, `PostDeploy`, `RetryWhileDeployInProgress`, `DeployCollision` | configuration/policy group device deployment |
| `sync_status.go` | `IsOutOfSync`, `NeedsRedeploy` | `deploy_on_out_of_date` |
| `group_version.go` | `GroupVersionForcesDeploy(managerVersion)` | group devices resources |
| `association.go` | `AssociatedIds`, `StillAssociated`, `EnsureAssociated` | group devices resources |
| `retain.go` | `RetainedIds`, `ExceptRetained`, `ValidateRetainDevices`, `OnlyAttributeChanged` | `retain_devices` attribute |
| `import_encrypted.go` | `EncryptedVariables`, `AdoptedEncryptedWarning`, `Get/SetImportEncrypted` | encrypted device variables on import |

Rule of thumb: if generated code from more than one template needs it, or a hand-written resource needs it and it can be unit-tested in isolation, it goes into `helpers`.

---

## 6. The data flow of one `terraform apply`, end to end

Using `sdwan_system_banner_feature` as an example:

```
HCL config
  │
  ▼ (Terraform core → gRPC → framework)
SystemBannerProfileParcelResource.Create(ctx, req, resp)         resource_sdwan_system_banner_feature.go
  │  req.Plan.Get(ctx, &plan)              → fills SystemBanner struct (model_…go types section)
  │  body := plan.toBody(ctx)              → sjson builds {"name":..,"description":..,"data":{"login":{"optionType":"global","value":..}}}
  │  res, err := r.client.Post(plan.getPath(), body)
  │       getPath() = fmt.Sprintf("/v1/feature-profile/sdwan/system/%v/banner", url.QueryEscape(FeatureProfileId))
  │       go-sdwan prepends /dataservice, adds X-XSRF-TOKEN, retries on 5xx/408/429
  │  plan.Id = res.Get("parcelId")         → ID from POST response
  │  plan.Version = 0
  │  resp.State.Set(ctx, &plan)
  ▼
terraform.tfstate

Later: terraform plan → Read()
  │  GET <getPath>/<id>
  │  state.fromBody(ctx, res, imp)         → gjson reads payload.data.login.optionType/value back into the struct
  │  resp.State.Set(ctx, &state)
  ▼
Terraform diffs refreshed state vs config
```

Keep this picture in mind; every chapter zooms into one of these boxes.
