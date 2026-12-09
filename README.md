# Awesome-Software-Composition-Analysis-SCA

# Top Software Composition Analysis (SCA) Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Open-Source Dependency Scanning, SBOM Generation (CycloneDX/SPDX), License Compliance, Supply Chain Security & Automated Dependency Updates*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Software Composition Analysis (SCA)**. These tools inspect application manifests, lockfiles, containers, and binaries to identify third-party open-source dependencies, detect known vulnerabilities (CVEs/OSV), enforce open-source license compliance, generate Software Bills of Materials (SBOMs), and defend against software supply chain attacks.

**Examples** include Datadog Software Composition Analysis (SCA), Snyk, Mend.io, Sonatype Nexus, Black Duck, Socket.dev, Endor Labs, Aikido Security, FOSSA, and GitHub Dependabot (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for CLI/CI vulnerability scanners, SBOM generators and vulnerability trackers, license compliance checkers, supply chain anomaly/malware detectors, and automated dependency update bots — ideal for AppSec engineers, DevSecOps teams, open-source maintainers, and platform architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Software Composition Analysis (SCA)](https://datadoghq.com)**  
  Cloud-native application security solution identifying vulnerable open-source libraries across CI/CD pipelines and live production workloads with runtime reachability context.

- **[Snyk Open Source](https://snyk.io)**  
  Developer-first SCA platform scanning code repositories, containers, and CLI builds for transitive dependency vulnerabilities, license issues, and automated fix PRs.

- **[Mend.io (formerly WhiteSource)](https://mend.io)**  
  Enterprise application security platform offering automated open-source vulnerability detection, reachability analysis, license governance, and malicious package blocking.

- **[Sonatype Lifecycle & Nexus Repository](https://sonatype.com)**  
  Software supply chain management platform combining artifact repository firewalling, open-source component intelligence, and continuous SBOM monitoring.

- **[Black Duck (by Black Duck Software)](https://blackduck.com)**  
  Enterprise SCA suite specializing in deep binary/snippet scanning, open-source license risk management, and comprehensive SBOM governance.

- **[Socket (Socket.dev)](https://socket.dev)**  
  Supply chain security platform detecting zero-day malicious packages, typosquatting, install scripts, and risky behavioral changes in npm, PyPI, Go, and Cargo dependencies.

- **[Endor Labs](https://endorlabs.com)**  
  Dependency lifecycle management platform utilizing call-graph function-level reachability analysis to eliminate false-positive CVE alerts and prioritize upgrades.

- **[Aikido Security](https://aikido.dev)**  
  All-in-one developer security platform uniting SCA dependency scanning, license checks, container scanning, SAST, and noise-reduced triage.

- **[FOSSA](https://fossa.com)**  
  Enterprise open-source license compliance, vulnerability management, and SBOM sharing platform built for legal and engineering teams.

- **[GitHub Dependabot (GitHub Advanced Security)](https://github.com)**  
  Native GitHub dependency graph, security advisory alerting, and automated pull-request version update service across dozens of package ecosystems.

## Open-Source GitHub Projects

- **[OWASP Dependency-Check](https://github.com)**  
  Established open-source SCA tool that identifies project dependencies and checks whether there are any known, publicly disclosed vulnerabilities (NVD/OSS Index).

- **[OWASP Dependency-Track](https://github.com)**  
  Intelligent open-source Component Analysis platform that ingests CycloneDX/SPDX SBOMs to continuously monitor software portfolios for vulnerabilities and license risks.

- **[Trivy (Aqua Security)](https://github.com)**  
  Fast, comprehensive open-source security scanner detecting vulnerabilities, license issues, and generating SBOMs across lockfiles, containers, binaries, and Git repos.

- **[Grype (Anchore)](https://github.com)**  
  Open-source vulnerability scanner for container images and filesystems designed to pair seamlessly with Syft SBOMs for rapid CVE matching.

- **[Syft (Anchore)](https://github.com)**  
  CLI tool and Go library for generating accurate, detailed Software Bills of Materials (SBOMs) in CycloneDX, SPDX, and Syft JSON formats from containers and source trees.

- **[OSV-Scanner (Google)](https://github.com)**  
  Official open-source vulnerability scanner powered by the distributed Open Source Vulnerabilities (OSV.dev) database with commit-level precision for C/C++ and ecosystems.

- **[cdxgen (OWASP CycloneDX Generator)](https://github.com)**  
  Universal open-source polyglot SBOM, Cryptography Bill of Materials (CBOM), and SaaSBOM generator supporting 30+ languages and package managers.

- **[ORT (OSS Review Toolkit)](https://github.com)**  
  Enterprise-grade open-source suite automating dependency resolution, source-code license scanning, policy enforcement, and notice-file generation.

- **[ScanCode Toolkit](https://github.com)**  
  Industry-standard open-source code scanner detecting software licenses, copyrights, package manifests, and dependencies with high legal accuracy.

- **[FOSSology](https://github.com)**  
  Linux Foundation open-source license compliance software system providing web-based license, copyright, and export-control scanning workflows.

- **[Renovate (`renovatebot/renovate`)](https://github.com)**  
  Leading open-source automated dependency update bot supporting 90+ package managers with smart grouping, automerge rules, and lockfile maintenance.

- **[Dependabot Core (`dependabot/dependabot-core`)](https://github.com)**  
  The core open-source Ruby engine behind GitHub Dependabot for parsing manifests, resolving compatible versions, and generating security update PRs.

- **[Guac (Graph for Understanding Artifact Composition)](https://github.com)**  
  Open-source software supply chain graph platform aggregating SBOMs, SLSA attestations, and vulnerability feeds to query transitive blast radius.

- **[Bomber](https://github.com)**  
  Lightweight open-source CLI tool that scans CycloneDX and SPDX SBOM files against OSV, OSS Index, and Snyk vulnerability providers.

- **[Tern](https://github.com)**  
  Linux Foundation open-source container inspection tool generating detailed layer-by-layer Software Bills of Materials for Docker and OCI images.

- **[pip-audit](https://github.com)**  
  Official PyPA open-source tool for scanning Python environments and `requirements.txt` / `pyproject.toml` files against the Python Packaging Advisory Database.

- **[cargo-audit & cargo-deny](https://github.com)**  
  Essential open-source RustSec CLI utilities auditing `Cargo.lock` dependencies for security advisories, yanked crates, duplicate versions, and license policies.

- **[govulncheck (Go Security Team)](https://github.com)**  
  Official open-source Go vulnerability scanner performing static call-graph reachability analysis to alert only when vulnerable functions are actually called.

- **[nancy (Sonatype Community)](https://github.com)**  
  Fast open-source CLI tool checking Golang dependencies (`go.sum`) against Sonatype OSS Index for known vulnerabilities.

- **[SafeChain / OpenSSF Package Analysis](https://github.com)**  
  OpenSSF open-source dynamic analysis sandbox detecting malicious behavior, network exfiltration, and suspicious install hooks in newly published open-source packages.

### Additional Strong Open-Source Options

- **[OpenSSF Scorecard](https://github.com)** for automatically assessing open-source dependency health, maintenance, branch protection, and supply chain risk metrics.
- **[npm-audit-resolver / audit-ci](https://github.com)** for IBM's open-source CI/CD wrapper enforcing configurable vulnerability thresholds across npm, Yarn, and pnpm.
- **[Bundler-audit](https://github.com)** for patch-level vulnerability verification of Ruby `Gemfile.lock` dependencies and insecure gem sources.
- **[Composer Audit (PHP)](https://github.com)** for built-in open-source security advisory auditing directly inside PHP's standard dependency manager.
- **[LicenseFinder](https://github.com)** for an open-source CLI utility detecting project dependency licenses and checking them against organizational allowlists.

**Frameworks for building custom systems**: Combine **Syft** or **cdxgen** (polyglot CycloneDX/SPDX SBOM generation), **Trivy + OSV-Scanner + govulncheck** (vulnerability & reachability scanning), **ORT** or **ScanCode Toolkit** (license compliance & notice generation), **OWASP Dependency-Track** (continuous portfolio SBOM monitoring), and **Renovate** (automated dependency remediation PRs) for a complete open-source Software Composition Analysis (SCA) stack.

## How to Contribute

1. Fork the repo.
