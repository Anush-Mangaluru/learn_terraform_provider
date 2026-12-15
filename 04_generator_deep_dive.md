# 04 — The generator, line by line

`gen/generator.go` (≈2,250 lines, `package main`, `//go:build ignore`) is the heart of the repository. This chapter explains exactly what it does, in the order it does it, so that you can predict the output of any YAML change and debug the generator when it panics.

---

## 1. How to run it

```bash
# Regenerate everything (all 275 definitions + provider.go + changelog template)
go run gen/generator.go

# Render only one definition (all definitions are still LOADED and AUGMENTED, see §3)
go run gen/generator.go "System Banner"

# The full pipeline (what you should normally use)
make gen NAME="System Banner"     # one definition
make gen                          # everything
go generate                       # everything, exactly like CI
```

`make gen` is:

```make
gen:
	go run ./gen/generator.go "$(NAME)"
	go run golang.org/x/tools/cmd/goimports -w internal/provider/
	terraform fmt -recursive ./examples/
	go run github.com/hashicorp/terraform-plugin-docs/cmd/tfplugindocs
	go run gen/doc_category.go
```

Why each step is required:

| Step | Why |
|---|---|
| generator | renders Go, HCL, shell from templates |
| `goimports` | templates over-import or under-import (e.g. `log/slog` in `provider.go`); goimports adds/removes imports and `gofmt`s the code. Without it, builds fail or CI diffs |
| `terraform fmt` | templates emit HCL with ad-hoc alignment; committed examples are `terraform fmt`-ed. Skipping this step is the #1 cause of a dirty tree after regeneration (verified) |
| `tfplugindocs` | regenerates `docs/` from the compiled provider schema + `examples/` + `templates/` |
| `doc_category.go` | rewrites `subcategory:` in each doc's front matter from the YAML `doc_category` |

Harmless output you will see on every run:

```
WARNING: Non-unique key without data_path: application
WARNING: Non-unique key without data_path: idle-timeout
...
```

These come from feature-template JSON models where the same `key` appears at several paths; they are not errors.

---

## 2. Overall structure of `main()`

```go
func main() {
	resourceName := ""
	if len(os.Args) == 2 {
		resourceName = os.Args[1]
	}

	// 1. Feature templates
	//    read every gen/definitions/feature_templates/*.yaml → []YamlConfig
	//    for each: augmentFeatureTemplateConfig(&cfg)            (reads gen/models/feature_templates/<model>.json)
	//              if resourceName == "" || cfg.Name == resourceName: render the 8 feature-template templates
	configs["FeatureTemplates"] = featureTemplateConfigs

	// 2. Profile parcels
	//    same, with augmentProfileParcelConfig (reads gen/models/profile_parcels/<model>.json)
	configs["ProfileParcels"] = profileParcelConfigs

	// 3. Generic
	//    same, with augmentGenericConfig (no JSON model at all)
	//    skips import.sh / data_source* / resource* templates depending on no_import / no_data_source / no_resource
	configs["Generic"] = genericConfigs

	// 4. provider.go — ALWAYS rendered, from ALL configs
	renderTemplate(providerTemplate, providerLocation, configs)

	// 5. Changelog guide — ALWAYS rendered
	renderTemplate("./gen/templates/changelog.md.tmpl", "./templates/guides/changelog.md.tmpl", string(CHANGELOG.md))
}
```

Key consequences:

1. **Every definition is parsed and augmented on every run**, even with `NAME`. A broken YAML or a model mismatch in *any* definition makes `make gen NAME="Something Else"` panic too. Read the panic message: it names the `model_name` that could not be found.
2. **`provider.go` and the changelog guide are always regenerated.** That is how a new definition gets registered without touching `provider.go`.
3. `NAME` must match the YAML `name:` field **exactly** (case and spaces), not the file name.

---

## 3. Phase 1: loading YAML into `YamlConfig`

`yaml.Unmarshal` fills two structs. Abbreviated:

```go
type YamlConfig struct {
	Name, Model, RestEndpoint, GetRestEndpoint, PostRestEndpoint, MinimumVersion string
	DsDescription, ResDescription, DocCategory, RootElement string
	HasVersion bool
	IdAttribute, IdFromQueryPath, IdFromQueryPathAttribute string
	FeatureTemplateIsGlobal bool
	SkipTemplates []string
	Attributes []YamlConfigAttribute
	TestTags []string
	SkipMinimumTest bool
	TestPrerequisites string
	RemoveId bool
	TypeValue string
	NoImport, NoResource, NoDataSource, NoDelete bool
	NoDataSourceNameQuery, DataSourceNameQuery bool
	ListIdAttribute string
	GetBeforeDelete, DeleteMutex, CreateMutex, FullUpdate bool
	ParcelType string          // feature | policy | policy_object
	DataSourceFilters []DataSourceFilter
}

type YamlConfigAttribute struct {
	ModelName, ResponseModelName, TfName, Type, ElementType string
	DataPath, ResponseDataPath, Keys []string
	Id, Reference, Variable, Mandatory, Optional bool
	WriteOnly, Encrypted, Sensitive, WriteOnlyTF, TfOnly bool
	ExcludeTest, ExcludeExample, ExcludeIgnore, ExcludeNull bool
	Description, Example string
	EnumValues []string; MinInt, MaxInt int64; MinFloat, MaxFloat float64; IntRanges []IntRange
	StringPatterns []string; StringMinLength, StringMaxLength int64; MinList, MaxList int64
	DefaultValue string; DefaultValuePresent, DefaultValueEmptyString bool
	Value, ValueType, TestValue, SecondaryTestValue, MinimumTestValue string
	AlwaysInclude, AlwaysIncludeParent, RequiresReplace, DynamicDefault, ForceInclude bool
	Attributes []YamlConfigAttribute            // nested list/set items
	ConditionalAttribute YamlConfigConditionalAttribute
	VariableMinVersion string
	VersionDefaults []YamlConfigVersionDefault
	...
	// internal, never authored: WoVersion, WoAttribute, CoexistingSecret, WoBaseName, notes…
}
```

Every key is documented in chapter 05 and in `gen/schema/schema.yaml`. **If you add a new key, you must add it in three places: the Go struct (with a `yaml:` tag), `gen/schema/schema.yaml` (or CI's `yamale` step rejects it), and the templates that use it.**

---

## 4. Phase 2: augmentation — enriching YAML from the vendor schema

This is what makes the definitions short. You write `model_name: login` and the generator works out that it is a String with length 1–2048, has a variable option, is optional, and what its description is.

### 4.1 Feature templates — `augmentFeatureTemplateConfig` / `parseFeatureTemplateAttribute`

Input model: `gen/models/feature_templates/<model>.json` where `<model>` defaults to `snakeCase(name)` (override with `model:`). The JSON is the Manager's feature-template *definition*: a `fields` array (or `children` for nested) of objects like:

```json
{
  "key": "login",
  "dataPath": [],
  "dataType": { "type": "string", "minLength": 1, "maxLength": 2048 },
  "defaultOption": "ignore",
  "details": "Set message to display before login prompt",
  "objectType": "object",
  "optionType": ["constant", "variable", "ignore"]
}
```

For each YAML attribute the generator finds the field by `key == model_name` (disambiguating by `data_path` when the key is not unique) and derives:

| JSON | → YAML/attribute field |
|---|---|
| `details` | `Description` (if not set in YAML) |
| `dataPath` | `DataPath` (if not set) |
| `primaryKeys` | `Keys` (list item identity) |
| `objectType` | `ObjectType`: `object`, `node-only`, `list`, `tree` |
| `dataType.type` ∈ string-ish types (`string`, `ip`, `ipv4-prefix`, `passphrase`, `mac`, …) | `Type: String` (+ `minLength/maxLength` except for passphrases) |
| `enum` | `Type: String`, `EnumValues` from `dataType.values[].key` |
| `enumList` | `Type: Set`, `ElementType: String` |
| `radioButtonList` | `Type: String`, enum from `values[].value` |
| `number`, `numberFixedInterval`, `holdTime`, `bandwidth` | `Type: Int64`, `MinInt/MaxInt` |
| `float` | `Type: Float64` |
| `boolean` | `Type: Bool` |
| `objectType: list` | `Type: Set`, element String or Int64 |
| `objectType: tree` with nested YAML attributes | `Type: List`, recurse into children |
| `dataType.default` | `DefaultValue` |
| `defaultOption` | `DefaultOption` |
| `optionType` lacks `ignore` (and not a tree, and not `exclude_ignore`) | `Mandatory = true` |
| `optionType` contains `variable` | `Variable = true` → a `<tf_name>_variable` twin is generated |

If a key is not found: `panic("Could not find element in schema: <model_name> ...")`.

### 4.2 Profile parcels — `augmentProfileParcelConfig` / `parseProfileParcelAttribute`

Input model: `gen/models/profile_parcels/<model>.json`, shaped `{"request": <JSON Schema of the POST body>}`. The generator walks `request.properties.data` (or the first `oneOf` branch) following the attribute's `data_path`, handling `properties`, `items`, `oneOf` at the root, `oneOf` inside an object, and `items.oneOf` inside arrays.

At the target node, UX 2.0 schemas describe every value as a **`oneOf` of option types**:

```json
"login": {
  "type": "object",
  "oneOf": [
    { "properties": { "optionType": {"enum": ["variable"]}, "value": {"type":"string","pattern":"^\\{\\{...\\}\\}$"} } },
    { "properties": { "optionType": {"enum": ["global"]},   "value": {"type":"string","minLength":1,"maxLength":2048} } },
    { "properties": { "optionType": {"enum": ["default"]},  "value": {"type":"string","enum":[""]} } }
  ]
}
```

Derivations:

| Schema | → attribute |
|---|---|
| node `description` | **overrides** YAML `description` (the schema wins; YAML is only a fallback) |
| `global` branch `value.type == string` (or `anyOf/oneOf` string) | `Type: String` (or keep `StringInt64` if forced) + `minLength`, `maxLength`, `pattern`, `enum` |
| `global` branch is an enum in **several sibling `oneOf` branches** | Enums are merged, but only if *every* branch restricts the value to an enum (otherwise no `OneOf` validator) |
| `global` `value.type == boolean` | `Type: Bool` |
| `global` `value.type` integer/number | `Type: Int64` (+ min/max), or `Float64` if `multipleOf` exists; disjoint `anyOf` ranges → `IntRanges` |
| `global` `value.type == array` of strings/integers | `Type: Set`, `ElementType: String/Int64`, `minItems/maxItems` |
| `global` `value.const` true/false | `Bool`; other `const` → `String` |
| a `variable` branch exists | `Variable = true` → `<tf_name>_variable` twin |
| a `default` branch exists | `DefaultValuePresent = true`; its `value.default` / `value.enum[0]` / `value.minimum` → `DefaultValue` (or `DefaultValueEmptyString` for `""`) |
| **no** `global` branch, but a default | the value becomes a **fixed `Value`** (not a user attribute) unless `write_as_default: true` |
| no `default` branch, not variable | `Mandatory = true` (unless `ignore_mandatory`) |
| attribute inside a `oneOf` alternative without a default | `ExcludeNull = true` (don't emit when null, otherwise you'd send fields of the wrong alternative) |
| `type: array` of objects (or `oneOf[0].type == array`) with nested YAML attributes | `Type: List` (or keep `Set`), `minItems/maxItems`, recurse into `items` |

Then, still in augmentation:

1. `TfName` defaults to `snakeCase(model_name)` (`referenceBandwidth` → `reference_bandwidth`).
2. Condition names in `conditional_attribute` are snake-cased.
3. `resolveConditionTfOnly` marks conditions that point at `tf_only` attributes.
4. **`rewriteWriteOnlyTF`** expands every `write_only_tf: true` attribute into three attributes (`x`, `x_wo`, `x_wo_version`) and **panics at generate time** on misuse: non-String type, missing `sensitive: true`, anywhere under a Set, or a secret marked `id: true`. See chapter 10.
5. Default descriptions: `"This data source can read the <Name> <ParcelType>."` / `"This resource can manage a <Name> <ParcelType>."`.

### 4.3 Generic — `augmentGenericConfig`

No JSON model. Only: default `TfName` from `ModelName` (recursively), `rewriteWriteOnlyTF`, default descriptions. **Everything (type, validators, mandatory, descriptions) must be written explicitly in the YAML.**

---

## 5. Phase 3: rendering and section-merging — `renderTemplate`

```go
func renderTemplate(templatePath, outputPath string, config interface{}) {
	// 1. skip if any entry of config.SkipTemplates is a substring of templatePath
	// 2. read template; for .go templates drop the first line ("//go:build ignore")
	// 3. parse with text/template + the `functions` FuncMap, execute with the config
	// 4. if output file does NOT exist → create dirs, write rendered output as-is
	// 5. if output file exists AND it's a .go file → SECTION MERGE (below)
	// 6. if output file exists and it's NOT .go (.tf, .sh, .tmpl) → overwrite entirely
}
```

### 5.1 The section-merge algorithm (step 5) — exact semantics

```go
for each line of the EXISTING file:
	if not inside a section:
		if line matches `//template:begin <name>`:   enter section <name>  (line itself is NOT copied)
		else:                                         copy line to output   ← your hand-written code survives
	else (inside section <name>):
		if line matches `//template:end <name>`:      leave section; append getTemplateSection(rendered, <name>)
		else:                                         drop line              ← old generated code is discarded
```

`getTemplateSection(rendered, name)` returns the lines from `//template:begin name` to `//template:end name` (inclusive) of the freshly rendered output.

What this means in practice — memorise these five rules:

1. **Code outside any section is never touched.** Add helper functions, extra methods, comments between sections freely.
2. **A section whose markers you removed is never touched again.** It's now plain code outside any section.
3. **A section present in the template but absent from the existing file is NOT added.** If a template gains a new section (or you deleted one by removing markers), regenerating won't bring it back. To get a generated section back: delete the file (or paste the markers back) and regenerate.
4. **The output file's structure is the existing file's structure.** Order of sections follows the existing file.
5. **A file with no markers at all is left exactly as it is** (every line is "outside a section"). That is why hand-written resources can keep a YAML definition that renders `resource.go`: the hand-written file wins. (The `configuration_group_devices.yaml` and `policy_group_devices.yaml` definitions rely on this.)

The marker comment format is fixed (regexes `\/\/template:begin\s(.*?)$` / `\/\/template:end\s(.*?)$`): keep the exact text `//template:begin <name>` at the end of the line. The prefix `// Section below is generated&owned by "gen/generator.go".` is cosmetic but conventional.

### 5.2 `skip_templates`

`skip_templates: ["model.go", "resource_test.go"]` skips any template whose **path contains** one of the strings. Because it's a substring check, `"resource.go"` also matches `.../resource.go` but **not** `resource_test.go` (different string), and `"data_source.go"` does not match `data_source_test.go`. Be explicit.

Generic additionally has `no_import`, `no_data_source`, `no_resource`, which skip the corresponding templates **and** affect registration in `provider.go`.

---

## 6. The template function map

All helpers callable from templates (from the `functions` FuncMap):

| Function | Purpose |
|---|---|
| `toGoName` | `snake_case` → `SnakeCase` (struct field names) |
| `toVersionName` | like `toGoName` but `Version(s)` → `Id(s)` (for version-tracking fields) |
| `camelCase` | `"System Banner"` → `SystemBanner`, also handles `-` |
| `snakeCase` | `"System Banner"` → `system_banner`; `routerId` → `router_id` |
| `sprintf`, `toLower`, `add`, `contains` | utilities |
| `path` | join `[]string` with `.` (sjson/gjson path) |
| `hasId`, `getId` | attribute with `id: true` |
| `hasName`, `getListNameAttribute`, `getListIdAttribute` | data-source lookup by name |
| `hasReference`, `countReferences` | attributes used in URL placeholders / import IDs |
| `hasVersionAttribute` | any `Version`/`Versions`/`VersionString` attributes (generic) |
| `getResponseModelPath` | path used when reading (honours `response_model_name`, `response_data_path`) |
| `getGjsonType` | `String`→`String`, `Int64`→`Int`, `Float64`→`Float`, `Bool`→`Bool` |
| `isListSet`, `isList`, `isSet`, `isStringListSet`, `isInt64ListSet` | collection of primitives |
| `isNestedListSet`, `isNestedList`, `isNestedSet` | collection of objects |
| `isStringInt64` | special type: Terraform String, payload integer |
| `hasConfigurableAttribute` | avoids unused loop variables when every child is a fixed `value` |
| `getParentModelName` | first element of `data_path` or the model name |
| `getProfileParcelSuffix`, `getProfileParcelName` | `_feature` / `_policy` / `""` and full snake name |
| `isUx20Feature` | `doc_category` does **not** start with `(Classic)` |
| `hasConditional`, `buildConditionalLogic`, `buildConditionalDescription`, `hasTfOnlyConditional`, `filterTfOnlyConditions` | `conditional_attribute` → Go `if` expression + doc text |
| `hasMinVersionCondition`, `variableConditional`, `defaultValueExpr` | version-gated logic: decides whether `toBody` takes a `ver *version.Version` argument |
| `hasStringValidator`, `hasRegexpValidator`, `hasFloat64Validator`, `hasInt64RangesValidator`, `hasListSizeValidator`, `hasSetSizeValidator` | decide which validator packages to import |
| `writeOnlyTF*`, `coexistingSecret*`, `hasWriteOnlyTF`, `hasNestedWriteOnlyTF`, `hasDeepWriteOnlyTF`, `hasAnyWriteOnlyTF`, `needsValidateConfig`, `sensitiveVariableAttributes` | write-only secret machinery |

Example: how `conditional_attribute` becomes Go code. YAML:

```yaml
conditional_attribute:
  conditions:
    - name: gateway
      value: nextHop
```

`buildConditionalLogic(attr.ConditionalAttribute, attributes, "item")` returns `" && item.Gateway.ValueString() == \"nextHop\""`, which the template appends to its `if` guard, so the attribute is only written to the payload when `gateway == "nextHop"`. `buildConditionalDescription` returns `", Attribute conditional on `gateway` equal to `nextHop`"` for the docs.

`type: MinVersion` conditions become `ver.GreaterThanOrEqual(version.Must(version.NewVersion("20.18.1")))` and flip `hasMinVersionCondition` → the model's `toBody` signature becomes `toBody(ctx, ver *version.Version)` and every caller fetches `r.client.ManagerVersion`.

---

## 7. Changing the generator or templates safely

1. Make the change in `gen/generator.go` and/or `gen/templates/...`.
2. Run the **full** pipeline: `go generate` (or `make gen` without `NAME`).
3. `go build ./...` — templates that render invalid Go only fail here.
4. `git diff --stat` — expect changes only where you intended. A template tweak that changes 300 files when you expected 3 usually means a condition is wrong.
5. Spot-read a few generated files for each flavour.
6. Run offline tests (`TF_ACC=1 go test ./internal/provider/ -run 'TestWriteOnly|TestGroup' -count 1`) and acceptance tests for a representative resource per flavour.
7. If you added a YAML key: update `gen/schema/schema.yaml` and run `yamale -s gen/schema/schema.yaml gen/definitions/`.

Debugging tips:

- **Template execution errors** print `Error executing template: template: resource.go:123:45: executing "resource.go" at <.Foo>: can't evaluate field Foo in type main.YamlConfigAttribute`. The line/column are in the template **after** the first line was stripped, so add 1 to the line number when looking at the file.
- **Panics** like `Could not find element in schema: fooBar` mean `model_name`/`data_path` don't match the JSON model. Use `jq` to find the actual path: `jq '.. | objects | select(has("fooBar")) | keys' gen/models/profile_parcels/x.json`.
- To inspect what augmentation produced, temporarily add `fmt.Printf("%+v\n", config.Attributes[i])` after `augment…Config` and run with `NAME`.
