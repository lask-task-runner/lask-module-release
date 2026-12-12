# lask-module-release

A release from the files your build leaves in `dist/`, for [Lask](https://github.com/lask-task-runner/lask). It writes a software bill of materials, scans it for known vulnerabilities, writes checksums, signs them, verifies all of it, and publishes a GitHub release.

```lask
// Re-exported, so the command line reaches each step: `lask run release.keygen`.
export * as release from "release"

// Your build writes dist/; the rest is the module's.
ship(--version: String): Array<String> = do {
  build_all(version = version)
  release.prepare(name = "hello", version = version)
  release.publish(version = version, repo = "owner/hello")
}
```

```text
COSIGN_PASSWORD=... lask run release.keygen       # once: cosign.key and cosign.pub
lask run release.update_db                        # the vulnerability database, before a release
COSIGN_PASSWORD=... GH_TOKEN=... lask run ship --version v1.0.0
```

Requires Lask 0.23.0 or later, and Docker. It runs [lask-module-tools](https://github.com/lask-task-runner/lask-module-tools)' syft, grype, cosign, gh and the everyday tools, and says what each step may reach with the constraints of [lask-module-access](https://github.com/lask-task-runner/lask-module-access).

## Install

```text
lask deps add release --git https://github.com/lask-task-runner/lask-module-release --rev <rev>
lask sync
```

## What each step may reach

Every step states its bounds with `within`, and `lask check` proves them for the containers it runs. A project that calls a step is checked against them too. None runs on the host or opens a port. Only the steps that need the network or a secret are given one, and only the steps that write a release write anything, and those write only `dist/`.

| Step | Does | Network | Project directory | Secret |
|---|---|---|---|---|
| `keygen` | writes `cosign.key` and `cosign.pub`, once; an existing key is never replaced | none | read-write | the key's password |
| `update_db` | downloads Grype's database into the volume `lask-grype-db` | `grype.anchore.io:443` | not mounted | none |
| `sbom` | writes `dist/<name>_<version>.spdx.json` with Syft | none | read; `dist/` written | none |
| `scan` | Grype over the SBOM, failing at `--fail_on`; reads the database volume read-only | none | read | none |
| `checksums` | writes `dist/SHA256SUMS` over every file of `dist/` | none | read; `dist/` written | none |
| `sign` | signs `SHA256SUMS` with `cosign.key` into `dist/SHA256SUMS.bundle` | none | read; `dist/` written | the key's password |
| `verify` | checks the signature with `cosign.pub`, then each file against `SHA256SUMS` | none | read | none |
| `prepare` | `sbom`, then `scan` while `checksums` and `sign` run, then `verify` | none | read; `dist/` written | the key's password |
| `publish` | a GitHub release of the verified files and `cosign.pub`, from a tag already pushed | `api.github.com:443`, `uploads.github.com:443` | read | `GH_TOKEN` |

The signature stays out of Sigstore's transparency log, so signing and verifying need no network. Anyone with `cosign.pub` verifies a download the same way:

```text
cosign verify-blob --key cosign.pub --insecure-ignore-tlog=true --bundle SHA256SUMS.bundle SHA256SUMS
sha256sum --strict -c SHA256SUMS
```

`dist/` is fixed: a constraint is written out in the source, so a step cannot take a directory as a parameter and still say which one it writes. `cosign.key` belongs out of the repository, with its password in a secret store. `keygen` and `sign` read `COSIGN_PASSWORD`, and `publish` reads `GH_TOKEN`, when no argument gives them. Each is bound to a `!!` parameter, so the command log masks it.

## Parameters

- `--name`: letters, digits, `.`, `_` and `-`, as it appears in the SBOM's file name.
- `--version`: a release tag, `v1.4.2` (`VersionTag` of [lask-module-types](https://github.com/lask-task-runner/lask-module-types)).
- `--fail_on`: `negligible`, `low`, `medium`, `high` (the default) or `critical`.
- `--repo`: `owner/name`.
- `--draft`: leave the GitHub release a draft.

Each one is refined in the assumed mode (`where!!`). A wrong value is refused before anything runs, and a task that passes on a `String` it was given is not made to prove it.

## Testing

```text
lask check                                         # every step within its constraints
lask sync --module test/live.lask
COSIGN_PASSWORD=test lask eval --module test/live.lask all
```

`test/live.lask` builds a small `dist/`, makes a key pair, downloads the database, and runs `prepare` from end to end. It then changes a file and expects `verify` to refuse it. It does not run `publish`, which would make a release on GitHub.
