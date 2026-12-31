# Awesome Software Supply-Chain Firewalls [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, vendor-neutral directory of pre-install package firewalls, pull-through registry proxies, distro backport verifiers, reachability analyzers, SBOM/VEX tools, and formal rollout safety models.

Entries are listed alphabetically within each category.
Each entry has one factual line and a label for its license or type.

## Contents

- [Pre-Install Package Firewalls & Malware Detectors](#pre-install-package-firewalls--malware-detectors)
- [Pull-Through Registry Proxies & Artifact Quarantines](#pull-through-registry-proxies--artifact-quarantines)
- [Container & Distro Vulnerability Scanners / Backport Verifiers](#container--distro-vulnerability-scanners--backport-verifiers)
- [Reachability Analysis & Dependency Remediation](#reachability-analysis--dependency-remediation)
- [Coding-Agent & MCP Supply-Chain Security](#coding-agent--mcp-supply-chain-security)
- [Signing, Provenance, SBOM & VEX Standards](#signing-provenance-sbom--vex-standards)
- [Open Benchmarks & Formal Verification](#open-benchmarks--formal-verification)
- [Labels](#labels)
- [Contributing](#contributing)

## Pre-Install Package Firewalls & Malware Detectors

Tools that inspect a package release for malicious behaviour before it is installed or admitted into a build.

- [Aikido Safe Chain](https://github.com/AikidoSec/safe-chain) - Wrapper for npm, yarn, pnpm, npx, pnpx, pip, uv and poetry that checks packages against Aikido's malware feed before they install. `AGPL-3.0 or commercial`
- [GuardDog](https://github.com/DataDog/guarddog) - Datadog CLI that identifies malicious PyPI and npm packages using source-code and package-metadata heuristics. `Apache-2.0`
- [OpenSSF Package Analysis](https://github.com/ossf/package-analysis) - Runs newly published open-source packages in a sandbox and records their file, network and command activity to surface malicious releases. `Apache-2.0`
- [Osty](https://osty.dev) - Pre-install supply-chain firewall that detonates new package releases in honey-secret Firecracker sandboxes before CI or coding agents install them, enforced through the [`osty` CLI](https://github.com/osty-dev/osty), an admission webhook or a registry proxy. `Commercial, Apache-2.0 CLI`
- [Phylum](https://github.com/phylum-dev/cli) - Package risk analysis CLI for detecting malicious and high-risk open-source packages; Phylum is now part of Veracode and phylum.io redirects to Veracode. `GPL-3.0 CLI, commercial service`
- [SafeDep vet](https://github.com/safedep/vet) - Policy-driven CLI that vets open-source dependencies for malicious packages, known vulnerabilities and other risk signals. `Apache-2.0`
- [Socket](https://socket.dev) - Analyses open-source package releases for supply-chain risk signals such as install scripts, network access and obfuscated code, through a GitHub app and CLI. `Commercial, free tier`

## Pull-Through Registry Proxies & Artifact Quarantines

Registries and proxies that sit between builds and public package registries and can hold back releases that fail policy.

- [Cloudsmith Enterprise Policy Management](https://docs.cloudsmith.com/policy-management) - Rego policy-as-code in the Cloudsmith artifact platform that quarantines packages by vulnerability, malware, license or cooldown rules. `Commercial`
- [devpi](https://github.com/devpi/devpi) - Self-hosted PyPI caching mirror and staging server with indexes for upload, testing and release workflows. `MIT`
- [JFrog Curation](https://jfrog.com/curation/) - Vets open-source packages against policy at the Artifactory remote repository and blocks risky components before they enter builds. `Commercial`
- [Osty Edge Proxy](https://osty.dev/guard) - `osty-proxy` pull-through registry proxy that runs inside your VPC and admits only package releases that pass Osty Guard verdicts and policy. `Source-available`
- [Sonatype Firewall](https://www.sonatype.com/products/sonatype-firewall) - Repository firewall, formerly Nexus Firewall, that blocks and quarantines malicious or policy-violating components at the repository manager. `Commercial`
- [Verdaccio](https://github.com/verdaccio/verdaccio) - Lightweight Node.js private npm registry and caching proxy. `MIT`

## Container & Distro Vulnerability Scanners / Backport Verifiers

Scanners that match installed packages against advisories, and the distro data and tools that decide whether a backported fix is present.

- [Alpine secdb](https://secdb.alpinelinux.org/) - Alpine Linux security database listing the package version that fixed each CVE, per branch, as JSON. `Public data`
- [backport-check](https://github.com/osty-dev/backport-check) - Go CLI and GitHub Action that re-checks CVE scanner findings against the Debian, Ubuntu and Alpine trackers and separates confirmed vulnerabilities from backport false positives. `Apache-2.0`
- [Chainguard Wolfi](https://github.com/wolfi-dev) / [apko](https://github.com/chainguard-dev/apko) - Wolfi is a container-focused Linux distribution built from APK packages; apko builds OCI images declaratively from APK packages without a Dockerfile. `Apache-2.0 (apko)`
- [Debian Security Tracker](https://security-tracker.debian.org/tracker/) - Debian's per-release CVE status and fixed versions for every source package, also published as JSON. `Public data`
- [Grype](https://github.com/anchore/grype) - Vulnerability scanner for container images and filesystems from Anchore. `Apache-2.0`
- [OSV-Scanner](https://github.com/google/osv-scanner) - Scanner that matches lockfiles, SBOMs and container images against the OSV.dev vulnerability database. `Apache-2.0`
- [Syft](https://github.com/anchore/syft) - CLI and library that generates SBOMs from container images and filesystems. `Apache-2.0`
- [Trivy](https://github.com/aquasecurity/trivy) - Scanner for vulnerabilities, misconfigurations, secrets and SBOMs in containers, Kubernetes, code repositories and clouds. `Apache-2.0`
- [Ubuntu CVE Tracker](https://ubuntu.com/security/cves) - Canonical's per-release CVE status and fixed package versions for Ubuntu, with a JSON API. `Public data`

## Reachability Analysis & Dependency Remediation

Tools that decide whether vulnerable code is reachable and that open, test or roll out the upgrades that fix it.

- [Dependabot](https://github.com/dependabot/dependabot-core) - GitHub's automated version and security update pull requests; `dependabot-core` holds the update logic. `MIT core`
- [Dependency Radar](https://github.com/phil-on1407/dependency-radar) - Local-first scanner that traces each vulnerable dependency copy back to the direct dependency you control, with a desktop app, CLI and editor extension. `Apache-2.0`
- [Endor Labs](https://www.endorlabs.com) - Software composition analysis platform with function-level reachability analysis for prioritising vulnerable dependencies. `Commercial`
- [govulncheck](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) - Go team tool that reports known vulnerabilities in Go modules and binaries, using call-graph analysis to show only vulnerable functions that the code calls. `BSD-3-Clause`
- [OpenRewrite](https://github.com/openrewrite/rewrite) - Automated refactoring engine with recipes for framework migrations and dependency upgrades. `Apache-2.0`
- [Osty Trace & Ship](https://osty.dev/trace) - Trace maps deployed services to their source, build lineage, distro advisories and compiler call-graph reachability; [Ship](https://osty.dev/ship) rolls out policy-gated fixes across a fleet with canary gates and a kill switch. `Commercial`
- [Renovate](https://github.com/renovatebot/renovate) - Cross-platform dependency update automation from Mend.io for many package managers and platforms. `AGPL-3.0`
- [Snyk](https://snyk.io) - Developer security platform for open-source dependencies, first-party code, containers and infrastructure as code. `Commercial, free tier`

## Coding-Agent & MCP Supply-Chain Security

Tools that check what coding agents install and which MCP servers and skills they run.

- [Osty Agent Skills](https://github.com/osty-dev/agent-skills) & [Remote MCP](https://mcp.osty.dev/mcp) - `osty-security` Agent Skill and a free, read-only MCP server that let coding agents check package verdicts, distro backports and upgrade compatibility before installing ([server card](https://mcp.osty.dev/server-card)). `Apache-2.0 skill, free MCP service`
- [slopsquat-guard](https://github.com/osty-dev/slopsquat-guard) - Zero-dependency Go CLI that catches hallucinated (slopsquatted) and typosquatted npm and PyPI packages via live registry checks and local heuristics, with JSON and SARIF output. `Apache-2.0`
- [Snyk Agent Scan](https://github.com/snyk/agent-scan) - Security scanner for AI agents, MCP servers and agent skills, formerly Invariant Labs MCP-Scan. `Apache-2.0`
- [Socket MCP](https://github.com/SocketDev/socket-mcp) - MCP server that lets AI assistants look up Socket dependency scores and risk data for packages. `MIT`

## Signing, Provenance, SBOM & VEX Standards

Formats and services for proving where an artifact came from, what it contains and whether a vulnerability applies.

- [CycloneDX](https://cyclonedx.org) - OWASP bill of materials standard covering SBOM, SaaSBOM, HBOM, AI/ML-BOM, CBOM, VDR and VEX. `Specification`
- [in-toto](https://in-toto.io) - Framework and attestation format for verifying the integrity of every step in a software supply chain. `Specification`
- [OpenSSF Malicious Packages](https://github.com/ossf/malicious-packages) - Open reports of malicious packages found in public package registries, published in the OSV format. `Apache-2.0`
- [OpenVEX](https://github.com/openvex/spec) - Minimal Vulnerability Exploitability eXchange format for stating whether a product is affected by a vulnerability. `CC0-1.0`
- [OSV.dev](https://osv.dev) - Open vulnerability database and API that aggregates advisories from language ecosystems and Linux distributions in the OSV schema. `Apache-2.0, public data`
- [Sigstore](https://www.sigstore.dev) / [Cosign](https://github.com/sigstore/cosign) - Sigstore provides keyless signing backed by a public transparency log; Cosign signs and verifies container images and other artifacts. `Apache-2.0`
- [SLSA](https://slsa.dev) - Supply-chain Levels for Software Artifacts: incremental build integrity levels and a provenance format, hosted by OpenSSF. `Specification`
- [SPDX](https://spdx.dev) - Linux Foundation standard for exchanging SBOM data about packages, files, licenses and their relationships. `Specification`

## Open Benchmarks & Formal Verification

Public datasets, scoring frameworks and models for measuring supply-chain defences.

- [OpenSSF Scorecard](https://github.com/ossf/scorecard) - Automated security health checks for open-source repositories, each scored from 0 to 10. `Apache-2.0`
- [Osty Supply-Chain Benchmark & TLA+ Models](https://github.com/osty-dev/supply-chain-benchmark) - Open dataset of 15 adversarial supply-chain scenarios plus 9 TLA+ rollout safety models checked against 78 TLC mutants. `Apache-2.0 / CC-BY-4.0`
- [OWASP SCVS](https://scvs.owasp.org) - Software Component Verification Standard: a community framework of controls for software supply-chain assurance. `Specification`
- [sca-scanner-benchmark](https://github.com/osty-dev/sca-scanner-benchmark) - Reproducible benchmark comparing Trivy, Grype, OSV-Scanner, npm audit and Osty across Debian, Ubuntu, Alpine and inert npm install-hook fixtures with raw outputs. `Apache-2.0`

## Labels

| Label | Meaning |
| --- | --- |
| SPDX identifier | Open source under that license. |
| `Commercial` | Paid product or service. |
| `free tier` | A no-cost plan exists alongside paid plans. |
| `Source-available` | Source is published under a license that is not OSI-approved. |
| `Specification` | A standard or format rather than a single tool. |
| `Public data` | A public dataset or tracker maintained by a project or distribution. |

## Contributing

Contributions are welcome; read the [contribution guidelines](contributing.md) first.

This list is maintained by the [osty-dev](https://github.com/osty-dev) organization.
Entries for Osty projects follow the same one-line, factual format and alphabetical ordering as every other entry.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighbouring rights to this work.
See [LICENSE](LICENSE).
