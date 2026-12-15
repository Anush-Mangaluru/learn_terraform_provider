# 14 — CI, release and supply chain

---

## 1. CI: `.github/workflows/test.yml`

Triggered on every push and pull request (except README-only changes) and manually.

### Job `build` (the one that actually gates PRs)

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: actions/setup-python@v7          # python 3.10
  - uses: actions/setup-go@v7              # go-version-file: go.mod
  - uses: hashicorp/setup-terraform@v4
    with:
      terraform_version: 1.14.6           # must be >= 1.11 for write-only attributes in tfplugindocs
  - run: pip install yamale
  - run: yamale -s gen/schema/schema.yaml gen/definitions/   # 1. every YAML definition is valid
  - run: go mod download
  - run: go generate                                        # 2. regenerate EVERYTHING
  - run: git diff --exit-code                               # 3. ...and nothing may change
  - run: go build -v .                                      # 4. it compiles
```

What this means for you:

1. **Commit generated output.** If you edit YAML but don't commit the regenerated Go/examples/docs, step 3 fails.
2. **Don't hand-edit generated sections.** Step 2 reverts them and step 3 fails.
3. **Use the same toolchain versions** as CI locally (Go from `go.mod`, Terraform ≥ 1.11, ideally 1.14.x), otherwise your `go generate` output may differ (formatting, docs for write-only attributes) and CI fails even though "it works on my machine".
4. **Every new YAML key needs `schema.yaml`**, or step 1 fails.

Reproduce CI locally before pushing:

```bash
yamale -s gen/schema/schema.yaml gen/definitions/ \
 && go generate \
 && git diff --exit-code \
 && go build -v . \
 && echo "CI would pass"
```

### Job `test`

Matrix over Terraform `1.10.*`, `1.11.*`, `1.14.6`, `max-parallel: 1`. It sets up Go and Terraform and downloads modules, but the actual acceptance test step is **commented out** (it needs a lab Manager and secrets). Maintainers run acceptance tests against their own labs; contributors are expected to run the relevant ones themselves.

---

## 2. Release: `.github/workflows/release.yml`

Triggered by pushing a tag `v*` (e.g. `v0.12.2`).

1. Checkout with full history (`fetch-depth: 0`) so GoReleaser sees previous tags.
2. Setup Go.
3. Import the GPG signing key (`secrets.GPG_PRIVATE_KEY`, `secrets.PASSPHRASE`).
4. Install Syft; generate **SPDX** and **CycloneDX** SBOMs for the source tree.
5. Run **GoReleaser** (`release --clean`) with `GPG_FINGERPRINT`.
6. Upload SBOMs as an artifact; a second job commits them into `sbom/<version>/` and `sbom/latest/` on `main` and updates `sbom/latest/README.md`.

### `.goreleaser.yml`

```yaml
builds:
- env: [CGO_ENABLED=0]              # static binaries, required for HCP Terraform etc.
  flags: [-trimpath]
  ldflags: ['-s -w -X main.version={{.Version}} -X main.commit={{.Commit}}']
  goos: [freebsd, windows, linux, darwin]
  goarch: [amd64, '386', arm, arm64]
  ignore: [{goos: darwin, goarch: '386'}]
  binary: '{{ .ProjectName }}_v{{ .Version }}'
archives:
- formats: ['zip']
  name_template: '{{ .ProjectName }}_{{ .Version }}_{{ .Os }}_{{ .Arch }}'
checksum:
  extra_files: [{glob: 'terraform-registry-manifest.json', name_template: '{{ .ProjectName }}_{{ .Version }}_manifest.json'}]
  name_template: '{{ .ProjectName }}_{{ .Version }}_SHA256SUMS'
signs:
  - artifacts: checksum              # GPG detached signature of the SHA256SUMS file
release:
  extra_files: [{glob: 'terraform-registry-manifest.json', ...}]
changelog:
  disable: true                      # CHANGELOG.md is maintained by hand
```

This layout (zip per OS/arch, `SHA256SUMS`, `SHA256SUMS.sig`, `manifest.json`) is exactly what the **Terraform Registry** requires to ingest a release. The registry watches the GitHub repo's releases; the GPG public key is registered in the registry namespace.

`terraform-registry-manifest.json`:

```json
{ "version": 1, "metadata": { "protocol_versions": ["6.0"] } }
```

declares that the provider speaks plugin protocol 6 (Terraform ≥ 1.0).

`main.version` is injected by `-X main.version=...`; that's the value providers report in `Metadata` and that users see in `terraform version`.

---

## 3. Release checklist (maintainer view)

1. All changes merged with regenerated code/docs; CI green.
2. `CHANGELOG.md`: rename `## X.Y.Z (unreleased)` → `## X.Y.Z`, regenerate (`go generate`) so the docs changelog follows, commit ("Changelog version update for rX.Y.Z" is the convention used in history).
3. Update `templates/index.md.tmpl` if supported Manager versions changed; regenerate.
4. Tag and push: `git tag vX.Y.Z && git push origin vX.Y.Z`.
5. Watch the Release workflow; verify the GitHub release assets and that the registry picks up the version.
6. The SBOM commit lands on `main` automatically ("Add SBOM for vX.Y.Z").

---

## 4. Versioning policy

The provider is pre-1.0 (`0.x`). `CONTRIBUTING.md`: "as we follow semantic versioning, we may reserve breaking changes until the next major version release". In practice breaking changes are released in minor versions (e.g. 0.12.0) and flagged with **BREAKING CHANGE:** in the changelog, ideally with a state upgrader (chapter 10 §6) so existing state keeps working.
