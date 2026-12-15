# 10 — Advanced patterns used in this provider

This chapter collects the non-obvious techniques that make the provider correct in real deployments. Each section explains **the problem**, **the Terraform mechanism**, **how this repo implements it** (YAML switch + generated code or helper), and **when you should reach for it**.

---

## 1. Secrets: four orthogonal flags

`gen/schema/schema.yaml` stresses that these flags are **orthogonal**. Combine them deliberately.

| Flag | Concern | What changes |
|---|---|---|
| `sensitive: true` | **Display** | `Sensitive: true` on the schema → value shown as `(sensitive value)` in plan/apply; excluded from generated examples/tests. **Still stored in state.** |
| `write_only: true` | **Read** | The API never returns it → skipped in `fromBody` (state keeps what the user configured). |
| `encrypted: true` | **Refresh** | The API returns masked ciphertext (`$CRYPT_CLUSTER$…` / `$CRYPT$…`) → on normal refresh, the prior-state cleartext is kept; on import the ciphertext is stored. Detection: `helpers.IsEncryptedValue`. |
| `write_only_tf: true` | **Persistence** | Adds a Terraform **write-only** twin so the secret need not be in state at all. Requires `sensitive`. |

Typical real definition (`other_trustsec.yaml`):

```yaml
  - model_name: devicePassword
    sensitive: true
    write_only_tf: true
    encrypted: true
    example: Cisco123
```

### 1.1 What `write_only_tf` generates

`rewriteWriteOnlyTF` (generator) expands the attribute into three:

| Attribute | Kind | Stored in state? | Purpose |
|---|---|---|---|
| `device_password` | legacy twin, `Sensitive` | yes | Backwards compatibility; doc note recommends `_wo` |
| `device_password_wo` | `WriteOnly: true`, `Sensitive` | **never** | The secret, read from `req.Config` only |
| `device_password_wo_version` | Int64, `tf_only` | yes | Rotation trigger: bump it to resend the secret |

And it **panics at generate time** if:
- the attribute isn't a String;
- `sensitive` isn't set;
- it is anywhere under a `Set` (the framework forbids write-only under sets, and the positional config→plan copy only works for ordered lists);
- a secret is marked `id: true`.

### 1.2 The invariants baked into the generated code

1. **A null `_wo` twin must emit nothing.** Both twins write the same payload path; `toBody` runs the legacy twin first, the `_wo` twin second. If the `_wo` twin emitted a default when null, it would overwrite the legacy value for every user who hasn't opted in → the Manager rejects the payload. The generator therefore clears every "emit when null" flag on the `_wo` twin (`DefaultValuePresent`, `AlwaysInclude`, `ForceInclude`, …).
2. **Create/Update read `_wo` values from `req.Config`** (they're null in the plan), including inside nested lists (positional `plan[i] ↔ config[i]`, and two levels deep `plan[i].x[j] ↔ config[i].x[j]`).
3. **No-op detection on Update**: moving a secret from `x` to `x_wo` produces an identical body. Sending it anyway would bump the parcel version and redeploy every device of the configuration group. So:

```go
if helpers.JSONEqual(body, state.toBody(ctx)) {
	plan.Version = state.Version
	tflog.Debug(ctx, fmt.Sprintf("%s: Update is a no-op, skipping PUT to avoid a version bump", plan.Name.ValueString()))
	diags = resp.State.Set(ctx, &plan)
	resp.Diagnostics.Append(diags...)
	return
}
```

4. **`ValidateConfig`** enforces, per element and at every depth:
   - not both `x` and `x_wo` (error);
   - not both `x_variable` and `x_wo` (error — the variable would win and the secret would never be sent);
   - `x_wo` requires `x_wo_version` and vice versa (error);
   - both `x` and `x_variable` → **warning** (the literal is stored in state but never sent).
   - Unknown values are treated as "not decided" (never error on unknowns, e.g. `random_password.x.result`).
   - Diagnostics are **resource-scoped** (`AddError`/`AddWarning`, never `AddAttributeError`), because Terraform prints the offending config line next to attribute-scoped diagnostics, leaking the secret into logs.

User-facing usage:

```hcl
resource "sdwan_other_trustsec_feature" "x" {
  name                       = "TRUSTSEC"
  feature_profile_id         = sdwan_other_feature_profile.o.id
  device_password_wo         = var.trustsec_password   # never stored
  device_password_wo_version = 2                       # bump to rotate
}
```

Requires Terraform/OpenTofu ≥ 1.11 **only when `_wo` is used**; Terraform itself refuses write-only arguments on older versions.

### 1.3 Which flag should I use?

- Any credential → `sensitive: true` (always).
- API returns it masked → add `encrypted: true`.
- API never returns it → add `write_only: true` instead.
- You want users to be able to keep it out of state (profile parcels / generic String attributes, not under sets) → add `write_only_tf: true`.

---

## 2. Import vs refresh: the private "importing" flag and `fullRead`

**Problem.** `Read` normally has prior state and uses it to (a) keep list order stable, (b) restore encrypted values, (c) keep tf-only version trackers. After `terraform import` there is no prior state, so those tricks would produce empty or wrong values.

**Mechanism.** Private state (chapter 01 §10).

**Implementation.**

```go
// ImportState (parcels and generic)
helpers.SetFlagImporting(ctx, true, resp.Private, &resp.Diagnostics)

// Read
imp, diags := helpers.IsFlagImporting(ctx, req)
state.fromBody(ctx, res, imp)            // parcels: fullRead = imp
...
helpers.SetFlagImporting(ctx, false, resp.Private, &resp.Diagnostics)

// Create also resets it to false
```

In `fromBody(ctx, res, fullRead)` for parcels:
- `fullRead == true` → take the API's list order, store ciphertext as is.
- `fullRead == false` → re-order lists by `id` keys to match prior state, never overwrite cleartext with ciphertext.

Generic classic resources call `state.processImport(ctx)` when importing to initialise `version`, `type` and every `Version`/`Versions` tracker to 0.

Definitions with `full_update: true` always read with `fullRead = true` (for objects that are fully replaced on every update, e.g. policy objects).

---

## 3. Version propagation chains

**Problem.** Many SD-WAN objects only reach devices when a *parent* object is re-deployed. Terraform only updates a resource when its own config changes. How do you make "I changed a banner" re-deploy the devices?

**Mechanism.** Computed `version` attributes that change on every update + downstream resources referencing them in tf-only attributes. A changed (unknown) reference forces an update of the downstream resource in the same plan.

**Chains in this provider:**

```
UX 1.0:
  sdwan_cisco_*_feature_template.version  (bumps only when content changes: hasChanges)
     → sdwan_feature_device_template.general_templates[].version   (tf_only, type: Version)
        → sdwan_feature_device_template.version (has_version)
           → sdwan_attach_feature_device_template.version  → re-attach (async) to devices

  sdwan_*_policy_object.version → sdwan_*_policy_definition.<x>_version(s) → sdwan_centralized_policy... → sdwan_activate_centralized_policy

UX 2.0:
  sdwan_*_feature (parcel).version        (bumps on every PUT; skipped for write-only no-ops)
     → sdwan_configuration_group.feature_versions   (tf_only, type: Versions)
        → sdwan_configuration_group.version (computed; bumps when body or feature_versions change)
           → sdwan_configuration_group_devices.configuration_group_version → deploy
  (same for policy groups and topology groups)
```

User-side HCL:

```hcl
resource "sdwan_configuration_group" "cg" {
  name                = "CG1"
  description         = "My config group"
  solution            = "sdwan"
  feature_profile_ids = [sdwan_system_feature_profile.sys.id, sdwan_transport_feature_profile.tp.id]
  feature_versions = [
    sdwan_system_banner_feature.banner.version,
    sdwan_system_ntp_feature.ntp.version,
  ]
}

resource "sdwan_configuration_group_devices" "devs" {
  configuration_group_id      = sdwan_configuration_group.cg.id
  configuration_group_version = sdwan_configuration_group.cg.version
  solution                    = "sdwan"
  devices = {
    "C8K-40C0CCFD-9EA8-2B2E-E73B-32C5924EC79B" = {
      variables = {
        host_name = { value = "edge1" }
      }
    }
  }
}
```

**Version-aware deploy selection.** `helpers.GroupVersionForcesDeploy(managerVersion)`: from Manager 20.15 the Manager itself marks exactly the affected devices "out of date", so a version change only makes the `_devices` resource run and the Manager's flags pick which devices to deploy; below 20.15 every managed device is deployed. With provider `deploy_on_out_of_date = true` (default), `Read` also notices devices the Manager reports out of date and plans a re-deploy.

---

## 4. Version-gated payloads (supporting several Manager releases)

**Problem.** The same resource must work on 20.15 and 20.18, but 20.18 added fields that 20.15 rejects (schema validation `SCHVALID0001`), or changed defaults.

**Mechanism.** `client.ManagerVersion` + `hashicorp/go-version`.

**Three YAML tools:**

1. **`conditional_attribute` with `type: MinVersion`** — send the attribute only to new Managers:

```yaml
conditional_attribute:
  conditions:
    - type: MinVersion
      value: 20.18.1
```

→ `if ... && ver.GreaterThanOrEqual(version.Must(version.NewVersion("20.18.1"))) { ... }` and docs say "Attribute conditional on SD-WAN Manager version `20.18.1` or higher". Pair with `test_tags: [SDWAN_2018]` on the attribute so the 20.15 acceptance run doesn't set it.

2. **`variable_min_version`** — the value is fine everywhere but the `_variable` form only exists from a version:

```yaml
  - model_name: refId
    tf_name: route_policy_id
    data_path: [routePolicy]
    variable_min_version: 20.18.5
```

`VariableConditional(attr)` returns a single MinVersion condition used only for the `_variable` branch.

3. **`version_defaults`** — the default to send when null depends on the version:

```yaml
  - model_name: shutdown
    version_defaults:
      - min_version: 20.18.5
        value: false
```

→ `helpers.DefaultForVersion(ver, <base default>, helpers.VersionDefault{MinVersion: "20.18.5", Value: false})` and docs gain the bullet "Default value from SD-WAN Manager version `20.18.5`: `false`".

Any of these makes `hasMinVersionCondition` true, so `toBody` takes `ver *version.Version`, `Create`/`Update` compute `ver := version.Must(version.NewVersion(r.client.ManagerVersion))`, and the generated imports include `github.com/hashicorp/go-version`.

---

## 5. Conditional attributes (payload depends on other attributes)

**Problem.** In `oneOf`-style APIs, sending a field that belongs to a different alternative is rejected. E.g. LAN VPN static routes: `next_hops` only when `gateway == "nextHop"`.

**Implementation.** `conditional_attribute` with attribute conditions:

```yaml
conditional_attribute:
  operator: or
  conditions:
    - name: gateway
      value: nextHop
    - name: gateway
      value: nextHopWithTracker
```

Supports `type: Bool`, `type: StringContains`, `value: ""` (= null check), `negate`, nested `and`. If the referenced attribute has a `default_value` equal to the compared value, a null attribute also satisfies the condition (because null means "default" in the payload).

Related: `exclude_null` (don't emit inside `oneOf` alternatives when null — set automatically), `conditional_list_length` (emit only if a list is non-empty).

---

## 6. State upgrades (breaking schema changes without breaking users)

**Problem.** 0.12.0 changed `devices` in `sdwan_attach_feature_device_template` from a list (schema v0) to a set (v1) to a **map** keyed by device ID (v2). Existing state files would fail to decode.

**Mechanism.** `resource.ResourceWithUpgradeState` + `Schema.Version`.

**Implementation** (`resource_sdwan_attach_feature_device_template.go`):

```go
var _ resource.ResourceWithUpgradeState = &AttachFeatureDeviceTemplateResource{}

// in Schema:
resp.Schema = schema.Schema{
	Version: 2,
	...
}

func (r *AttachFeatureDeviceTemplateResource) UpgradeState(ctx context.Context) map[int64]resource.StateUpgrader {
	return map[int64]resource.StateUpgrader{
		0: {
			PriorSchema: attachFeatureDeviceTemplatePriorSchema(func(o schema.NestedAttributeObject) schema.Attribute {
				return schema.ListNestedAttribute{Required: true, NestedObject: o}
			}),
			StateUpgrader: upgradeAttachFeatureDeviceTemplateState,
		},
		1: {
			PriorSchema: attachFeatureDeviceTemplatePriorSchema(func(o schema.NestedAttributeObject) schema.Attribute {
				return schema.SetNestedAttribute{Required: true, NestedObject: o}
			}),
			StateUpgrader: upgradeAttachFeatureDeviceTemplateState,
		},
	}
}
```

Each upgrader receives the old state decoded with `PriorSchema` and must write state matching the **current** schema. Upgraders go **directly** from version N to the latest (the framework doesn't chain them). Note: the generator has no notion of schema versions — this is always hand-written.

Rules:
- Bump `Version` every time you change the *shape* (type) of an existing attribute.
- Keep every historical `PriorSchema` forever.
- Test with a state file produced by the old provider version (`attach_feature_device_template_map_test.go` is the in-repo example).
- Configurations still need to be migrated by users (HCL syntax changed); call it out as **BREAKING CHANGE** in `CHANGELOG.md`.

---

## 7. Plan-time logic: `ModifyPlan`

Use it when the plan must reflect live remote state that `Read` alone can't express as a diff (chapter 09 §5 shows the complete `sdwan_send_wan_edge_list_to_controllers` example). Rules learnt in this repo:

- Return early on create (`req.State.Raw.IsNull()`) and destroy (`req.Plan.Raw.IsNull()`).
- Return early if `r.client == nil` (provider not configured during this plan).
- Don't query live state when an update is already planned — the remote may change between plan and apply → "Provider produced inconsistent final plan".
- Never fail planning on transient API errors; log a warning.
- Mark a **computed** attribute unknown to force an update; never change a user-configured value.

---

## 8. Asynchronous operations and deploy collisions

| Helper | Use |
|---|---|
| `helpers.WaitForActionToComplete(ctx, client, id, taskTimeout)` | Poll `GET /device/action/status/<id>` every 5 s until `summary.status == "done"` or `task_timeout` elapses. Returns an error listing failed devices/validation, and warnings like "operation already in progress" (surface them with `AddWarning`). |
| `helpers.PostDeploy`, `helpers.RetryWhileDeployInProgress` | The Manager allows one deploy per group; on `CFGRP0017`/`PLGRP0017` ("deployment … in-progress") wait 10–15 s with jitter and retry, until `task_timeout`. Associate/disassociate calls are wrapped too. |
| `helpers.DeployAndWait`, `helpers.DeployCollision` | Deploy, wait, and detect failures caused only by a concurrent deploy (transaction conflicts, "already in progress") so the deploy can be resent. |

Always honour the provider's `task_timeout` (`SdwanProviderData.TaskTimeout`).

---

## 9. Concurrency: the shared `UpdateMutex`

Terraform runs up to 10 operations in parallel. Use `r.updateMutex` around writes that conflict on the Manager (template edits, policy locks, tag association). YAML switches for generic resources: `create_mutex`, `delete_mutex`. Feature-template and generic `Update` already lock it. Hand-written resources should reuse the same mutex rather than create their own.

If the Manager still reports a lock (`"Template locked in edit mode"`, `"Failed to acquire lock"`), generated code returns a **warning** and asks the user to re-apply rather than failing the whole run.

---

## 10. Handling "deleted outside Terraform"

Each flavour recognises specific Manager messages in `Read` and calls `resp.State.RemoveResource(ctx)`:

- Parcels: `"Invalid feature Id"`
- Feature templates: `"Invalid Template Id"`
- Generic: `"Failed to find specified resource"`, `"Invalid template type"`, `"Template definition not found"`, `"Invalid Profile Id"`, `"Invalid feature Id"`, `"Invalid config group passed"`

`Delete` likewise ignores "already gone" errors. When an endpoint uses another message, handle it (customise the `read`/`delete` section) or the user gets an error on refresh instead of a re-create.

---

## 11. Avoiding perpetual diffs — a checklist

| Symptom | Cause | Fix |
|---|---|---|
| `"" -> null` on every plan | API returns empty string for unset | `fromBody` maps empty → null (generated for descriptions); `optional_null_empty` for lists |
| List items shuffle | API re-orders | `id: true` on a unique item key; `positional_fallback` if keys missing |
| Secret shows change every plan | API returns masked value | `encrypted: true` (or `write_only`) |
| Value differs only in format (`10.0.0.1/24` vs normalized) | API normalises | Validate the canonical form in schema, or custom section/plan modifier |
| Default value appears after apply | API fills default, user left null | Generated: `default` optionType read back as null. If API returns `global` for defaults, use `dynamic_default` or custom `fromBody` |
| Version-tracker attributes flip | tf-only versions not preserved | Generic `updateVersions` (generated when `Version*` types exist) |
| Set vs List churn | Order irrelevant but modelled as List | Use `type: Set` (but not with `write_only_tf` children) |

---

## 12. `requires_replace` vs in-place update

Use `requires_replace: true` when the API cannot update the field (e.g. `name` of a tag, `configuration_group_id` of group devices). Be careful: replacing a parcel referenced by a configuration group means delete+create, which the Manager may refuse while it's referenced. Terraform's `create_before_destroy` lifecycle on the user side can help.

---

## 13. Extending generated behaviour without forking a whole resource

Prefer, in order:
1. A new **YAML switch** (generator + templates + `schema.yaml`) if the behaviour applies to many resources.
2. A **helper** in `internal/provider/helpers` called from templates.
3. Taking over **one section** in one resource (chapter 09 §2).
4. A fully hand-written resource.
