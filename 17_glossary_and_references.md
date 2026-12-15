# 17 — Glossary and references

## Glossary

### SD-WAN domain

| Term | Meaning |
|---|---|
| **SD-WAN Manager** (vManage) | Cisco's management controller. Exposes the REST API under `https://<host>/dataservice`. |
| **UX 1.0 / Classic** | Configuration via **feature templates** grouped into **device templates**, attached to devices with variables. Classic policies: policy objects (lists) → policy definitions → centralized/localized/security policies → activation. |
| **UX 2.0** | Configuration via **feature profiles** containing **parcels** ("features"), grouped in **configuration groups** (and **policy groups**, **topology groups**) and deployed to associated devices. |
| **Feature template** | A UX 1.0 JSON document describing one function (banner, NTP, VPN interface). Resource suffix `_feature_template`. |
| **Device template** | A UX 1.0 bundle of feature templates for a device model (`sdwan_feature_device_template`, `sdwan_cli_device_template`). |
| **Feature profile** | A UX 2.0 container of parcels of one kind: system, transport, service, cli, other, policy-object, application-priority, dns-security, embedded-security, sig-security, topology, sse. |
| **Parcel** / **Feature** | A UX 2.0 object inside a feature profile (banner, OSPF, LAN VPN…). Resource suffix `_feature` (or `_policy`, or none for policy objects). |
| **Configuration group** | UX 2.0 group of feature profiles applied to devices. Device association/variables/deploy in `sdwan_configuration_group_devices`. |
| **Policy group** | UX 2.0 group of policy profiles. `sdwan_policy_group` + `sdwan_policy_group_devices`. |
| **Device variable** | Per-device value referenced from templates/parcels (`{{hostname}}` in UX 2.0, `vipVariableName` in UX 1.0). Terraform side: `<attr>_variable` attributes + `variables` in device resources. |
| **Associate resource** | Generic resource that links one parcel under another (e.g. OSPF under LAN VPN). |
| **Deploy** | Pushing a group's configuration to devices (async task). |
| **Network hierarchy** | Global → groups → regions → sites tree in UX 2.0 (`sdwan_network_hierarchy_node`). |

### Payload formats

| Term | Meaning |
|---|---|
| **vipType** | UX 1.0 value kind: `constant`, `variableName`, `ignore`. |
| **vipObjectType** | UX 1.0 node kind: `object`, `list`, `tree`, `node-only`. |
| **vipValue / vipVariableName / vipPrimaryKey / priority-order** | UX 1.0 value, variable name, list item keys, item field order. |
| **optionType** | UX 2.0 value kind: `global`, `variable`, `default` (plus rare ones like `network-settings`). |
| **refId** | UX 2.0 reference to another object: `{"refId": {"optionType": "global", "value": "<uuid>"}}`. |
| **payload** | Wrapper of the parcel in UX 2.0 GET responses (`payload.data...`). |
| **parcelId** | ID returned by UX 2.0 parcel POST. |
| **`$CRYPT_CLUSTER$…` / `$CRYPT$…`** | Masked secret values returned by the Manager. |

### Terraform / framework

| Term | Meaning |
|---|---|
| **Plugin Framework** | `terraform-plugin-framework`, the modern library used here (vs SDKv2). |
| **Protocol 6** | Terraform plugin gRPC protocol version spoken by this provider. |
| **Config / Plan / State** | What the user wrote / what Terraform proposes / what's persisted (chapter 01 §4). |
| **Null / Unknown / Known** | The three value states (chapter 01 §5). |
| **Computed** | Attribute set by the provider. |
| **Plan modifier** | Adjusts the plan for one attribute (`UseStateForUnknown`, `RequiresReplace`). |
| **Validator** | Checks a configured value (`stringvalidator.OneOf`, …). |
| **Diagnostics** | Errors/warnings returned to Terraform. |
| **Private state** | Provider-only bytes stored with state (import flag). |
| **Sensitive** | Redacted from output, still in state. |
| **Write-only** | Never stored in plan/state; requires Terraform ≥ 1.11. |
| **State upgrader** | Migrates state from an older schema version. |
| **dev_overrides** | CLI config to use a locally built provider. |
| **TF_ACC** | Env var enabling acceptance tests. |
| **TF_REATTACH_PROVIDERS** | Env var to attach Terraform to a provider running under a debugger. |

### This repository

| Term | Meaning |
|---|---|
| **Definition** | YAML file under `gen/definitions/<flavour>/`. |
| **Model (JSON)** | Vendor schema under `gen/models/<flavour>/` used for augmentation. |
| **Model (Go)** | `model_sdwan_<x>.go`: Terraform struct + `toBody`/`fromBody`/… |
| **Augmentation** | The generator enriching YAML from the JSON model (types, validators, defaults, variables). |
| **Section** | Code between `//template:begin <name>` and `//template:end <name>`, owned by the generator. |
| **Hybrid** | Generated file with some sections taken over by hand. |
| **Flavour** | feature_templates / profile_parcels / generic. |
| **Test tag** | Env var like `SDWAN_2018` gating a test or attribute. |
| **`_variable` twin** | Generated `<attr>_variable` attribute for device variables. |
| **`_wo` / `_wo_version`** | Generated write-only twin and its rotation trigger. |
| **`fullRead`** | `fromBody` mode used on import (no prior state tricks). |
| **Version tracker** | tf-only `Version`/`Versions` attributes that make downstream resources update. |

---

## Repository files worth bookmarking

| File | Why |
|---|---|
| `gen/generator.go` | Everything about generation |
| `gen/schema/schema.yaml` | Authoritative list and meaning of YAML keys |
| `gen/templates/profile_parcels/model.go`, `resource.go` | Most-used templates |
| `internal/provider/provider.go` (via `gen/templates/provider.go`) | Provider config & registration |
| `internal/provider/helpers/*.go` | Shared building blocks |
| `internal/provider/resource_sdwan_send_wan_edge_list_to_controllers.go` | Smallest complete hand-written resource (ModifyPlan) |
| `internal/provider/resource_sdwan_attach_feature_device_template.go` | UpgradeState + async attach |
| `internal/provider/resource_sdwan_configuration_group_devices.go` | Most sophisticated hand-written resource |
| `internal/provider/resource_sdwan_tag.go` | Hybrid example |
| `internal/provider/write_only_test.go` | Offline tests pattern |
| `GNUmakefile`, `main.go` (`//go:generate`), `.github/workflows/*.yml` | Pipelines |
| `CHANGELOG.md` | Conventions and history of every feature |

---

## External references

Terraform plugin development:
- Plugin Framework documentation — https://developer.hashicorp.com/terraform/plugin/framework
- Framework tutorial (HashiCups) — https://developer.hashicorp.com/terraform/tutorials/providers-plugin-framework
- Write-only arguments — https://developer.hashicorp.com/terraform/plugin/framework/resources/write-only-arguments
- Plan modification — https://developer.hashicorp.com/terraform/plugin/framework/resources/plan-modification
- State upgrade — https://developer.hashicorp.com/terraform/plugin/framework/resources/state-upgrade
- Acceptance testing — https://developer.hashicorp.com/terraform/plugin/testing
- Debugging providers — https://developer.hashicorp.com/terraform/plugin/debugging
- Framework validators — https://github.com/hashicorp/terraform-plugin-framework-validators
- terraform-plugin-docs — https://github.com/hashicorp/terraform-plugin-docs
- Publishing providers — https://developer.hashicorp.com/terraform/registry/providers/publishing
- Provider design principles — https://developer.hashicorp.com/terraform/plugin/best-practices/hashicorp-provider-design-principles

Libraries used:
- gjson — https://github.com/tidwall/gjson
- sjson — https://github.com/tidwall/sjson
- go-sdwan — https://github.com/netascode/go-sdwan
- hashicorp/go-version — https://github.com/hashicorp/go-version
- yamale — https://github.com/23andMe/Yamale
- GoReleaser — https://goreleaser.com

This provider:
- Repository — https://github.com/CiscoDevNet/terraform-provider-sdwan
- Registry docs — https://registry.terraform.io/providers/CiscoDevNet/sdwan/latest/docs
- Configuration groups guide — https://registry.terraform.io/providers/CiscoDevNet/sdwan/latest/docs/guides/configuration_groups
- Changelog — https://registry.terraform.io/providers/CiscoDevNet/sdwan/latest/docs/guides/changelog

Sibling providers maintained by the same team that follow the same definitions → generator → templates → `internal/provider` architecture (useful for comparison): Catalyst Center (`CiscoDevNet/terraform-provider-catalystcenter`), ISE (`CiscoDevNet/terraform-provider-ise`), IOS-XE (`CiscoDevNet/terraform-provider-iosxe`), NX-OS (`CiscoDevNet/terraform-provider-nxos`). Once you know this repo, you can navigate those quickly.
