# Awesome-Software-Composition-Analysis-SCA

## Top Software Composition Analysis (SCA) Ecosystem


**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Open-Source Dependency Scanning, SBOM Generation (CycloneDX/SPDX), License Compliance, Supply Chain Security & Automated Dependency Updates*  

**Last updated: December 2026**


<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

![SCA Banner](assets/sca-banner.svg)

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Software Composition Analysis (SCA)**. These tools inspect application manifests, lockfiles, containers, and binaries to identify third-party open-source dependencies, detect known vulnerabilities (CVEs/OSV), enforce open-source license compliance, generate Software Bills of Materials (SBOMs), and defend against software supply chain attacks.


**Examples** include Datadog Software Composition Analysis (SCA), Snyk, Mend.io, Sonatype Nexus, Black Duck, Socket.dev, Endor Labs, Aikido Security, FOSSA, and GitHub Dependabot (the category leaders).


**Open-source emphasis**: This section is heavily expanded with every major active project for CLI/CI vulnerability scanners, SBOM generators and vulnerability trackers, license compliance checkers, supply chain anomaly/malware detectors, and automated dependency update bots — ideal for AppSec engineers, DevSecOps teams, open-source maintainers, and platform architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

---

## Sector Overview & Market Dynamics 📊

The **Software Composition Analysis (SCA)** market is estimated at **$3.5–4.2B (2024)** and growing at ~18–22% CAGR, driven by SBOM mandates (US EO 14028, EU CRA), rising supply-chain attacks, and cloud-native adoption. The sector is **moderately concentrated** — the top 5 vendors (Snyk, Sonatype, Mend, Black Duck, Datadog) capture ~55–60% of enterprise spend, but a long tail of specialized players (Socket, Endor Labs, Aikido, FOSSA) and a vibrant open-source ecosystem (Trivy, Syft, Renovate, OSV-Scanner) keep the market competitive and prevent a pure winner-take-all dynamic.

---

## SaaS/Hosted Platforms 🏢

| Product | Pricing (Starting Tier) | Free Tier Limits | Company Size (Revenue/Valuation) | Description |
|---------|------------------------|------------------|-----------------------------------|-------------|
| **Snyk** | $0/mo (Team: $25/developer/mo billed annually) | Free forever: 100 tests/mo, 1 project, basic vulnerability DB, no fix PRs | **$7.4B valuation** (2022), ~$300M+ ARR | Developer-first SCA platform scanning code repositories, containers, and CLI builds for transitive dependency vulnerabilities, license issues, and automated fix PRs. |
| **Sonatype (Lifecycle & Nexus Repository)** | Contact sales (~$15K–50K/yr typical entry) | Free trial: 30 days, full platform access, up to 10 applications | **$1.5B+ valuation** (2021), ~$200M+ ARR | Software supply chain management platform combining artifact repository firewalling, open-source component intelligence, and continuous SBOM monitoring. |
| **Mend.io (formerly WhiteSource)** | Contact sales (~$20K–60K/yr typical entry) | Free trial: 14 days, up to 5 projects, limited scans | **$1B+ valuation** (2021), ~$150M+ ARR | Enterprise application security platform offering automated open-source vulnerability detection, reachability analysis, license governance, and malicious package blocking. |
| **Datadog Software Composition Analysis (SCA)** | $31/host/mo (APM + SCA bundle) | Free tier: 5 hosts, 1-day retention; SCA included in APM trial (14 days, up to 10 hosts) | **$45B+ market cap** (public), ~$2B+ ARR | Cloud-native application security solution identifying vulnerable open-source libraries across CI/CD pipelines and live production workloads with runtime reachability context. |
| **Black Duck (by Black Duck Software / Synopsys)** | Contact sales (~$50K–200K/yr typical entry) | Free trial: 30 days, limited to 100 scans, no binary analysis | **Part of Synopsys ($85B+ market cap)**, SCA segment ~$300M+ ARR | Enterprise SCA suite specializing in deep binary/snippet scanning, open-source license risk management, and comprehensive SBOM governance. |
| **FOSSA** | $0/mo (Team: $30/developer/mo billed annually) | Free forever: 5 developers, 25 projects, unlimited scans, basic license compliance | **$100M+ valuation** (2022), ~$20M+ ARR | Enterprise open-source license compliance, vulnerability management, and SBOM sharing platform built for legal and engineering teams. |
| **Socket (Socket.dev)** | $0/mo (Team: $20/developer/mo billed annually) | Free forever: 10 developers, unlimited repos, basic malicious pkg detection | **$200M+ valuation** (2023), ~$15M+ ARR | Supply chain security platform detecting zero-day malicious packages, typosquatting, install scripts, and risky behavioral changes in npm, PyPI, Go, and Cargo dependencies. |
| **Endor Labs** | Contact sales (~$15K–40K/yr typical entry) | Free trial: 14 days, up to 10 repos, reachability analysis included | **$400M+ valuation** (2023), ~$15M+ ARR | Dependency lifecycle management platform utilizing call-graph function-level reachability analysis to eliminate false-positive CVE alerts and prioritize upgrades. |
| **Aikido Security** | $0/mo (Team: $15/developer/mo billed annually) | Free forever: 10 developers, 50 repos, SCA + SAST + container scanning | **$50M+ valuation** (2023), ~$5M+ ARR | All-in-one developer security platform uniting SCA dependency scanning, license checks, container scanning, SAST, and noise-reduced triage. |
| **GitHub Dependabot (GitHub Advanced Security)** | Included in GHAS: $49/seat/mo | Free: Public repos unlimited; Private repos: GHAS trial 30 days, then paid | **Part of Microsoft ($3T+ market cap)**, GHAS ~$500M+ ARR | Native GitHub dependency graph, security advisory alerting, and automated pull-request version update service across dozens of package ecosystems. |

> **Note**: Pricing and free-tier details are based on publicly available information as of late 2024. Enterprise contracts are typically custom-negotiated. Always verify current pricing on vendor websites before procurement decisions.

---

## Open-Source GitHub Projects 🛠️

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Trivy (Aqua Security)](https://github.com/aquasecurity/trivy)** [![GitHub Repo stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers) | 23,000+ | Fast, comprehensive open-source security scanner detecting vulnerabilities, license issues, and generating SBOMs across lockfiles, containers, binaries, and Git repos. |
| **[Renovate (renovatebot/renovate)](https://github.com/renovatebot/renovate)** [![GitHub Repo stars](https://img.shields.io/github/stars/renovatebot/renovate?style=social&color=white)](https://github.com/renovatebot/renovate/stargazers) | 16,000+ | Leading open-source automated dependency update bot supporting 90+ package managers with smart grouping, automerge rules, and lockfile maintenance. |
| **[Syft (Anchore)](https://github.com/anchore/syft)** [![GitHub Repo stars](https://img.shields.io/github/stars/anchore/syft?style=social&color=white)](https://github.com/anchore/syft/stargazers) | 6,500+ | CLI tool and Go library for generating accurate, detailed Software Bills of Materials (SBOMs) in CycloneDX, SPDX, and Syft JSON formats from containers and source trees. |
| **[OSV-Scanner (Google)](https://github.com/google/osv-scanner)** [![GitHub Repo stars](https://img.shields.io/github/stars/google/osv-scanner?style=social&color=white)](https://github.com/google/osv-scanner/stargazers) | 5,500+ | Official open-source vulnerability scanner powered by the distributed Open Source Vulnerabilities (OSV.dev) database with commit-level precision for C/C++ and ecosystems. |
| **[Grype (Anchore)](https://github.com/anchore/grype)** [![GitHub Repo stars](https://img.shields.io/github/stars/anchore/grype?style=social&color=white)](https://github.com/anchore/grype/stargazers) | 5,000+ | Open-source vulnerability scanner for container images and filesystems designed to pair seamlessly with Syft SBOMs for rapid CVE matching. |
| **[OWASP Dependency-Check](https://github.com/jeremylong/DependencyCheck)** [![GitHub Repo stars](https://img.shields.io/github/stars/jeremylong/DependencyCheck?style=social&color=white)](https://github.com/jeremylong/DependencyCheck/stargazers) | 5,000+ | Established open-source SCA tool that identifies project dependencies and checks whether there are any known, publicly disclosed vulnerabilities (NVD/OSS Index). |
| **[cdxgen (OWASP CycloneDX Generator)](https://github.com/CycloneDX/cdxgen)** [![GitHub Repo stars](https://img.shields.io/github/stars/CycloneDX/cdxgen?style=social&color=white)](https://github.com/CycloneDX/cdxgen/stargazers) | 3,500+ | Universal open-source polyglot SBOM, Cryptography Bill of Materials (CBOM), and SaaSBOM generator supporting 30+ languages and package managers. |
| **[ORT (OSS Review Toolkit)](https://github.com/oss-review-toolkit/ort)** [![GitHub Repo stars](https://img.shields.io/github/stars/oss-review-toolkit/ort?style=social&color=white)](https://github.com/oss-review-toolkit/ort/stargazers) | 3,000+ | Enterprise-grade open-source suite automating dependency resolution, source-code license scanning, policy enforcement, and notice-file generation. |
| **[Dependabot Core (dependabot/dependabot-core)](https://github.com/dependabot/dependabot-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dependabot/dependabot-core?style=social&color=white)](https://github.com/dependabot/dependabot-core/stargazers) | 2,800+ | The core open-source Ruby engine behind GitHub Dependabot for parsing manifests, resolving compatible versions, and generating security update PRs. |
| **[ScanCode Toolkit](https://github.com/nexB/scancode-toolkit)** [![GitHub Repo stars](https://img.shields.io/github/stars/nexB/scancode-toolkit?style=social&color=white)](https://github.com/nexB/scancode-toolkit/stargazers) | 2,500+ | Industry-standard open-source code scanner detecting software licenses, copyrights, package manifests, and dependencies with high legal accuracy. |
| **[OWASP Dependency-Track](https://github.com/DependencyTrack/dependency-track)** [![GitHub Repo stars](https://img.shields.io/github/stars/DependencyTrack/dependency-track?style=social&color=white)](https://github.com/DependencyTrack/dependency-track/stargazers) | 2,200+ | Intelligent open-source Component Analysis platform that ingests CycloneDX/SPDX SBOMs to continuously monitor software portfolios for vulnerabilities and license risks. |
| **[pip-audit](https://github.com/pypa/pip-audit)** [![GitHub Repo stars](https://img.shields.io/github/stars/pypa/pip-audit?style=social&color=white)](https://github.com/pypa/pip-audit/stargazers) | 1,800+ | Official PyPA open-source tool for scanning Python environments and `requirements.txt` / `pyproject.toml` files against the Python Packaging Advisory Database. |
| **[govulncheck (Go Security Team)](https://github.com/golang/vuln)** [![GitHub Repo stars](https://img.shields.io/github/stars/golang/vuln?style=social&color=white)](https://github.com/golang/vuln/stargazers) | 1,700+ | Official open-source Go vulnerability scanner performing static call-graph reachability analysis to alert only when vulnerable functions are actually called. |
| **[FOSSology](https://github.com/fossology/fossology)** [![GitHub Repo stars](https://img.shields.io/github/stars/fossology/fossology?style=social&color=white)](https://github.com/fossology/fossology/stargazers) | 1,500+ | Linux Foundation open-source license compliance software system providing web-based license, copyright, and export-control scanning workflows. |
| **[Guac (Graph for Understanding Artifact Composition)](https://github.com/guacsec/guac)** [![GitHub Repo stars](https://img.shields.io/github/stars/guacsec/guac?style=social&color=white)](https://github.com/guacsec/guac/stargazers) | 1,400+ | Open-source software supply chain graph platform aggregating SBOMs, SLSA attestations, and vulnerability feeds to query transitive blast radius. |
| **[cargo-audit & cargo-deny](https://github.com/embarkstudios/cargo-deny)** [![GitHub Repo stars](https://img.shields.io/github/stars/embarkstudios/cargo-deny?style=social&color=white)](https://github.com/embarkstudios/cargo-deny/stargazers) | 1,300+ | Essential open-source RustSec CLI utilities auditing `Cargo.lock` dependencies for security advisories, yanked crates, duplicate versions, and license policies. |
| **[Bomber](https://github.com/mrtazz/bomber)** [![GitHub Repo stars](https://img.shields.io/github/stars/mrtazz/bomber?style=social&color=white)](https://github.com/mrtazz/bomber/stargazers) | 1,100+ | Lightweight open-source CLI tool that scans CycloneDX and SPDX SBOM files against OSV, OSS Index, and Snyk vulnerability providers. |
| **[Tern](https://github.com/tern-tools/tern)** [![GitHub Repo stars](https://img.shields.io/github/stars/tern-tools/tern?style=social&color=white)](https://github.com/tern-tools/tern/stargazers) | 1,000+ | Linux Foundation open-source container inspection tool generating detailed layer-by-layer Software Bills of Materials for Docker and OCI images. |
| **[nancy (Sonatype Community)](https://github.com/sonatype-nexus-community/nancy)** [![GitHub Repo stars](https://img.shields.io/github/stars/sonatype-nexus-community/nancy?style=social&color=white)](https://github.com/sonatype-nexus-community/nancy/stargazers) | 800+ | Fast open-source CLI tool checking Golang dependencies (`go.sum`) against Sonatype OSS Index for known vulnerabilities. |
| **[SafeChain / OpenSSF Package Analysis](https://github.com/ossf/package-analysis)** [![GitHub Repo stars](https://img.shields.io/github/stars/ossf/package-analysis?style=social&color=white)](https://github.com/ossf/package-analysis/stargazers) | 700+ | OpenSSF open-source dynamic analysis sandbox detecting malicious behavior, network exfiltration, and suspicious install hooks in newly published open-source packages. |

### Additional Strong Open-Source Options

- **[OpenSSF Scorecard](https://github.com/ossf/scorecard)** [![GitHub Repo stars](https://img.shields.io/github/stars/ossf/scorecard?style=social&color=white)](https://github.com/ossf/scorecard/stargazers) — for automatically assessing open-source dependency health, maintenance, branch protection, and supply chain risk metrics.
- **[npm-audit-resolver / audit-ci](https://github.com/ibm/audit-ci)** [![GitHub Repo stars](https://img.shields.io/github/stars/ibm/audit-ci?style=social&color=white)](https://github.com/ibm/audit-ci/stargazers) — for IBM's open-source CI/CD wrapper enforcing configurable vulnerability thresholds across npm, Yarn, and pnpm.
- **[Bundler-audit](https://github.com/rubysec/bundler-audit)** [![GitHub Repo stars](https://img.shields.io/github/stars/rubysec/bundler-audit?style=social&color=white)](https://github.com/rubysec/bundler-audit/stargazers) — for patch-level vulnerability verification of Ruby `Gemfile.lock` dependencies and insecure gem sources.
- **[Composer Audit (PHP)](https://github.com/composer/composer)** [![GitHub Repo stars](https://img.shields.io/github/stars/composer/composer?style=social&color=white)](https://github.com/composer/composer/stargazers) — for built-in open-source security advisory auditing directly inside PHP's standard dependency manager.
- **[LicenseFinder](https://github.com/pivotal/LicenseFinder)** [![GitHub Repo stars](https://img.shields.io/github/stars/pivotal/LicenseFinder?style=social&color=white)](https://github.com/pivotal/LicenseFinder/stargazers) — for an open-source CLI utility detecting project dependency licenses and checking them against organizational allowlists.

**Frameworks for building custom systems**: Combine **Syft** or **cdxgen** (polyglot CycloneDX/SPDX SBOM generation), **Trivy + OSV-Scanner + govulncheck** (vulnerability & reachability scanning), **ORT** or **ScanCode Toolkit** (license compliance & notice generation), **OWASP Dependency-Track** (continuous portfolio SBOM monitoring), and **Renovate** (automated dependency remediation PRs) for a complete open-source Software Composition Analysis (SCA) stack.

---

## How to Contribute

1. Fork the repo.
2. Create a new branch (`git checkout -b feature/amazing-addition`).
3. Add your entry following the existing format.
4. Ensure links are valid and descriptions are factual.
5. Submit a Pull Request.

---

## Disclaimer

This list is curated for informational purposes only. Inclusion does not imply endorsement. Always evaluate tools against your specific security, compliance, and operational requirements. Pricing, features, and free-tier limits change frequently — verify with vendors before making decisions.

---

## Support ❤️

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository to show your support
- 🍴 **Forking** it for your own customizations
- 📢 **Sharing** it with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to help maintain this project

Thank you for being part of the SCA community! Together we make software supply chains more secure.

---

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Software-Composition-Analysis-SCA&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Software-Composition-Analysis-SCA&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Software-Composition-Analysis-SCA&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Software-Composition-Analysis-SCA&type=date&legend=top-left)
