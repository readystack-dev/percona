# Provenance — Percona (`9.7.2-3-CE-ubuntu24.04-r5`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/percona/percona-server
- Revision built: `Percona-Server-9.7.2-3` (commit `45d3d00fefeeda215229e834e43d60a08bd0bf6c`)
- Source tree: `9d4e6535b7c638efae00f564d44beae1c195090061a6a08a58cd59c0d4af83b7` over 63392 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796819393` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/percona:9.7.2-3-CE-ubuntu24.04-r5` — index digest `sha256:d97cfbef81b022f5d211206fcc12b0f206a8346141d93a75fcadc0369741bc44` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:6a6318baa5ccdffe39390ca1b03f0611ccdf100b677a2806f1adec87186ac06b` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/percona:9.7.2-3-CE-ubuntu24.04-r5`

## Pinned inputs, and why

- 25 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 1, dependency versions readystack sets 14, pins in the kit's dockerfiles 2, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-percona-9.7.2-3-CE-ubuntu24.04-r5.trail.json`, published beside this archive and signed with the release key (`ReadyStack-percona-9.7.2-3-CE-ubuntu24.04-r5.trail.json.sigstore`), and readable at https://readystack.dev/products/percona/trail/9.7.2-3-CE-ubuntu24.04-r5.

