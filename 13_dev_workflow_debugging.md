# 13 — Local development workflow and debugging

This chapter is the practical "how do I actually iterate" guide: build, point Terraform at your binary, read logs, explore the API with `curl`, and attach a debugger.

---

## 1. Use your locally built provider with `dev_overrides`

### 1.1 Build/install

```bash
cd terraform-provider-sdwan
go install .                                   # → $(go env GOPATH)/bin/terraform-provider-sdwan
ls -l "$(go env GOPATH)/bin/terraform-provider-sdwan"
```

### 1.2 Tell Terraform to use it

Create `~/.terraformrc` (macOS/Linux) or `%APPDATA%/terraform.rc` (Windows):

```hcl
provider_installation {
  dev_overrides {
    "CiscoDevNet/sdwan" = "/Users/<you>/go/bin"     # the DIRECTORY containing terraform-provider-sdwan
  }
  # For all other providers, install them directly from their origin provider
  # registries as normal.
  direct {}
}
```

Tip: keep it in a separate file and enable it only when you need it, so your normal work keeps using released versions:

```bash
export TF_CLI_CONFIG_FILE="$HOME/.terraformrc-sdwan-dev"
```

### 1.3 A scratch workspace

```hcl
# ~/sdwan-scratch/main.tf
terraform {
  required_providers {
    sdwan = { source = "CiscoDevNet/sdwan" }
  }
}

provider "sdwan" {}   # SDWAN_URL / SDWAN_USERNAME / SDWAN_PASSWORD from env

resource "sdwan_system_feature_profile" "sys" {
  name        = "DEV_SYS"
  description = "dev"
}

resource "sdwan_system_banner_feature" "b" {
  name               = "DEV_BANNER"
  feature_profile_id = sdwan_system_feature_profile.sys.id
  login              = "hello"
}
```

```bash
export SDWAN_URL=https://10.1.1.1 SDWAN_USERNAME=admin SDWAN_PASSWORD='...'
cd ~/sdwan-scratch
terraform plan          # NO `terraform init` needed with dev_overrides (init may error on the overridden provider; other providers still need init)
terraform apply
```

Terraform prints a warning "Provider development overrides are in effect" — that's how you know your binary is used.

### 1.4 The inner loop

```bash
# 1. edit YAML / template / Go
make gen NAME="System Banner"        # only if YAML/templates changed
go install .
# 2. in the scratch dir
terraform plan / apply / plan        # the second plan MUST be empty
terraform import ...                 # test import path
terraform destroy
```

---

## 2. Logs

| Variable | Effect |
|---|---|
| `TF_LOG=DEBUG` (or `TRACE`) | Everything: Terraform core + provider (`tflog`) + the HTTP client's `slog` lines |
| `TF_LOG_PROVIDER=DEBUG` | Only provider logs |
| `TF_LOG_PATH=./tf.log` | Write logs to a file instead of stderr |

What to grep for:

```bash
TF_LOG=DEBUG TF_LOG_PATH=tf.log terraform apply
grep -n "HTTP Request:" tf.log          # method + URL (+ payload)
grep -n "HTTP Response:" tf.log         # response bodies
grep -n "Beginning Create\|Create finished" tf.log   # tflog lines from generated CRUD
grep -n "JSON error\|StatusCode" tf.log # API failures
```

> Logs contain request bodies, i.e. **secrets**. Don't paste them into issues without scrubbing. (Use `sdwan.NoLogPayload` on sensitive calls in hand-written code.)

The acceptance-test equivalent is `make test NAME="..." DEBUG=1` → `test-output.log`.

---

## 3. Explore the Manager API with `curl`

When writing or fixing a definition you need to see real request/response payloads. Session-based login:

```bash
M=https://10.1.1.1
curl -sk -c /tmp/sdwan.cookies -X POST "$M/j_security_check" \
     --data-urlencode "j_username=$SDWAN_USERNAME" --data-urlencode "j_password=$SDWAN_PASSWORD"
TOKEN=$(curl -sk -b /tmp/sdwan.cookies "$M/dataservice/client/token")

api() { curl -sk -b /tmp/sdwan.cookies -H "X-XSRF-TOKEN: $TOKEN" -H 'Content-Type: application/json' "$@"; }

api "$M/dataservice/client/about" | jq .data.version                         # Manager version
api "$M/dataservice/v1/feature-profile/sdwan/system" | jq '.[] | {profileId, profileName}'
api "$M/dataservice/v1/feature-profile/sdwan/system/<fp-id>/banner" | jq .
api "$M/dataservice/v1/feature-profile/sdwan/system/<fp-id>/banner/<parcel-id>" | jq .payload
```

The single best way to write a correct definition: **create the object in the Manager GUI**, GET it, and model the YAML on the real payload (field names, nesting, which `optionType`s appear, ordering of list items).

The Manager also serves Swagger at `https://<manager>/apidocs`.

---

## 4. Debugging with Delve

Upstream `main.go` has no debug flag. Add one **locally** (don't commit unless agreed):

```go
import (
	"context"
	"flag"
	"log"
	...
)

func main() {
	var debug bool
	flag.BoolVar(&debug, "debug", false, "set to true to run the provider with support for debuggers like delve")
	flag.Parse()

	opts := providerserver.ServeOpts{
		Address: "registry.terraform.io/CiscoDevNet/sdwan",
		Debug:   debug,
	}
	...
}
```

### 4.1 From the terminal

```bash
dlv debug . --headless=false -- -debug
# (dlv) break internal/provider/resource_sdwan_system_banner_feature.go:150
# (dlv) continue
# The provider prints:
#   Provider started. To attach Terraform CLI, set the TF_REATTACH_PROVIDERS environment variable with the following:
#   TF_REATTACH_PROVIDERS='{"registry.terraform.io/CiscoDevNet/sdwan":{...}}'
```

In a second terminal:

```bash
export TF_REATTACH_PROVIDERS='{"registry.terraform.io/CiscoDevNet/sdwan":{...}}'
cd ~/sdwan-scratch && terraform apply
```

Terraform now talks to the process under the debugger; breakpoints hit.

### 4.2 From VS Code

`.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug SD-WAN provider",
      "type": "go",
      "request": "launch",
      "mode": "debug",
      "program": "${workspaceFolder}",
      "args": ["-debug"],
      "env": {}
    }
  ]
}
```

Start it, copy `TF_REATTACH_PROVIDERS` from the Debug Console, export it in a terminal, run Terraform.

### 4.3 Debugging acceptance tests

Acceptance tests run the provider in-process, so you can debug them like any Go test (VS Code "debug test" CodeLens on the test function), with `TF_ACC=1` and credentials in the launch configuration's `env`.

---

## 5. Inspecting state

```bash
terraform state show sdwan_system_banner_feature.b
terraform show -json | jq '.values.root_module.resources[] | select(.type=="sdwan_system_banner_feature")'
```

Useful to confirm nulls vs empty strings, list order, that `_wo` values are absent, `version` increments.

---

## 6. Quick commands cheat sheet

```bash
go build ./...                                       # compile everything
go vet ./internal/provider/                          # static checks
make gen NAME="<Definition Name>"                    # regenerate one definition (+ provider.go, docs)
go generate                                          # regenerate everything (what CI does)
git status --short                                   # must be empty after regenerating untouched definitions
yamale -s gen/schema/schema.yaml gen/definitions/    # YAML schema validation (CI step)
go test ./internal/provider/helpers/                 # unit tests
TF_ACC=1 go test ./internal/provider/ -run TestWriteOnly -count 1     # offline provider tests
make test NAME="<Definition Name>" DEBUG=1           # acceptance test for one definition
go install . && (cd ~/sdwan-scratch && terraform plan)
```
