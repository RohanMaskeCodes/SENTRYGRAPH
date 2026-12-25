# SENTRYGRAPH
### Dependency Trust Verification & Software Supply Chain Security

<p align="center">
  <strong>Know what your dependencies do. Verify what they change. Trust what you ship.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Pre--Alpha-orange" />
  <img src="https://img.shields.io/badge/License-Apache--2.0-blue" />
  <img src="https://img.shields.io/badge/Language-Rust%20%7C%20Python%20%7C%20TypeScript-informational" />
  <img src="https://img.shields.io/badge/Security-Supply%20Chain-red" />
</p>

---

## Overview

SENTRYGRAPH is an open-source software supply-chain security platform designed to help developers verify the trustworthiness of third-party dependencies before integrating them into production systems.

Modern software applications depend on increasingly complex ecosystems of external packages, transitive dependencies, build tools, and third-party components.

Traditional dependency scanners primarily identify known vulnerabilities, outdated versions, and licensing concerns. However, knowing that a package has no known vulnerability does not necessarily mean that its behaviour is safe or trustworthy.

SENTRYGRAPH addresses this gap through dependency intelligence, behavioural change analysis, isolated execution, risk correlation, and evidence-based verification.

Its objective is to move software dependency management beyond vulnerability detection towards continuous dependency trust verification.

## The Problem

Software supply chains face several interconnected challenges:

- Transitive dependencies create hidden security exposure.
- Package updates can introduce unexpected behavioural changes.
- Newly compromised packages may not have published vulnerability advisories.
- Existing vulnerability scanners cannot establish whether a package change affects a particular application.
- Security teams often lack contextual evidence for approving or rejecting dependency updates.
- Developers must manually investigate dependency changes across multiple tools.

A package can pass a vulnerability scan and still introduce unexpected behaviour.

SENTRYGRAPH aims to provide a deeper verification layer.

## Core Vision

**A verification system that understands not only what software depends on, but also how those dependencies change and what those changes mean for the application.**

SENTRYGRAPH is designed around five principles:

1. Dependency transparency.
2. Behavioural verification.
3. Isolated execution.
4. Context-aware risk assessment.
5. Reproducible security evidence.

## Architecture

The platform is designed as a collection of independent security components.

```text
                 SENTRYGRAPH
                      |
          Dependency Intelligence
                      |
              Dependency Graph
                      |
             Behavioural Analysis
                      |
             Change Correlation
                      |
             Isolated Verification
                      |
              Risk Assessment
                      |
             Policy Enforcement
                      |
              Evidence Ledger
                      |
          Developer / CI Integration
```

## Core Components

### 1. Dependency Intelligence Engine

Responsible for discovering and analysing direct and transitive dependencies.

Planned capabilities:

- Dependency discovery.
- Dependency graph construction.
- Version and metadata analysis.
- Package provenance information.
- SBOM ingestion and generation.
- Dependency relationship mapping.

### 2. Behavioural Diff Engine

Analyses changes between package versions to identify potentially unexpected behavioural differences.

Planned capabilities:

- Version-to-version comparison.
- File operation analysis.
- Network behaviour comparison.
- Process execution analysis.
- Permission and capability changes.
- Behavioural change reporting.

### 3. Isolated Execution Engine

Provides an isolated environment for evaluating package behaviour.

Planned capabilities:

- Controlled package execution.
- Resource restrictions.
- Network isolation.
- Filesystem monitoring.
- Process monitoring.
- Execution evidence collection.

Isolation guarantees will depend on the underlying operating system and sandbox implementation.

### 4. Risk Correlation Engine

Combines security intelligence with dependency relationships and observed behaviour.

Inputs include:

- Known vulnerability information.
- Dependency criticality.
- Package update history.
- Behavioural changes.
- Application impact.
- Package provenance signals.

The objective is to produce explainable risk assessments rather than opaque security scores.

### 5. Policy Enforcement Engine

Allows development teams to define dependency verification policies.

Examples:

- Block packages with critical known vulnerabilities.
- Require verification before introducing new dependencies.
- Flag unexpected network activity.
- Require approval for high-risk updates.
- Enforce dependency provenance requirements.

### 6. Evidence Ledger

Maintains structured records of verification activities.

Planned records:

- Package identity.
- Package version.
- Verification environment.
- Observed behavioural changes.
- Security findings.
- Policy decisions.
- Verification timestamps.

The evidence system is intended to support reproducibility and auditability.

### 7. GitHub Integration

Integrates dependency verification into software development workflows.

Planned capabilities:

- Pull request analysis.
- Dependency update verification.
- Automated security reports.
- Policy-based status checks.
- CI/CD integration.

## Technology Stack

| Layer | Technology |
|---|---|
| Core security engine | Rust |
| Backend services | Python / FastAPI |
| Frontend | React / TypeScript |
| Database | PostgreSQL |
| Graph storage | Neo4j |
| Isolation | Docker / OS-level sandboxing |
| Security intelligence | OSV.dev |
| Advisory intelligence | GitHub Advisory Database |
| CI/CD | GitHub Actions |
| Package integration | SBOM / CycloneDX |

Technology choices may evolve as the architecture develops.

## Design Philosophy

SENTRYGRAPH follows a modular architecture.

Each major subsystem should be independently testable, replaceable, and extensible.

Security decisions should be explainable and backed by collected evidence.

The platform should avoid treating the absence of known vulnerabilities as proof of package safety.

Execution results should be reproducible wherever the underlying environment allows it.

## Project Roadmap

### Stage 1 — Dependency Intelligence
- [ ] Dependency discovery.
- [ ] Dependency graph construction.
- [ ] Package metadata extraction.
- [ ] SBOM support.
- [ ] Vulnerability intelligence integration.

### Stage 2 — Behavioural Analysis
- [ ] Package version comparison.
- [ ] Filesystem behaviour monitoring.
- [ ] Network activity monitoring.
- [ ] Process activity monitoring.
- [ ] Behavioural difference reporting.

### Stage 3 — Isolated Verification
- [ ] Execution sandbox.
- [ ] Resource restrictions.
- [ ] Controlled network access.
- [ ] Execution evidence collection.
- [ ] Verification reproducibility.

### Stage 4 — Risk Intelligence
- [ ] Risk correlation.
- [ ] Dependency impact analysis.
- [ ] Explainable risk assessment.
- [ ] Policy engine.
- [ ] Verification reports.

### Stage 5 — Developer Integration
- [ ] GitHub integration.
- [ ] Pull request verification.
- [ ] CI/CD integration.
- [ ] Developer dashboard.
- [ ] Public API.

### Stage 6 — Ecosystem Development
- [ ] Plugin architecture.
- [ ] Additional package ecosystem support.
- [ ] Enterprise policy management.
- [ ] Centralized security analytics.
- [ ] External contributor ecosystem.

## Security Considerations

SENTRYGRAPH itself must be designed with a strong security-first approach.

Important considerations:

- Never execute untrusted packages directly on the host system.
- Treat package metadata and repository content as untrusted input.
- Use least-privilege execution environments.
- Apply strict resource and network restrictions.
- Protect verification records against unauthorized modification.
- Avoid exposing secrets to package execution environments.
- Document sandbox limitations and known security boundaries.

SENTRYGRAPH is not intended to replace secure development practices, code review, or established vulnerability management tools.

## Open Source

SENTRYGRAPH is intended to be developed as an open-source project.

Contributions are welcome in areas including:

- Security research.
- Dependency analysis.
- Rust systems engineering.
- Package ecosystem integrations.
- Behavioural analysis.
- Testing and documentation.
- CI/CD integrations.

Contribution guidelines and development documentation will be maintained as the project evolves.

## Getting Started

The project is currently in its initial development stage.

Installation instructions, supported platforms, dependencies, and usage examples will be published as functional components become available.

No production-readiness or security certification is currently claimed.

## License

Licensed under the Apache License 2.0.

See [LICENSE](LICENSE) for details.

## Project Direction

SENTRYGRAPH aims to establish a deeper layer of trust between software dependencies and the applications that rely on them.

The long-term goal is to make dependency verification a standard part of the software development lifecycle.

**Detecting vulnerabilities is important. Understanding and verifying software behaviour is the next challenge.**

---

<p align="center">
  <strong>SENTRYGRAPH</strong><br/>
  <em>Verify dependencies. Understand behaviour. Secure the supply chain.</em>
</p>
