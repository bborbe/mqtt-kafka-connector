# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/argument/v2 to v2.13.16, github.com/bborbe/errors to v1.7.5, github.com/bborbe/http to v1.29.4, github.com/bborbe/run to v1.13.4, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v1.3.5

- chore: update go module dependencies

## v1.3.4

- chore: update Go to 1.27.5 and github.com/bborbe/argument/v2 to v2.13.14, github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.0, github.com/bborbe/run to v1.13.1, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v1.3.3

- chore: update github.com/IBM/sarama to v1.62.0, github.com/bborbe/argument/v2 to v2.13.13, github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.2, github.com/bborbe/run to v1.13.0, github.com/eclipse/paho.mqtt.golang to v1.5.2, github.com/onsi/ginkgo/v2 to v2.35.0

## v1.3.2

- chore: remove stale vulnerability ignore IDs that no longer apply (govulncheck, trivy)

## v1.3.1

- fix: bump github.com/gorilla/websocket to v1.5.4-0.20240701034025-d67f41855da4 to clear GO-2026-6278 (weak PRNG for the WebSocket mask key)

## v1.3.0

- feat: add a `check-task-link` gate that fails a PR whose body carries no `Task: <task_identifier>` line, and install a pinned, checksum-verified Trivy release so `test` stops failing on the retired keyring helper

## v1.2.53

- chore: update Go to 1.27.4 and github.com/bborbe/argument/v2 to v2.13.11, github.com/bborbe/errors to v1.6.7, github.com/bborbe/http to v1.26.34, github.com/bborbe/run to v1.11.12

## v1.2.52

- chore: update github.com/bborbe/http to v1.26.33, github.com/bborbe/run to v1.11.10, github.com/onsi/ginkgo/v2 to v2.34.0

## v1.2.51

- chore: restate the do-not-merge contract in the gate workflow

## v1.2.50

- chore: update github.com/bborbe/argument/v2 to v2.13.9, github.com/bborbe/errors to v1.6.6

## v1.2.49

- chore: update github.com/bborbe/run to v1.11.9

## v1.2.48

- chore: update go module dependencies

## v1.2.47

- chore: update go module dependencies

## v1.2.46

- chore: update go module dependencies

## v1.2.45

- chore: update github.com/bborbe/run to v1.11.8

## v1.2.44

- chore: update go module dependencies

## v1.2.43

- chore: update go module dependencies

## v1.2.42

- chore: update github.com/bborbe/run to v1.11.7

## v1.2.41

- chore: update github.com/bborbe/http to v1.26.32

## v1.2.40

- chore: update github.com/bborbe/argument/v2 to v2.13.8, github.com/bborbe/errors to v1.6.5, github.com/bborbe/http to v1.26.31, github.com/bborbe/run to v1.11.5

## v1.2.39

- chore: update Go to 1.27.3

## v1.2.38

- chore: update github.com/bborbe/argument/v2 to v2.13.6, github.com/bborbe/errors to v1.6.3, github.com/bborbe/http to v1.26.30, github.com/bborbe/run to v1.11.2, github.com/onsi/ginkgo/v2 to v2.33.1

## v1.2.37

- fix: bump `osv-scanner` to v2.6.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. Where `golang.org/x/net` is older than v0.60.0 it is raised to v0.60.0, clearing `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.
## v1.2.36

- chore: update Go to 1.27.2 and github.com/IBM/sarama to v1.61.1, github.com/bborbe/argument/v2 to v2.13.3, github.com/bborbe/run to v1.11.0, github.com/onsi/ginkgo/v2 to v2.33.0, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0

## v1.2.35

- chore: update Go to 1.27.1 and github.com/bborbe/errors to v1.6.1, github.com/bborbe/http to v1.26.26

## v1.2.34

- chore: update go module dependencies

## v1.2.33

- chore: update github.com/bborbe/argument/v2 to v2.13.2, github.com/bborbe/run to v1.10.2

## v1.2.32

- chore: update go module dependencies

## v1.2.31

- chore: update go module dependencies

## v1.2.30

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs
- chore: add do-not-merge label gate workflow
- chore: update go to 1.27.0 and bump dependencies (sarama, argument, errors, http, run, gomega, sentry, etc.)

## v1.2.29

- chore: Run gofmt -w last in the `format` target so golines wrapping is normalized before the gofmt lint check
- chore: Pin golangci-lint v2.13.1 and errcheck v1.20.0 for Go 1.27 toolchain compatibility

## v1.2.28

- chore: update bborbe module dependencies — `http` v1.26.20 -> v1.26.21, `run` v1.9.34 -> v1.9.35, plus transitive `collection` v1.20.21, `kv` v1.21.10, `math` v1.3.19, `parse` v1.10.20, `time` v1.27.9

## v1.2.27

- chore: update Go to 1.26.6 and update dependencies

## v1.2.26

- fix(deps): update golang.org/x/mod to v0.40.0 (GO-2026-6179, GO-2026-6180), update all dependencies

## v1.2.25

- chore: delete tools.go and remove tool-only dependencies from go.mod (473 -> 74 lines)
- docs: add a License section to the README

## v1.2.24

- fix(deps): bump go-git/go-git/v5 to v5.19.2 (GHSA-hc8v-wwc9-vgxm, GHSA-qgq7-7hm3-q39j)

## v1.2.23

- fix(deps): bump github.com/klauspost/compress to v1.18.7 (GO-2026-5841, OOB read in /s2) and google.golang.org/grpc to v1.82.1 (GHSA-hrxh-6v49-42gf, xDS RBAC + HTTP/2)

## v1.2.22

- fix(deps): bump x/text v0.39.0 (CVE-2026-56852) + Go 1.26.5 (GO-2026-5856); suppress unreachable/unfixable transitive CVEs (containerd, x/crypto/openpgp)

## v1.2.21

- security: bump github.com/containerd/containerd to v1.7.32 (CVE-2026-46680, GHSA-fqw6-gf59-qr4w)

## v1.2.20

- security: bump github.com/go-git/go-git/v5 to v5.19.1 (CVE-2026-45570, CVE-2026-45571)

## v1.2.19

- security: suppress docker/docker CVE-2026-41567 / GHSA-x86f-5xw2-fm2r, CVE-2026-42306, CVE-2026-41568, GHSA-rg2x-37c3-w2rh, GHSA-vp62-88p7-qqf5 in .trivyignore/.osv-scanner.toml (no upstream fix; docker/docker module path unpatched, latest is v28.5.2)

## v1.2.18

- security: bump github.com/go-git/go-git/v5 to v5.19.0 (CVE-2026-45022)
- security: bump Go to 1.26.3 (stdlib CVEs)
- chore: remove stale unused ignore entries from .osv-scanner.toml (GO-2026-4923, GHSA-6jwv-w5xf-7j27, GO-2022-0470, GO-2026-4772, GO-2026-4771, GHSA-xmrv-pmrh-hhx2)
- security: docker/docker advisories GHSA-pxq6-2prw-chj9, GHSA-x744-4wpc-v9h2 remain suppressed in .trivyignore/.osv-scanner.toml (no upstream fix; latest is v28.5.2, advisory wants >= v29.3.1)

## v1.2.17

- chore: Update indirect dependencies (otel v1.43.0, grpc v1.81.0, google APIs, modernc.org/sqlite v1.50.0, mvdan.cc/gofumpt v0.10.0, and others)
- chore: github.com/docker/docker remains at v28.5.2+incompatible (v29.3.1 not yet published to Go module registry)
- chore: github.com/go-git/go-git/v5 verified at v5.18.0 (CVE-2026-41506 fix confirmed)

## v1.2.16

- Update IBM/sarama to v1.48.0
- Update bborbe/argument, run, collection, parse, time, validation
- Update securego/gosec to v2.26.1
- Update golang.org/x/vuln to v1.3.0
- Update anthropic-sdk-go and other indirect deps

## v1.2.15

- Update bborbe/* dependencies (argument, errors, http, run, collection, log, math, parse, sentry, time, validation)
- Update golang.org/x/* packages (crypto, mod, net, sys, telemetry, term, text, tools, vuln)
- Update getsentry/sentry-go to v0.45.0 and go-git/go-git to v5.18.0
- Add dark-factory env vars and cache mounts for Go build cache

## v1.2.14

- Bump Go 1.26.1 → 1.26.2
- Update bborbe dependencies (argument, errors, http, run)
- Update counterfeiter v6.12.1 → v6.12.2
- Add OSV/Trivy ignores for known unfixable vulnerabilities

## v1.2.13

- Fix golangci-lint compilation by pinning go-header to v0.5.0

## v1.2.12

- Update dependencies to fix security vulnerabilities (go-git/v5 v5.17.2, buildkit v0.29.0)

## v1.2.11

- Update go-git/go-git to v5.17.1 (fix security vulnerabilities)

## v1.2.10

- Bump bborbe/http to v1.26.8 and bborbe/run to v1.9.12
- Update multiple indirect dependencies (otel, prometheus, google APIs, moby)
- Add opencontainers/runtime-spec replace directive
- Enable --allow-parallel-runners for golangci-lint

## v1.2.9

- Pin runtime-spec to v1.2.1 to fix containerd v1.7.30 compile error in CI

## v1.2.8

- Update dependencies to fix containerd v1.7.30 compile error in osv-scanner
- Upgrade osv-scanner v2.3.5, golangci-lint v2.11.4, go-modtool v0.7.1
- Upgrade bborbe libs (argument v2.12.12, errors v1.5.8, http v1.26.7, run v1.9.11)

## v1.2.7

- remove vendored containerd patches directory and local replace directive
- standardize Makefile: multiline trivy, add .PHONY declarations

## v1.2.6

- chore: Verify project health — all tests pass, linting succeeds, and precommit checks are clean

## v1.2.5

- fix: Add local patch for containerd v1.7.30 to fix LinuxPids.Limit type incompatibility with opencontainers/runtime-spec v1.3.0
- chore: Update Makefile to exclude patches/ directory from format, addlicense, osv-scanner, and trivy scans

## v1.2.4

- upgrade golangci-lint from v1 to v2
- add trivy ghcr.io db-repository
- update bborbe deps (argument, errors, http, run)

## v1.2.3

- Update go to 1.26.1
- Bump bborbe/argument, errors, run to latest patch versions
- Update golang.org/x/oauth2, sync, sys, crypto dependencies
- Upgrade grpc v1.79.3, otel v1.39.0, osv-scanner v2.3.4
- Remove large exclude/replace blocks and cleanup go.mod

## v1.2.2

- Fix gosec G118: use signal.NotifyContext instead of manual context cancellation
- Update docker/cli to v29.2.0 (GHSA-p436-gjf2-799p)
- Update dependencies to latest versions

## v1.2.1

- Add GitHub Actions CI workflow

## v1.2.0
- Modernize build tooling and linting infrastructure
- Replace deprecated golint with golangci-lint
- Add comprehensive security scanning (gosec, osv-scanner, trivy)
- Add code formatting tools (golines, go-modtool)
- Migrate to github.com/bborbe/http for server with secure defaults
- Update to github.com/bborbe/argument/v2 with context support
- Update to github.com/bborbe/errors with context support
- Remove vendor directory from git tracking
- Add .gitignore for vendor directory
- Update Makefile to use -mod=mod instead of -mod=vendor

## v1.1.9
- Update dependencies to latest versions
- Update bborbe/run and bborbe/errors libraries
- Update Kafka client (IBM/sarama)
- Update Ginkgo and Gomega testing frameworks
- Remove deprecated dependencies (raven-go, automaxprocs, certifi)

## v1.1.8

- go mod update

## v1.1.7

- go mod update

## v1.1.6

- go mod update

## v1.1.5

- go mod update

## v1.1.4

- go mod update

## v1.1.3

- go mod update

## v1.1.2

- go mod update

## v1.1.1

- add vulncheck
- go mod update

## v1.1.0

- go mod update

## v1.0.0

- Initial version
