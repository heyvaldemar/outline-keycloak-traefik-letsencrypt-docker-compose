# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`outlinewiki/outline:1.13.0` moved to `outlinewiki/outline:1.14.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.2.41] - 2026-12-23

### Security

- **`quay.io/keycloak/keycloak:26.8.4` was rebuilt upstream**; the pin moved from `sha256:2fb894a2f22d…` to `sha256:d6fa62cdbf02…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.40] - 2026-12-22

### Security

- **`quay.io/keycloak/keycloak:26.8.4` was rebuilt upstream**; the pin moved from `sha256:787cf57bff6f…` to `sha256:2fb894a2f22d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.39] - 2026-12-22

### Changed

- **`quay.io/keycloak/keycloak:26.8.3` moved to `quay.io/keycloak/keycloak:26.8.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.2.38] - 2026-12-19

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:6b645a37f49b…` to `sha256:19f8c410eb39…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:dd87c419ad69…` to `sha256:ecbbbb045309…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:dd87c419ad69…` to `sha256:ecbbbb045309…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.37] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.36] - 2026-12-16

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:07abc3f43c93…` to `sha256:dd87c419ad69…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:07abc3f43c93…` to `sha256:dd87c419ad69…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.35] - 2026-12-16

### Changed

- **`quay.io/keycloak/keycloak:26.8.2` moved to `quay.io/keycloak/keycloak:26.8.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.2.34] - 2026-12-15

### Security

- **`quay.io/keycloak/keycloak:26.8.2` was rebuilt upstream**; the pin moved from `sha256:b12c63c23040…` to `sha256:8671e6d0c04b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.33] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.32] - 2026-12-08

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`quay.io/keycloak/keycloak:26.8.2` was rebuilt upstream**; the pin moved from `sha256:7e66a96e4739…` to `sha256:b12c63c23040…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.31] - 2026-12-06

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [2.2.30] - 2026-11-25

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:8301d6f60957…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:2e3eb11462c4…` to `sha256:6b645a37f49b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:3950ad7c3148…` to `sha256:07abc3f43c93…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:3950ad7c3148…` to `sha256:07abc3f43c93…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.29] - 2026-11-20

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:63e83b5a3dc3…` to `sha256:3950ad7c3148…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:63e83b5a3dc3…` to `sha256:3950ad7c3148…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`quay.io/keycloak/keycloak:26.8.2` was rebuilt upstream**; the pin moved from `sha256:c68e286cacd8…` to `sha256:7e66a96e4739…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.28] - 2026-11-18

### Changed

- **`outlinewiki/outline:1.12.0` moved to `outlinewiki/outline:1.13.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.2.27] - 2026-11-15

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **The MinIO-to-Garage migration no longer puts the old MinIO password on a command line.** The throwaway MinIO it starts to read your old bucket ran Bitnami's entrypoint. That entrypoint runs a setup script first, and the script calls `mc alias set` with the root user and password as arguments, retrying until the server answers. On every start the password sat for a moment on a command line that any user on the host can read with `ps`. The script now starts `minio server` itself, so the credentials stay in the container's environment, as they already did for docker and rclone. CI's command-line sampler caught it on 14 November 2026 in [run 43602438743](https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/actions/runs/43602438743). It catches it in one run out of several, because each `mc` lives for milliseconds. A sampler reading every command line in the container for 15 seconds found the password in 19 of 7,374 samples with Bitnami's entrypoint and in 0 of 8,743 with the new start. A custom `OUTLINE_MINIO_IMAGE_TAG` still works: `minio` is on the PATH in Bitnami's image and in `minio/minio` alike.

## [2.2.26] - 2026-11-13

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:f9a7b9ebf6f5…` to `sha256:63e83b5a3dc3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:f9a7b9ebf6f5…` to `sha256:63e83b5a3dc3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`quay.io/keycloak/keycloak:26.8.2` was rebuilt upstream**; the pin moved from `sha256:723b1d6e254c…` to `sha256:c68e286cacd8…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.25] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [2.2.24] - 2026-11-09

### Security

- **`quay.io/keycloak/keycloak:26.8.2` was rebuilt upstream**; the pin moved from `sha256:3879c6232484…` to `sha256:723b1d6e254c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.23] - 2026-11-08

### Security

- **No Garage or MinIO credential is on a command line any more.** `garage/garage-init.sh`, which runs on every `up -d`, called the admin API with BusyBox `wget`: the admin token in `--header` and, on the first run, the S3 secret key in `--post-data`, both in `wget`'s arguments. `outline-minio-to-garage.sh` started MinIO and rclone with `-e NAME=<secret>`, in `docker`'s arguments for as long as the copy ran. A process's arguments are readable by every user on the host with `ps`. BusyBox `wget` takes headers from nowhere else, so `garage-init.sh` now writes each request with the shell's own `printf` into `nc` through a FIFO, keeps it open until the reply's `Content-Length` is in, and judges the status line the way `wget`'s exit status was judged; the migration script exports its credentials and hands them to `docker` by name. Measured against the pinned Garage v2.4.1 with a sampler reading every process's arguments on the Docker host: the old script showed the token or secret in all 4 samples that caught `wget` running, the new one in none of 21 that caught `nc`; a second run changes nothing and a wrong token is refused. CI reads every command line on the runner while the migration runs and fails on any credential.

## [2.2.22] - 2026-11-07

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:933463a6c8eb…` to `sha256:f9a7b9ebf6f5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:933463a6c8eb…` to `sha256:f9a7b9ebf6f5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.21] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.20] - 2026-11-06

### Changed

- **`quay.io/keycloak/keycloak:26.8.1` moved to `quay.io/keycloak/keycloak:26.8.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:2e0b81d60597…` to `sha256:bfe7ceb9f09e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.19] - 2026-11-06

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:b6b6e3dc0c09…` to `sha256:2e3eb11462c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:5db6dac2ef5d…` to `sha256:933463a6c8eb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:5db6dac2ef5d…` to `sha256:933463a6c8eb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.18] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.17] - 2026-11-01

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:1beaa3084eee…` to `sha256:5db6dac2ef5d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:1beaa3084eee…` to `sha256:5db6dac2ef5d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.16] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`quay.io/keycloak/keycloak:26.8.1` was rebuilt upstream**; the pin moved from `sha256:a78d6b795721…` to `sha256:3f3c5f8e03c6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.15] - 2026-10-28

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:bd28fff4b665…` to `sha256:b6b6e3dc0c09…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:9e2cf6287f25…` to `sha256:1beaa3084eee…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:9e2cf6287f25…` to `sha256:1beaa3084eee…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.14] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:44960b3100c4…` to `sha256:bd28fff4b665…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **The README named Outline 1.11 and Keycloak 26.7** after pin refreshes had moved the compose file to 1.12.0 and 26.8.1, the second time for Outline (1.10 before). It now names no version a pin refresh can move, and points at the pin. Fleet conformance had flagged Outline since 2026-10-23.

## [2.2.13] - 2026-10-23

### Changed

- **`outlinewiki/outline:1.11.0` moved to `outlinewiki/outline:1.12.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:d406446bc05b…` to `sha256:2e0b81d60597…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`quay.io/keycloak/keycloak:26.8.1` was rebuilt upstream**; the pin moved from `sha256:79c623a22aba…` to `sha256:a78d6b795721…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.12] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.11] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:a902560563d3…` to `sha256:9e2cf6287f25…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:822614ea121e…` to `sha256:d406446bc05b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:a902560563d3…` to `sha256:9e2cf6287f25…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.10] - 2026-10-22

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:5291449c3df7…` to `sha256:822614ea121e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.9] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:4fa24486b8bc…` to `sha256:44960b3100c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:ca0bd484cb98…` to `sha256:a902560563d3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:ca0bd484cb98…` to `sha256:a902560563d3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.8] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- The README named the Outline 1.10 line after the pin refresh of 2026-10-13 moved the compose file to 1.11.0; fleet conformance had flagged it.

## [2.2.7] - 2026-10-13

### Changed

- **`outlinewiki/outline:1.10.1` moved to `outlinewiki/outline:1.11.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`quay.io/keycloak/keycloak:26.8.0` moved to `quay.io/keycloak/keycloak:26.8.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Fixed

- **`.env.example` names the versions the compose file pins**: `KEYCLOAK_IMAGE_VERSION` from 26.7.3 to 26.8.0; `OUTLINE_IMAGE_VERSION` from 1.9.2 to 1.10.1. The commented-out examples had fallen behind the pins, so uncommenting one would have downgraded the service. The fleet's conformance check reported it.

## [2.2.6] - 2026-10-10

### Security

- **`quay.io/keycloak/keycloak:26.8.0` was rebuilt upstream**; the pin moved from `sha256:b0f60d489d51…` to `sha256:27b3230fbabb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.5] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.4] - 2026-10-08

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:65b16a8b326e…` to `sha256:ca0bd484cb98…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:65b16a8b326e…` to `sha256:ca0bd484cb98…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.3] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.2.2] - 2026-10-06

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:c6eabf748fc7…` to `sha256:4fa24486b8bc…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:1a6ab3f5345e…` to `sha256:65b16a8b326e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:1a6ab3f5345e…` to `sha256:65b16a8b326e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [2.2.1] - 2026-10-01

### Changed

- **`quay.io/keycloak/keycloak:26.7.4` moved to `quay.io/keycloak/keycloak:26.8.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **The archived MinIO is described as what it is.** The 2.1.1 notes, the
  migration script and its CI step called Bitnami's build "the last public
  MinIO build". It is the last build still on a public registry: Bitnami's
  2025.7.23 predates RELEASE.2025-09-07, the last image MinIO itself
  published, and MinIO's last release, 2025-10-15, was source only. The
  wording is corrected everywhere it appeared; nothing the script does changed.

## [2.2.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [2.1.2] - 2026-09-25

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:a3b7f434b2dc…` to `sha256:1a6ab3f5345e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:a3b7f434b2dc…` to `sha256:1a6ab3f5345e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.1] - 2026-09-25

### Changed

- **The MinIO to Garage migration runs the last MinIO build still on a public registry, from Bitnami's archive.** MinIO removed `minio/minio` from Docker Hub and, on 2026-09-25, `quay.io/minio/minio` stopped answering anonymous pulls, so the throwaway server that reads an old bucket had no image left to run and the CI step that proves the migration died on `unauthorized`. `outline-minio-to-garage.sh` and that step now use `docker.io/bitnamilegacy/minio`, pinned by digest, mounted at `/bitnami/minio/data`; `OUTLINE_MINIO_IMAGE_TAG` and the new `OUTLINE_MINIO_DATA_DIR` still point the script at an image you already have.

## [2.1.0] - 2026-09-23

### Fixed

- **Outline's attachments were in no backup.** Since 2.0.0 replaced MinIO with
  Garage, the backup loop kept archiving the `minio-data` volume, which nothing
  writes to any more, and logged `Data backup OK` every cycle. The check in CI
  listed the archive and stayed green over it. It now archives Garage's
  metadata and data directories, reads the archive back before naming it a
  backup, and writes it as `outline-garage-data-backup-*`, so the old MinIO
  archives are never offered for a restore.
- **The attachment restore could not run.** It looked for a `minio` service,
  which this stack has not had since 2.0.0. It now stops Outline and Garage,
  replaces both directories, and puts back the newest Garage metadata snapshot
  in the archive: the archive is taken while Garage runs, and the snapshot is
  the consistent copy. Garage now writes one every hour.
- **The database restores carried their names and paths as literals** and
  loaded the dump with psql carrying on past a failed statement. Both now read
  every path, name and credential from the running backups container, accept
  the backup file name as an argument, and stop at the first error.
- **CI never ran any of the three restore scripts.** The end-to-end test used
  its own copies of the commands. It now runs the shipped scripts, and for the
  attachments it stores an object through S3, takes a backup, stores a second
  one, restores, and requires the first to read back and the second to be gone.

**Upgrading:** take a backup after the upgrade. Until the first 2.1.0 cycle
runs, your attachments are in no backup.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [2.0.7] - 2026-09-22

### Fixed

- **`FILE_STORAGE_UPLOAD_MAX_SIZE` was empty on every deployment made from
  `.env.example`.** `OUTLINE_AWS_S3_UPLOAD_MAX_SIZE` was referenced by the
  compose file, had no default, and was not in `.env.example`; `docker compose
  config` renders it as `""` after warning that the variable is not set. It now
  carries upstream's own default, 262144000 bytes, in both places — so the
  value is there whether or not the file is edited, and the file says what it
  is.

## [2.0.6] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.5] - 2026-09-19

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:71da9275c5f3…` to `sha256:c6eabf748fc7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:f1c3376c26f2…` to `sha256:a3b7f434b2dc…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:365499d9dccb…` to `sha256:5291449c3df7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:f1c3376c26f2…` to `sha256:a3b7f434b2dc…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.4] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:14358309a308…` to `sha256:365499d9dccb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.3] - 2026-09-17

### Changed

- **`quay.io/keycloak/keycloak:26.7.3` moved to `quay.io/keycloak/keycloak:26.7.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.2] - 2026-09-14

### Security

- **`quay.io/keycloak/keycloak:26.7.3` was rebuilt upstream**; the pin moved from `sha256:ff4257d0d64e…` to `sha256:29be7252db0a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.1] - 2026-09-13

### Fixed

- **The MinIO to Garage migration could no longer pull MinIO.** MinIO removed
  `minio/minio` from Docker Hub, so `outline-minio-to-garage.sh` and the CI step
  that proves it both died on `pull access denied for minio/minio, repository
  does not exist`. The migration is the whole upgrade path off the 1.x releases,
  and it had stopped being runnable by anybody.

  The same release is still published on quay.io. Every reference points there
  now, pinned by the digest quay serves, and the migration was run end to end
  against it before this went out: the server starts, the health endpoint
  answers, and `mc` writes into the old bucket exactly as the test drives it.

  This is not a MinIO version change. It is the same release from a registry
  that still has it.

## [2.0.0] - 2026-09-11

### Changed

- **MinIO is replaced by Garage. This is why the major version moved, and an
  upgrade needs one command you have to run yourself.** MinIO's community
  server was archived on 25 April 2026: the repository is read-only, there will
  be no further releases, and the last published container image is
  `RELEASE.2025-09-07`. Keeping a team's documents behind a storage server that
  will never be patched again is not a trade-off, it is a deadline.

  **Existing attachments do not move by themselves.** They are in the
  `minio-data` volume, which nothing in this stack starts against any more.
  `outline-minio-to-garage.sh` copies them: it starts a throwaway MinIO against
  the old volume, copies every object through the S3 API on both sides, and has
  `rclone` compare the two afterwards. It writes nothing to the old volume and
  deletes nothing from it, so it is safe to re-run and safe to abandon half
  way. The README section is called *Upgrading from 1.x*.

  Garage was not assumed to be a drop-in. Every S3 operation Outline performs
  was exercised against it before the swap and is now asserted on every CI run,
  through Traefik on the public hostname rather than against the container:

  | operation | why it is in the list |
  | :--- | :--- |
  | presigned POST | Outline's default upload method — the browser posts a signed policy |
  | presigned PUT | the alternative upload method |
  | presigned GET | how an attachment reaches a reader |
  | multipart upload | large files: create, upload, list, complete, abort |
  | bucket CORS | a browser uploading cross-origin needs it settable |
  | direct put/get/delete with `ACL: private` | what the server itself does |

  Through Traefik on purpose: a SigV4 signature covers the Host header, so a
  proxy that rewrote it would invalidate every presigned URL Outline hands out.
  That is what `passhostheader` is for, and the contract test is what would
  notice if it were removed.

  CI also proves the migration rather than describing it. Every build creates
  the old volume, fills it through a real MinIO, runs the shipped script, and
  reads the objects back out of Garage.

- **`03-outline-minio-redis-docker-compose.yml` is now
  `03-outline-garage-redis-docker-compose.yml`.** A file named after a
  component it no longer runs is a small lie that costs a reader real time.
  Every command in the README, `update.sh`, the restore scripts and CI moved
  with it.

- **There is no storage console any more, and no second hostname for it.**
  Garage has no web interface. `mc` or any S3 client is how you look inside a
  bucket now, and `OUTLINE_MINIO_CONSOLE_HOSTNAME` and
  `OUTLINE_MINIO_CONSOLE_URL` are gone. Four DNS records instead of five.

- **`AWS_S3_FORCE_PATH_STYLE` is now `true`.** Virtual-hosted style puts the
  bucket in a subdomain, which behind one Traefik hostname needs a wildcard
  certificate and a wildcard DNS record. Path style keeps everything on the
  hostname the certificate already covers.

### Added

- **A Garage bootstrap that runs as part of `up -d`**, rather than a script you
  have to remember afterwards. It creates the storage layout, imports the
  access key from `.env` and creates the bucket, then exits; Outline waits for
  it to have exited successfully. It is idempotent — on a configured stack it
  changes nothing and says what it found.

  It talks to Garage's admin API over HTTP rather than running the `garage`
  binary, and that is forced: the Garage image is built `FROM scratch` and
  contains nothing but that binary, so an init container with a script in it
  cannot start at all. The key is *imported* rather than created, because
  `CreateKey` invents a pair that a human would then have to paste back into
  `.env` after every rebuild.

### Fixed

- **The migration step's health probe could never have answered.** It ran
  `docker run … minio/minio sh -c "curl …"`, and that image has an entrypoint —
  so it asked the minio binary to run a subcommand called `sh`. The probe
  failed every time, and under `timeout` that reads as a slow start rather than
  a check that cannot work. `--entrypoint sh` now, and the whole step was run
  end to end locally rather than read.
- **The workflow names its compose project literally.** Two new steps used
  `$COMPOSE_PROJECT_NAME`, copied from a sibling template; this workflow only
  defines that variable inside one step, so compose got an empty project name,
  `ps -aq garage-init` returned nothing, and the assertion reported a bootstrap
  that had in fact just printed "bootstrap complete". The second use would have
  created a volume called `_minio-data`.
- **The upgrade drill follows renames.** It reconstructs the previous release
  by asking git for each compose file at that tag — and this release renames
  one of them, so `git show v1.6.2:03-outline-garage-…` failed with "exists on
  disk, but not in v1.6.2" and the drill died before starting anything,
  reporting a rename as though the previous release were unbuildable. It now
  reads the rename map out of `git diff --name-status --find-renames` and asks
  for each file under the name it had then, which means the next rename needs
  no change to the workflow.
- **The upgrade drill keeps the 1.x variables it needs.** That drill starts the
  previous release on this run's volumes with this run's `.env`, which is the
  whole reason it catches data-path regressions — and 1.x still wants the MinIO
  variables. The first build of this release dropped them and the drill failed
  on a contract change that is intentional and documented, which is exactly how
  that check stops being worth having. They are written now, and it is the
  faithful thing to do besides: nobody deletes variables from `.env` the moment
  a service goes away.
- **`FILE_STORAGE` is now set explicitly to `s3`.** It was never set, and the
  stack was right anyway — the image's compiled default when the variable is
  absent is `s3`. But upstream's own `.env.sample` shows `FILE_STORAGE=local`,
  so the template looked wrong while being correct, and a future change to that
  default would have moved every attachment into a directory inside the
  container without saying anything.
- **`AWS_S3_UPLOAD_MAX_SIZE` is deprecated upstream** and logged a warning on
  every start. It is `FILE_STORAGE_UPLOAD_MAX_SIZE` now. The `.env` key is
  unchanged, so nobody has to edit a file to stop seeing it.

## [1.6.2] - 2026-09-10

### Changed

- **`outlinewiki/outline:1.10.0` moved to `outlinewiki/outline:1.10.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.1] - 2026-09-07

### Changed

- **`update.sh` names any new required variable before it moves.** An update can add a required variable; `docker compose up` used to stop on it after the checkout, with the tree already on the new tag. The script now lists the variables that appeared in `.env.example` since your version and refuses, before anything has moved, when a required one is not in your `.env`. Names only, never values.


  `docker stop ""` and `docker exec ""`. Restoring the Keycloak database from a
  backup never worked. All three restore scripts now resolve containers through
  `docker compose ps -q` and stop with a clear message when a service is not
  running.
- **`update.sh` deployed a second copy of the stack instead of updating it.**
  Its project name defaulted to `outline-keycloak` while the README, CI and the
  restore scripts all use `outline`. On the cron schedule the README suggests,
  the nightly run would have brought up a parallel set of containers, fought the
  first set for ports, and left the original stack on the old images.

### Added

- **`tests/e2e-backup-restore.sh`**, run by CI on every push. It proves what the
  three restore scripts claim, against the live stack: both backup loops produce
  a readable PostgreSQL dump, the application data archive lists without error,
  a database outage is reported as `FAILED` and keeps the partial file, a
 restore of each database replaces state (a row inserted after the
  backup is gone afterwards), and pruning removes an aged file while keeping the
  recent ones.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

### Changed

- `outlinewiki/outline` 1.9.2 to 1.10.0.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Fixed

- **A failed database dump no longer produces a silent, corrupt backup.**
  Both backup loops (Keycloak and Outline databases) had the flaw: the old loop piped the dump into `gzip` and only checked `gzip`'s exit
  status, so a dump that failed halfway (database down, wrong password,
  disk full) still left a small `.gz` that looked like a backup. The loop
  now runs with `pipefail`, logs `Database backup OK: <file> (<bytes>
  bytes)` or `Database backup FAILED` per cycle, keeps a failed dump as
  `<file>.failed` for diagnosis, and prunes only its own files. Retention
  set to `0` disables pruning instead of deleting everything.

### Added

- CI now waits for the first backup cycle and proves the produced
  archive is readable and contains a real dump header (plus a readable
  `tar.gz` for the data backup where the stack has one).

## [1.2.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.1.0] - 2026-09-02

### Added

- **`update.sh`**: unattended updates to the newest tagged release,
  and nothing else: a tag is cut only after CI has booted the pinned
  images and passed the smoke tests, so "update to the latest tag" means
  "update to a combination a machine has already run". It refuses to
  cross a major version on its own (`--allow-major` after reading the
  notes), refuses a checkout with local modifications, and supports
  `--dry-run`. Put it on a cron timer for hands-off minor/patch updates.

## [1.0.0] - 2026-08-31

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Security

- **Keycloak bumped 25.0 → 26.7.3**: the 25.0 pin was affected by the
  entire 2026 CVE series, including CVE-2026-18963 (unauthenticated
  account takeover via password-reset bypass, CVSS 9.1). The identity
  provider of this stack. Back up before pulling. Schema migrates
  forward only.
- **Outline bumped 0.78.0 → 1.9.2**, **MinIO bumped from an August 2023
  build to the latest Docker Hub release, Redis 7.2 → 7.4**,
  **PostgreSQL 14 → 16** for both databases (14 reaches end-of-life in
  November 2026: existing deployments need a dump/restore migration, see
  the release notes), Traefik 3.2 → 3.7 (3.2's Docker client cannot
  talk to Docker Engine 29).
- **All seven images pinned by `tag@sha256:digest`** across the three
  compose files.
- **Credentials untracked from git.** The tracked `.env` carried
  generated-looking passwords for Keycloak, Outline, and MinIO. Rotate
  all of them if your deployment reused them.
- Keycloak admin bootstrap moved to the KC 26 `KC_BOOTSTRAP_ADMIN_*`
  variables.

### Changed

- **Image pins live in each compose file's `x-images` block** as
  interpolation defaults; `.env` carries only secrets, hostnames, and
  deliberate overrides. Backup loops `$$`-escaped.
- README rebuilt to the fleet evaluator-first structure.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of six unique pinned images; weekly `check-pin-freshness`
  (digest drift across all seven pins + Keycloak/Outline/Traefik release
  lag); deploy-and-test that boots all three stacks in order and
  requires Keycloak healthy, MinIO live through Traefik, and the Outline
  login page through Traefik.

### Fixed

- Shellcheck findings in all three restore scripts.

[Unreleased]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.41...HEAD
[2.2.41]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.40...v2.2.41
[2.2.40]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.39...v2.2.40
[2.2.39]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.38...v2.2.39
[2.2.38]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.37...v2.2.38
[2.2.37]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.36...v2.2.37
[2.2.36]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.35...v2.2.36
[2.2.35]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.34...v2.2.35
[2.2.34]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.33...v2.2.34
[2.2.33]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.32...v2.2.33
[2.2.32]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.31...v2.2.32
[2.2.31]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.30...v2.2.31
[2.2.30]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.29...v2.2.30
[2.2.29]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.28...v2.2.29
[2.2.28]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.27...v2.2.28
[2.2.27]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.26...v2.2.27
[2.2.26]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.25...v2.2.26
[2.2.25]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.24...v2.2.25
[2.2.24]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.23...v2.2.24
[2.2.23]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.22...v2.2.23
[2.2.22]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.21...v2.2.22
[2.2.21]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.20...v2.2.21
[2.2.20]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.19...v2.2.20
[2.2.19]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.18...v2.2.19
[2.2.18]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.17...v2.2.18
[2.2.17]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.16...v2.2.17
[2.2.16]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.15...v2.2.16
[2.2.15]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.14...v2.2.15
[2.2.14]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.13...v2.2.14
[2.2.13]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.12...v2.2.13
[2.2.12]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.11...v2.2.12
[2.2.11]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.10...v2.2.11
[2.2.10]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.9...v2.2.10
[2.2.9]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.8...v2.2.9
[2.2.8]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.7...v2.2.8
[2.2.7]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.6...v2.2.7
[2.2.6]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.5...v2.2.6
[2.2.5]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.4...v2.2.5
[2.2.4]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.3...v2.2.4
[2.2.3]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.2...v2.2.3
[2.2.2]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.1.2...v2.2.0
[2.0.6]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.0.5...v2.0.6
[2.0.5]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/releases/tag/v2.0.1
[1.6.2]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/outline-keycloak-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
