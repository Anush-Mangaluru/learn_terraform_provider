# 11 — Testing

This provider has three layers of tests. Know which one you need before writing anything.

| Layer | Needs a Manager? | Needs `TF_ACC=1`? | Example files | Speed |
|---|---|---|---|---|
| **Pure Go unit tests** | No | No | `internal/provider/helpers/*_test.go`, `group_version_changes_test.go`, `model_sdwan_policy_object_feature_profile_parcels_filters_test.go` | ms |
| **Offline Terraform tests** (plan-only, validation) | No | Yes | `write_only_test.go`, parts of `group_devices_map_test.go` | seconds |
| **Acceptance tests** (real CRUD) | **Yes** | Yes (+ tag env var) | every generated `resource_sdwan_*_test.go`, `data_source_sdwan_*_test.go`, hand-written `*_group_devices_test.go` | minutes per resource |

---

## 1. Pure Go unit tests

Normal `testing` package tests that call model methods or helpers directly.

```go
// group_version_changes_test.go (excerpt)
func TestGroupVersionChanged(t *testing.T) {
	s := types.StringValue
	null := types.StringNull()
	...
	groups := map[string]func(plan, state types.List) bool{
		"configuration group": func(plan, state types.List) bool {
			st := ConfigurationGroup{FeatureVersions: state}
			return ConfigurationGroup{FeatureVersions: plan}.hasFeatureVersionChanges(context.Background(), &st)
		},
		...
	}
	cases := []struct {
		name        string
		plan, state types.List
		want        bool
	}{ ... }
	...
}
```

Great targets for unit tests:
- `toBody` of a model for tricky combinations (variables, defaults, conditions, write-only): build the struct, call `toBody`, assert with `gjson.Get(body, "data.x.optionType")`.
- `fromBody` with a captured API response: assert list re-ordering, encrypted restore, null mapping.
- Helpers (`IsEncryptedValue`, `JSONEqual`, `DefaultForVersion`, `NeedsRedeploy`, …).

Run:

```bash
go test ./internal/provider/helpers/
go test ./internal/provider/ -run 'TestGroupVersionChanged' -count 1
```

---

## 2. Offline Terraform tests (`PlanOnly`)

Use the real Terraform CLI and the in-process provider, but stop at plan. Because `ValidateConfig` runs before `Configure`, no Manager is contacted. Omit `PreCheck` so missing `SDWAN_URL` doesn't fail the test.

```go
// write_only_test.go (excerpt)
func TestWriteOnlyRequiresVersion(t *testing.T) {
	resource.Test(t, resource.TestCase{
		ProtoV6ProviderFactories: testAccProtoV6ProviderFactories,
		Steps: []resource.TestStep{{
			Config: `
resource "sdwan_other_trustsec_feature" "test" {
  name               = "write_only_test"
  feature_profile_id = "f6dd22c8-0b4f-496c-9a0b-6813d1f8b8ac"
  device_password_wo = "cisco123"
}
`,
			PlanOnly:    true,
			ExpectError: regexp.MustCompile(".device_password_wo_version. must be set when .device_password_wo. is used"),
		}},
	})
}
```

```bash
TF_ACC=1 go test ./internal/provider/ -run 'TestWriteOnly' -count 1
```

(`resource.Test` skips unless `TF_ACC` is set, even for plan-only tests. A `terraform` binary must be on `PATH`, or set `TF_ACC_TERRAFORM_PATH`.)

Note the comment at the top of `write_only_test.go`: hand-written tests must **not** be named like generated ones (`resource_sdwan_<x>_test.go`) or the generator overwrites them.

---

## 3. Acceptance tests

### 3.1 Environment

```bash
cp .env.sample .env
# edit:
TF_ACC=1
SDWAN_URL=https://10.1.1.1         # no trailing slash
SDWAN_USERNAME=admin
SDWAN_PASSWORD=password
# or SDWAN_API_TOKEN=...
```

**Important — test tags.** Almost every generated test starts with a gate like:

```go
if os.Getenv("SDWAN_2015") == "" && os.Getenv("SDWAN_2018") == "" {
	t.Skip("skipping test, set environment variable SDWAN_2015 or SDWAN_2018")
}
```

`.env.sample` does **not** contain these, so out of the box most tests are **skipped**. Add the tag that matches your lab:

```bash
SDWAN_2018=1      # lab runs 20.18.x
# or SDWAN_2015=1 for 20.15.x
```

Tags currently used on `main`: `SDWAN_209`, `SDWAN_2012`, `SDWAN_2015`, `SDWAN_2018`, `SDWAN_2601`. Tags also gate **attributes** (`test_tags` on an attribute): with `SDWAN_2015=1` only, 20.18-only attributes are left out of the test config.

Feature template tests (UX 1.0) are not tag-gated.

### 3.2 Running

```bash
make test                                   # everything enabled by your tags (long! creates real objects)
make test NAME="System Banner"              # one definition (by YAML name)
make test NAME="Transport Routing OSPF" DEBUG=1   # TF_LOG=Trace, output tee'd to test-output.log
make test NAME="System Banner" TESTARGS="-parallel 1"
```

`make test NAME="X Y"` resolves the YAML file with `name: X Y` and runs `go test -run "TestAcc.*SdwanXY"` with `-count 1 -timeout 120m`. Data source and resource tests both match.

Or directly:

```bash
set -a; source .env; set +a
go test ./internal/provider/ -run 'TestAccSdwanSystemBannerProfileParcel$' -count 1 -v -timeout 30m
```

`-count 1` disables Go's test cache (essential: acceptance tests have side effects).

### 3.3 What a generated resource test does

```go
func TestAccSdwanSystemBannerProfileParcel(t *testing.T) {
	// 1) tag gate
	// 2) checks: one TestCheckResourceAttr per attribute in the "all" config (lists use "list.0.attr")
	resource.Test(t, resource.TestCase{
		PreCheck:                 func() { testAccPreCheck(t) },     // requires SDWAN_URL + creds
		ProtoV6ProviderFactories: testAccProtoV6ProviderFactories,  // in-process provider New("test")
		Steps: []resource.TestStep{
			{ Config: prereqs + config_minimum() },                    // create with required attrs only
			{ Config: prereqs + config_all(), Check: ComposeTestCheckFunc(checks...) }, // update to all attrs
		},
	})
}
```

After each step the framework runs `plan` again and **fails if it's not empty** — that's how perpetual diffs are caught. After the last step it destroys everything, so a failing `Delete` also fails the test.

Config builders (generated):

```go
func testAccSdwanSystemBannerProfileParcelConfig_all() string {
	config := `resource "sdwan_system_banner_feature" "test" {` + "\n"
	config += ` name = "TF_TEST_ALL"` + "\n"
	config += ` description = "Terraform integration test"` + "\n"
	config += `	feature_profile_id = sdwan_system_feature_profile.test.id` + "\n"
	config += `	login = "My login banner"` + "\n"
	config += `	motd = "My motd banner"` + "\n"
	config += `}` + "\n"
	return config
}
```

Values come from the YAML: `test_value` if set, else `example` (quoted for strings). Attributes with `exclude_test` are omitted; attributes with `test_tags` are wrapped in `if os.Getenv("SDWAN_2018") != "" { config += ... }`.

### 3.4 Data source tests

They create the resource (plus prerequisites) and then read it back with the data source, **by ID**, and for parcels also **by name** (`testAccDataSourceByNameConfig`). The checks are `TestCheckResourceAttr("data.sdwan_<x>.test", "<attr>", "<example>")` against the YAML `example` values. Attributes that are write-only, encrypted, sensitive, `tf_only`, references, fixed `value`s, `dynamic_default`, `exclude_test`, or that use a `test_value` are not checked, because their read-back value is not predictable.

### 3.5 Import tests

Generated tests do not include an import step, but hand-written ones can (e.g. `resource_sdwan_scope_test.go` uses `ImportStateVerify`):

```go
{
	ResourceName:      "sdwan_example_widget.test",
	ImportState:       true,
	ImportStateVerify: true,
	ImportStateIdFunc: func(s *terraform.State) (string, error) {
		r := s.RootModule().Resources["sdwan_example_widget.test"]
		return r.Primary.ID, nil   // parcels: fmt.Sprintf("%s,%s", r.Primary.ID, r.Primary.Attributes["feature_profile_id"])
	},
	ImportStateVerifyIgnore: []string{"some_write_only_attr"},
},
```

Import verification is the best way to prove `Read` alone can rebuild state. Ignore write-only/tf-only attributes that legitimately can't be read back.

---

## 4. Testing strategy for a change

| Change | Minimum tests to run |
|---|---|
| New attribute on a parcel | `make gen`, `go build`, `make test NAME="<Parcel>"` on the Manager version(s) that support it (tag accordingly) |
| New parcel | same + data source test |
| Generator/template change | `go generate` → `git diff` review → `go build` → offline tests → acceptance tests for ≥1 resource per flavour touched |
| Helper change | `go test ./internal/provider/helpers/` + an acceptance test of a user |
| Hand-written resource | unit tests for model logic, offline tests for validation, acceptance tests (create/update/import/destroy) |
| Write-only/secret logic | add a case to `write_only_test.go` |

---

## 5. Debugging failing acceptance tests

1. Re-run just that test with `DEBUG=1` (or `TF_LOG=TRACE`), then search `test-output.log` for `HTTP Request:` lines (method, URL, payload) and the Manager's error JSON.
2. "After applying this test step, the plan was not empty": a perpetual diff. The log prints the diff; compare `toBody` (what you sent) with the GET payload (what came back). Fix with `id: true`, null mapping, `encrypted`, `optional_null_empty`, `dynamic_default`, … (chapter 10 §11).
3. "Provider produced inconsistent result after apply": `Create`/`Update` returned state different from the plan for a known value — don't overwrite planned values with API values in `Create`/`Update`.
4. `SCHVALID0001` / 400 from the Manager: the payload violates the parcel schema — usually an attribute that's new in a later release sent to an older Manager (gate it with `MinVersion`), or a default value the release no longer accepts (`version_defaults`).
5. Leftover objects after a crash: tests use names like `TF_TEST`, `TF_TEST_MIN`, `TF_TEST_ALL`; delete them in the Manager before re-running, or the next create fails with "name already exists".
6. Tests in one run share the Manager: run with `-parallel 1` (`TESTARGS="-parallel 1"`) if objects collide.

---

## 6. CI and tests

`.github/workflows/test.yml` builds and verifies generation on every push/PR. The acceptance job exists (matrix over Terraform `1.10.*`, `1.11.*`, `1.14.6`) but the actual `go test` step is **commented out** — acceptance tests require a lab Manager and are run by maintainers against their labs. So **you** are responsible for running acceptance tests for your change and saying so in the PR.
