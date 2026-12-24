[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fpercona-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/percona) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/percona)](https://hub.docker.com/r/readystack/percona) [![Grade at release](https://img.shields.io/badge/grade%20at%20release-A%20%2894%25%29-2ea44f)](https://readystack.dev/products/percona) [![Signed: cosign](https://img.shields.io/badge/signed-cosign-2ea44f)](https://readystack.dev/keys/cosign.pub) ![SBOM: SPDX](https://img.shields.io/badge/SBOM-SPDX-2ea44f) ![Provenance: SLSA v1](https://img.shields.io/badge/provenance-SLSA%20v1-2ea44f) ![Offline rebuild: verified](https://img.shields.io/badge/offline%20rebuild-verified-2ea44f)

# Percona: ReadyStack build kit

The offline build kit for the Docker image `readystack/percona:9.7.2-3-CE-ubuntu24.04-r11`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [9.7.2-3-CE-ubuntu24.04-r11](https://github.com/readystack-dev/percona/releases/tag/9.7.2-3-CE-ubuntu24.04-r11)
- Image: [`docker.io/readystack/percona:9.7.2-3-CE-ubuntu24.04-r11`](https://hub.docker.com/r/readystack/percona/tags), manifest digest `sha256:3cdd502331be420f84a8729f04fa1be957ad4ebd51e3910bdc687fd8cc548372`
- Product page: https://readystack.dev/products/percona
- Source and build recipe: https://readystack.dev/products/percona/recipe
- Build trail: https://readystack.dev/products/percona/trail/9.7.2-3-CE-ubuntu24.04-r11
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=percona

## The image

Single container. Percona Server for MySQL 9.7.2-3 (9.7 LTS) compiled from the upstream source tag with CMake and installed in /usr/local/mysql. The image is the whole database server: there is no external database and no sidecar. mysqld runs in the foreground as the non-root mysql user. On the first start with an empty data directory the entrypoint creates the data directory in /var/lib/mysql and sets the root password before the server opens a network port.

## This release

- Docker Scout policy grade at release: **A** (94%), graded 2026-12-24 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - Docker Scout counts 95 packages with copyleft licences (GPL, LGPL, MPL), all of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`mysql`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-12-24; the rebuilt image digest is the published one.
- Base: Ubuntu 24.04.

The current grade, measured again every day, is on https://readystack.dev/products/percona.

Percona is distributed under its upstream licence (GPL-2.0-only); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [9.7.2-3-CE-ubuntu24.04-r11 release](https://github.com/readystack-dev/percona/releases/tag/9.7.2-3-CE-ubuntu24.04-r11): `ReadyStack-percona-9.7.2-3-CE-ubuntu24.04-r11.tar.gz` (1.1 GB), SHA-256 `91d2d5c5fbc2902311b2301e9504669553674029c340be03a7cef09af6e7eef6`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-percona-9.7.2-3-CE-ubuntu24.04-r11.rebuild.json.sigstore ReadyStack-percona-9.7.2-3-CE-ubuntu24.04-r11.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-percona-9.7.2-3-CE-ubuntu24.04-r11.tar.gz
cd 9.7.2-3-CE-ubuntu24.04-r11
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-percona-9.7.2-3-CE-ubuntu24.04-r11.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/percona/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
