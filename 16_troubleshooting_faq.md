# 16 — Troubleshooting and FAQ

Organised by **where** the problem shows up.

---

## A. Generator (`make gen` / `go run gen/generator.go`)

**`panic: Could not find element in schema: <model_name>`**
- The attribute isn't where the generator looks in the JSON model.
- Check spelling/case of `model_name` (API names are camelCase: `routerId`, not `router_id`).
- Check `data_path` (each segment is a JSON property name, not a Terraform name).
- Check whether the model's `data` has a root `oneOf` (the generator uses `oneOf[0]`, see tutorial 1) → use `no_augment_config: true` with explicit `type`/`description`.
- The panic happens even when you pass a **different** `NAME`, because all definitions are augmented on every run: the message names the culprit.
- Find the real path: `jq 'paths(objects and has("<model_name>")) | map(tostring) | join(".")' gen/models/profile_parcels/<m>.json`.

**`panic: write_only_tf is only supported on String attributes` / `requires sensitive` / `not permitted under a Set` / `marked id: true but is a secret`**
- Generate-time guards of `rewriteWriteOnlyTF` (chapter 10 §1). Fix the YAML as the message says.

**`Error executing template: template: resource.go:123:45: ... can't evaluate field X in type main.YamlConfigAttribute`**
- A template refers to a field that doesn't exist on the struct. Add the field to the Go struct (and `schema.yaml`). The reported line is one less than the file line (first line stripped).

**`Error reading model '<path>.json'`**
- `model:` (or default `snakeCase(name)`) doesn't match a file in `gen/models/<flavour>/`.

**`WARNING: Non-unique key without data_path: ...`**
- Informational, from feature template models. Ignore unless it's your attribute; then add `data_path`.

**My hand-edit disappeared after `make gen`.**
- It was inside a `//template:begin X`/`//template:end X` section. Move it outside, or remove that section's markers (chapter 09 §2).

**My change to a template doesn't show up in one resource.**
- That resource's file lacks that section (markers removed earlier, or it's hand-written). Sections absent from the existing file are never added (chapter 04 §5.1).

**`make gen NAME="..."` did nothing.**
- `NAME` must equal the YAML `name:` exactly (case, spaces). `grep -rn '^name: ' gen/definitions | grep -i banner`.

**Docs step fails with `plainmarkdown: invalid value; expected string` and docs/ is wiped.**
- The clone directory isn't named `terraform-provider-sdwan`. See chapter 15 §0. Restore with `git checkout -- docs && git clean -fd docs templates`.

---

## B. Build (`go build`)

**`undefined: helpers.X` / missing imports**
- Run `go run golang.org/x/tools/cmd/goimports -w internal/provider/` (part of `make gen`).

**`declared and not used: item`**
- A nested list whose attributes are all fixed `value`s. The templates guard this with `hasConfigurableAttribute`; if you hit it, a new template branch probably forgot that guard.

**Duplicate type / function names**
- Two definitions with the same `name`, or a hand-written file declaring a name the generator also emits. All files share package `provider`.

---

## C. CI

**`git diff --exit-code` fails**
- You didn't commit regenerated files, or your local toolchain differs. Run the exact CI sequence (chapter 14 §1) locally with Go from `go.mod` and Terraform ≥ 1.11.
- Docs differ only in write-only attributes → your Terraform is older than 1.11.
- Examples differ in whitespace → you skipped `terraform fmt -recursive ./examples/`.

**`yamale` fails**
- Unknown key / wrong type in a YAML definition, or a new generator key missing from `gen/schema/schema.yaml`.

---

## D. Terraform plan/apply

**"Provider produced inconsistent result after apply"**
- `Create`/`Update` stored a value different from the plan for a known attribute. Generated code stores the plan; in hand-written code don't overwrite planned values with API values. Only set computed/unknown attributes.

**"Provider produced inconsistent final plan"**
- Plan-time logic (e.g. `ModifyPlan`) depends on live state that changed between plan and apply. Make it deterministic (chapter 10 §7).

**Perpetual diff after apply (second plan not empty)**
- Compare the payload you sent with the GET response (`TF_LOG=DEBUG`). Common fixes: `id: true` on list keys; null mapping for `""`; `encrypted: true` for masked secrets; `optional_null_empty`; `dynamic_default`; `positional_fallback`; Set instead of List. See chapter 10 §11.

**`HTTP Request failed: StatusCode 400` with `SCHVALID0001`**
- The body violates the Manager's schema. Typical: an attribute added in a later release sent to an older Manager → gate with `MinVersion`; a default the new release rejects → `version_defaults`; a field from the wrong `oneOf` alternative → `conditional_attribute`/`exclude_null`.

**`JSON error: {...}` even though HTTP 200**
- The Manager reported `error.code` in a 2xx body; the client turns it into an error. Read `error.message`/`error.details`.

**"Template locked in edit mode" / "Failed to acquire lock" warnings**
- Another change was in progress on the Manager. Changes were **not** applied; run `terraform apply` again. Reduce with `-parallelism=1` for large template changes.

**"A deployment for this Group is in-progress" (`CFGRP0017`/`PLGRP0017`)**
- Group devices resources already retry up to `task_timeout`. Increase `task_timeout` (provider) if deployments are slow.

**Resource deleted in the GUI → apply errors instead of re-creating**
- The endpoint's "not found" message isn't recognised by `Read` (chapter 10 §10, tutorial 6).

**`Unable to create client: URL ... cannot end with a trailing slash`**
- Remove the trailing `/` from `url`/`SDWAN_URL`.

**Provider block uses values from another resource; first plan shows warnings "Cannot use unknown value as url"**
- Expected: the provider can't be configured with unknown values during that plan. Apply the dependency first (`-target`) or use static values.

---

## E. Import

**Import succeeds but the next plan shows many changes**
- `Read` can't rebuild those attributes from the API (write-only/tf-only/masked values, or version trackers). For tf-only versions `processImport` sets 0; for secrets the first apply will re-send the cleartext — expected. Otherwise fix `fromBody`.

**"Unexpected Import Identifier ... Expected import identifier with the format: x_id,feature_profile_id"**
- Parcels and resources with `reference` attributes need `"<id>,<ref1>,<ref2>"` in the order the references appear in the YAML. Copy from the generated `examples/resources/<type>/import.sh`.

---

## F. Tests

**All acceptance tests are SKIPped**
- Set a tag env var (`SDWAN_2015=1` or `SDWAN_2018=1`) — `.env.sample` doesn't include one.

**`SDWAN_URL env variable must be set for acceptance tests`**
- `testAccPreCheck` runs for acceptance tests. Offline tests must omit `PreCheck`.

**Tests pass alone, fail together**
- Shared Manager state / name collisions (`TF_TEST`). Run with `TESTARGS="-parallel 1"`, clean leftovers in the Manager.

**My hand-written test file vanished**
- It was named like a generated test (`resource_sdwan_<x>_test.go`) for a generated `<x>`. Rename (chapter 02 §3).

---

## G. FAQ

**Should I add a new resource as generated or hand-written?**
Generated, unless the shape isn't "one REST object" (maps keyed by IDs, async actions, multi-call workflows, payload shape depending on a field). Even then, start with a YAML definition + `skip_templates`.

**Can I use Terraform framework `Default`s?**
The provider deliberately doesn't: null means "Manager default" (`optionType: default`), which keeps state minimal and survives default changes. Use YAML defaults/`version_defaults` instead.

**Why is `version` a computed attribute with no `UseStateForUnknown`?**
So that downstream resources see a change (unknown) whenever this object is updated, and re-deploy (chapter 10 §3).

**Why does a parcel PUT happen even if only `name` changed?**
Parcels have no `hasChanges` filter; any diff → PUT → version bump. Feature templates and generic resources use `hasChanges`.

**Where do I find which Manager versions a resource supports?**
`minimum_version` in YAML (rendered in docs), `test_tags`, and `MinVersion` conditions on attributes. The provider index page lists tested releases (20.12, 20.15, 20.18).

**How do I support OpenTofu?**
Nothing special: OpenTofu speaks the same protocol. Write-only arguments need OpenTofu ≥ 1.11 as well (as noted in the changelog).
