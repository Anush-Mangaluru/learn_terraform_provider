# Learning Terraform Provider Development with Go — using `terraform-provider-sdwan` as the textbook

This folder is a complete, step-by-step, deliberately verbose course on building and maintaining a Terraform provider in Go, using the real, production Cisco Catalyst SD-WAN provider as the worked example:

- Upstream repository: https://github.com/CiscoDevNet/terraform-provider-sdwan
- Studied revision: `main` at commit `cbb8c49` ("Bump service appqoe feature schema to 20.18.5 (#839)"), i.e. just after release `0.12.1`, with `0.12.2` unreleased.
- Go module: `github.com/CiscoDevNet/terraform-provider-sdwan`, Go `1.26`, `terraform-plugin-framework v1.19.0`, `terraform-plugin-testing v1.16.0`, `terraform-plugin-docs v0.25.0`, HTTP client `github.com/netascode/go-sdwan v0.2.0`.

Everything in these chapters was checked against the actual source code. Wherever a command is given, it was run against a fresh clone (`go build`, `go run gen/generator.go "System Banner"`, `terraform fmt`, `go test ./internal/provider/helpers/`, and an offline `TF_ACC=1 go test -run TestWriteOnlyRequiresVersion`) to confirm it works as described.

> **About your local checkout.** `aanush-dev-env/.OSPF_ROUTE_POLICY_VAR/terraform-provider-sdwan` is a fork (`Anush-Mangaluru/terraform-provider-sdwan`) with extra commits on top of upstream, e.g. "Use variable_min_version for route policy variable gating" and the 0.12.2 changelog entries for route-policy `_variable` attributes. Everything in this guide applies to it unchanged. Tutorial 7 in chapter 15 explains exactly the kind of change that fork makes (`variable_min_version`, `MinVersion` conditions, `_variable` twins).

---

## How this provider is built, in one paragraph

About 95 % of the ~1,390 Go files in `internal/provider/` are **generated**. You do not write a resource by hand. Instead you write a short **YAML definition** (`gen/definitions/<kind>/<name>.yaml`) that says "this API endpoint has these attributes". The **generator** (`gen/generator.go`) then reads the definition, **enriches it with the vendor's own JSON schema** (`gen/models/...json`) to work out types, validators, defaults, enums and descriptions, and finally renders **Go text templates** (`gen/templates/<kind>/*.go`) into: the Terraform model + JSON (de)serialiser, the resource, the data source, acceptance tests, HCL examples and import scripts. `tfplugindocs` turns the schema + examples into registry documentation. The remaining ~5 % are **hand-written** resources for workflows that do not fit a CRUD-over-REST mould (attaching templates to devices, deploying configuration groups, pushing certificates, network hierarchy, etc.), plus **hybrid** files where some generator-owned sections were deliberately taken over by hand.

There are three kinds ("flavours") of generated resources:

| Flavour | Folder | SD-WAN concept | Example resource | Count |
|---|---|---|---|---|
| Feature templates (UX 1.0, "Classic") | `gen/definitions/feature_templates/` | Device/feature templates using the `vipType`/`vipValue` payload format | `sdwan_cisco_banner_feature_template` | 42 |
| Profile parcels (UX 2.0) | `gen/definitions/profile_parcels/` | Features/policies inside feature profiles using the `optionType`/`value` payload format | `sdwan_system_banner_feature` | 120 |
| Generic | `gen/definitions/generic/` | Everything else: policy objects/definitions, feature profiles, configuration groups, "associate" resources, tags, scopes, devices… | `sdwan_tag`, `sdwan_system_feature_profile` | 113 |

---

## Chapters

Read them in order the first time. Later, use them as a reference.

| # | Chapter | What you will learn |
|---|---|---|
| 00 | [Prerequisites: Go and tooling](./00_prerequisites_go_and_tooling.md) | The exact Go features used by this repo, installing the toolchain, cloning and building |
| 01 | [Terraform Plugin Framework fundamentals](./01_terraform_plugin_framework_fundamentals.md) | How Terraform talks to a provider, the resource lifecycle, plan/state/config, null vs unknown, diagnostics, plan modifiers, validators, private state, write-only attributes |
| 02 | [Repository architecture tour](./02_repository_architecture.md) | Every folder and file type in the repo and who owns it (generator vs human) |
| 03 | [Provider bootstrap and the API client](./03_provider_bootstrap_and_client.md) | `main.go`, `provider.go`, provider configuration, env vars, the `go-sdwan` client, retries, `ManagerVersion`, shared provider data and mutexes |
| 04 | [The generator, line by line](./04_generator_deep_dive.md) | Load → augment from JSON schema → render templates → merge into existing files using `//template:begin/end` sections; template helper functions |
| 05 | [Definition YAML reference](./05_definition_yaml_reference.md) | Every resource-level and attribute-level YAML key, what it changes in the generated code, with examples |
| 06 | [Flavour 1: Feature templates (UX 1.0)](./06_feature_templates_ux1.md) | The `vipType` payload, the JSON model format, `toBody`/`fromBody`/`hasChanges`, CRUD against `/template/feature` |
| 07 | [Flavour 2: Profile parcels (UX 2.0)](./07_profile_parcels_ux2.md) | The `optionType` payload, JSON-schema models, `_variable` twins, defaults, nested lists and `id: true` matching, references, import format, data source by name |
| 08 | [Flavour 3: Generic resources](./08_generic_resources.md) | REST endpoints with `%v` placeholders, ID extraction strategies, versions, `hasChanges`, `processImport`, associate resources, feature profiles, `skip_templates`/`no_resource`/`no_data_source` |
| 09 | [Non-generator (hand-written) and hybrid resources](./09_hand_written_resources.md) | Building a resource from scratch, step by step, the way `sdwan_send_wan_edge_list_to_controllers` was built; taking over individual generated sections; registering hand-written resources |
| 10 | [Advanced patterns used in this provider](./10_advanced_patterns.md) | Secrets (`sensitive`/`encrypted`/`write_only`/`write_only_tf`), `ValidateConfig`, `ModifyPlan`, `UpgradeState`, version-gated attributes, version defaults, conditional attributes, mutexes, async tasks, the import flag |
| 11 | [Testing](./11_testing.md) | Acceptance tests, test tags, offline plan-only tests, pure unit tests, `make test`, debugging failing tests |
| 12 | [Documentation, examples and changelog](./12_docs_examples_changelog.md) | `tfplugindocs`, `templates/`, `examples/`, `doc_category`, changelog rendering into the registry guide |
| 13 | [Local development workflow and debugging](./13_dev_workflow_debugging.md) | `dev_overrides`, `TF_LOG`, reading HTTP traffic, Delve debugging, iterating fast |
| 14 | [CI, release and supply chain](./14_ci_release.md) | GitHub Actions (`yamale` schema validation, `go generate` + `git diff --exit-code`), GoReleaser, GPG signing, registry manifest, SBOMs |
| 15 | [Hands-on tutorials (cookbook)](./15_cookbook_tutorials.md) | Eight walk-throughs (two executed for real, including a genuine generator panic and its fix): add an attribute; add a parcel; add a generic resource; add a feature template; write a hand-written resource; customise a generated section; bump a resource to a new Manager release; add a new YAML switch to the generator |
| 16 | [Troubleshooting and FAQ](./16_troubleshooting_faq.md) | Generator panics, perpetual diffs, "inconsistent result after apply", import problems, CI diff failures, and more |
| 17 | [Glossary and references](./17_glossary_and_references.md) | Terms (parcel, feature profile, vipType, optionType…) and external links |

---

## Suggested learning path (2–4 weeks part-time)

1. **Days 1–3** — Chapter 00 and 01. Do HashiCorp's own "Implement a provider with the Terraform Plugin Framework" tutorial (the HashiCups provider) in parallel; it teaches the same framework without the generator, which makes chapter 09 trivial later.
2. **Days 4–5** — Chapters 02 and 03. Clone the repo, build it, point Terraform at your local binary (chapter 13), run `terraform plan` against a lab Manager.
3. **Days 6–9** — Chapters 04, 05, 07. Profile parcels are what you will touch most. Do tutorial 1 and 2 in chapter 15.
4. **Days 10–12** — Chapters 06 and 08. Do tutorials 3 and 4.
5. **Days 13–15** — Chapters 09 and 10. Do tutorials 5, 6 and 7.
6. **Ongoing** — Chapters 11, 12, 14, 16 as reference when you open your first PR.

---

## Conventions used in this guide

- Paths like `gen/generator.go` are relative to the root of the provider repository.
- "Manager" = Cisco Catalyst SD-WAN Manager (formerly vManage). All REST paths in the code are relative to `https://<manager>/dataservice` (the client prepends `/dataservice`).
- "UX 1.0" = classic feature/device templates. "UX 2.0" = configuration groups, feature profiles and parcels (Manager 20.12+, tested on 20.15 and 20.18).
- Code blocks marked "generated" are copied verbatim from the repository; blocks marked "sketch" are illustrative.
