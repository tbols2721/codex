# Fork pipeline and maintenance

This runbook describes the independent status-line fork, not the upstream
OpenAI release infrastructure. It is a map of the checked source and workflow
contracts, not an instruction to publish a release or change an installed CLI.

Reviewed baseline: `custom-main` at
`606aa587cc636ae28cb6c1f19afba67ccab40819`.
The upstream base in [.statusline-upstream.json](.statusline-upstream.json)
is `rust-v0.180.0` at `cc8ab2ea5654c15673ca3095fee461c88429a0c3`.
The original upstream branch and release lineage remain separate.

## Architecture and source ownership

- [codex-rs](codex-rs/) is the Rust workspace, including the CLI, terminal UI,
  app server and host binaries. The custom status-line choices live in the
  fork's UI/configuration behavior. Preserve their semantics when merging
  the next upstream release.
- [codex-cli](codex-cli/) and [sdk](sdk/) contain upstream packaging and SDK
  components. The root [package.json](package.json) and pnpm lockfile support
  repository tooling.
- The [maintenance](maintenance/) scripts implement staging, verification,
  promotion and rollback for a separate local status-line package. Read the
  [fork guide](STATUSLINE_FORK.md) and [maintenance guide](maintenance/README.md)
  before running them. These are maintenance tools, not upstream services.
- [AGENTS.md](AGENTS.md), [SECURITY.md](SECURITY.md), [LICENSE](LICENSE) and
  [NOTICE](NOTICE) remain authoritative. Preserve upstream copyright and
  fork-specific history. Do not send a fork maintenance PR to upstream.

## Build and local validation

Use isolated candidate checkouts and the exact toolchain specified in
[codex-rs/rust-toolchain.toml](codex-rs/rust-toolchain.toml)
(Rust 1.99.1 with clippy, rustfmt and rust-src at this baseline).
Root tooling specifies Node >=24.22.1 and pnpm >=10.34.5 in
[package.json](package.json), with a pinned pnpm package-manager declaration.
Bazel configuration and platform-specific helpers are in the root build files.
Do not replace the official installed CLI or local profiles for a test.

Review [justfile](justfile) and the upstream project instructions. Typical
checks in an isolated checkout, with reviewed dependencies available:

```sh
just fmt-check
just test -p codex-tui
just test-github-scripts
(cd maintenance && python3 test_update.py)
```

Use targeted nextest package/test filters for changed Rust crates. Build a
candidate CLI with the workspace's supported Rust commands and use
`just assemble-codex-package` only as documented, not global installation.
The maintenance tests use temporary repository fixtures and cover stale
verification receipts, history preservation, interrupted promotion and rollback.
They do not prove a local live model or login works.

The regular maintenance sequence is check stable release, stage an exact
release tag on a separate branch, resolve conflicts preserving fork features,
verify with matching official package/helpers/resources, review the candidate
UI, then explicitly approve promotion. Keep the actual release version intact;
do not replace it with a development placeholder. A verification receipt is
specific to the source, build, executable and helper bytes. Any change demands
re-verification. Rollback switches the verified local package rather than
rewriting source history. Verify with authorized local data; a live inference
request is separate from offline tests and needs separate authorization.
Do not run the installer or promotion process for a documentation change.

## Inherited GitHub Actions

Workflow files are in [.github/workflows](.github/workflows/). Current policy:

| Workflow family | Event and work | Fork maintenance role |
| --- | --- | --- |
| blocking-ci | PR, push to upstream-style main; calls Bazel, blob-size, Cargo policy, spelling, repo, Rust and SDK jobs, aggregate CI required | PR validation only; custom-main is not the push filter |
| v8-canary | PR/manual/reusable; detects file changes and conditionally runs Cargo/V8 and platform builds | Conditional validation |
| rust-ci-full / postmerge-ci | reusable, manual, full-ci branch pattern; postmerge on main | Extended system validation, not ordinary docs-only promotion |
| CLA and issue workflows | CLA PR target/comment; issue labels, deduplication, translation and stale handling | Upstream repository/owner guards; not fork publishing |
| rust-release / rusty-v8-release | version tags | Builds and publishes upstream-style packages/assets; never trigger during maintenance documentation work |
| python-runtime / python-sdk releases | reusable, manual, python-v tags or guarded workflow-run | Upstream package/release contracts, not a fork SDK publication instruction |

Check exact job status on the specific PR head. The inherited workflows have
large cross-platform matrices and can be unavailable or fail because fork
permissions, caches or upstream infrastructure differ. A skipped build,
startup failure, or a previous green result is not success for the current
head. The public source contains inherited release jobs that can publish NPM,
R2, package assets, Windows package metadata, or trigger a website deployment.
Do not create release tags, dispatch these jobs, or start a downstream
publication merely to validate a fork documentation change.

## Credentials and security boundary

Referenced secret names below are from the public workflow source only,
not secret values or a claim that any are configured on the fork.

- Build/cache: `CODEX_BAZEL_GCS_BUCKET`,
  `CODEX_BAZEL_GCS_WORKLOAD_IDENTITY_PROVIDER`.
- Upstream issue automation: `CODEX_OPENAI_API_KEY`.
- R2 publisher: `CODEX_R2_ACCESS_KEY_ID`,
  `CODEX_R2_SECRET_ACCESS_KEY`.
- Apple signing/provisioning: `AKV_CODESIGN_AZURE_CLIENT_ID`,
  `AKV_CODESIGN_CERTIFICATE_SHA256`, `AKV_CODESIGN_KEY_NAME`,
  `AKV_CODESIGN_KEY_VAULT_NAME`, `AKV_CODESIGN_KEY_VERSION`,
  `AKV_CODESIGN_PKCS11_LIBRARY_BLOB_URI`,
  `AKV_CODESIGN_PKCS11_LIBRARY_SHA256`,
  `AKV_CODESIGN_RCODESIGN_BLOB_URI`,
  `AKV_CODESIGN_RCODESIGN_SHA256`, `AKV_CODESIGN_SUBSCRIPTION`,
  `AKV_CODESIGN_TENANT`, `AKV_NOTARIZATION_KEY_NAME`,
  `AKV_NOTARIZATION_KEY_VERSION`,
  `CODEX_CLI_PROVISIONING_PROFILE_BASE64`,
  `CODEX_CLI_PROVISIONING_PROFILE_SHA256`,
  `CODEX_CLI_PROVISIONING_TEAM_ID`.
- Windows signing: `AZURE_ARTIFACT_SIGNING_ACCOUNT_NAME`,
  `AZURE_ARTIFACT_SIGNING_CERTIFICATE_PROFILE_NAME`,
  `AZURE_ARTIFACT_SIGNING_CLIENT_ID`,
  `AZURE_ARTIFACT_SIGNING_ENDPOINT`,
  `AZURE_ARTIFACT_SIGNING_SUBSCRIPTION_ID`,
  `AZURE_ARTIFACT_SIGNING_TENANT_ID`.
- Upstream deployment: `DEV_WEBSITE_VERCEL_DEPLOY_HOOK_URL`,
  `WINGET_PUBLISH_PAT`. GitHub supplies its own `GITHUB_TOKEN`.

The repository's default workflow token permissions were read-only and
Actions could not approve pull requests at review. Individual inherited jobs
can request wider permissions. Never copy an upstream credential into the
fork, expose login state, activate an external deployment or reuse personal
profiles for a synthetic test. Keep model credentials, artifact paths,
personal configuration, logs and build output out of new source changes.
The Cargo deny and repository checks are useful but not a substitute for
independent security review. Read the security policy before reporting issues.

## Git and release maintenance

Default branch safety and immutable version-tag rules are active; do not
force-push, delete the protected branch, retarget a version tag, or reset to
upstream. The current custom maintenance procedure uses a reviewed
fast-forward after a local verification receipt. The inherited action checks
are not currently enforced as required status contexts on custom-main;
do not claim otherwise or bypass a failed checked candidate. A docs PR does
not install, promote, tag or initiate release publication. Review external
publisher behavior and authorization separately if a future release pipeline
is requested.
