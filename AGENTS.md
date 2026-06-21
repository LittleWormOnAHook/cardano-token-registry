# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **data/content registry**, not an application. The "product" is the
collection of off-chain Cardano token metadata JSON files in `mappings/` (one file per
token subject). There is no server, database, or web UI in this repo — the public REST API
(`https://tokens.cardano.org/metadata`) lives in the separate
[`offchain-metadata-tools`](https://github.com/input-output-hk/offchain-metadata-tools) project.

### Tooling

"Testing/linting" this repo means validating the metadata files with the
`token-metadata-creator` CLI (the same tool the CI uses). Two prebuilt static Linux binaries
are installed to `/usr/local/bin` by the startup update script:

- `token-metadata-creator` — validates and authors metadata entries
- `metadata-validator-github` — PR-level validator (requires GitHub repo/PR context)

Non-obvious gotcha: the upstream CI (`.github/workflows/ci.yaml`) downloads these tools from
`hydra.iohk.io`, but that host is **dead** (returns Cloudflare error 530). The update script
instead fetches the equivalent prebuilt tarballs from the GitHub Releases of
`input-output-hk/offchain-metadata-tools` (pinned at `v0.4.0.0`).

The upstream-documented dev environment is Nix (`shell.nix` + `nix/`), but Nix is **not**
installed and building `cardano-node` 1.27.0 from the old pinned `nixpkgs` (release-20.09) is
impractical here. Prefer the prebuilt binaries above.

### Validate (the test suite)

- Validate one file: `token-metadata-creator validate mappings/<subject>.json`
- Validate a modification (CI form for changed files): `token-metadata-creator validate <base-file> <pr-file>`
- CI only validates the files **changed in a PR** (added files via `validate <pr-file>`,
  modified files via `validate <base-file> <pr-file>`); it never re-validates the whole registry.
- Validating all 258 existing files currently yields **1 pre-existing failure** (an entry with
  `attestation verification failed for: name`). This is stale registry data, not something an
  edit introduced, and CI never re-checks it. Only validate the files you actually add/change.

### Authoring a new entry (without cardano-cli)

`cardano-cli` and `bech32` are **not** installed (they are only needed to author/sign brand-new
entries against a live node). You can still author and sign an entry end-to-end:
`token-metadata-creator` accepts a signing key as hex, bech32, or a cardano-cli text envelope.
Generate an ed25519 key with Python's `cryptography` library and derive the policy `keyHash`
with `hashlib.blake2b(pubkey, digest_size=28)` (blake2b-224). Then:

```
token-metadata-creator entry --init <subject>
token-metadata-creator entry <subject> --name ... --description ... --policy policy.json
token-metadata-creator entry <subject> -a policy.skey.hex
token-metadata-creator entry <subject> --finalize
token-metadata-creator validate <subject>.json
```

Note: `--policy` expects a cardano native-script JSON (or file path), not raw CBOR hex, in
the `v0.4.0.0` tool. A `subject` is `policyId` (base16) + `assetName` (base16); `validate` does
**not** enforce that `policyId` equals the hash of the policy, but it **does** verify the
attestation signatures against the keys in the policy.
