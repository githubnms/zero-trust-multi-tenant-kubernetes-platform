# Zero Trust Multi-Tenant Kubernetes Platform

> A Kubernetes platform that gives each team an isolated, policy-enforced environment from one declarative request, and automatically detects and contains runtime attacks.

![Status](https://img.shields.io/badge/status-V1%20in%20development-orange)
![License](https://img.shields.io/badge/license-Apache--2.0-blue)
![Kubernetes](https://img.shields.io/badge/kubernetes-platform-326CE5)

## Project status
**V1 is under active development.** The repository structure and design documents are being added first, followed by the implementation. Each milestone is tracked in [`docs/roadmap`](docs/roadmap) and in the commit history.

## Problem
Many teams share one Kubernetes platform. Manual environment setup is slow and drifts over time, one tenant's misconfiguration can reach another, and a compromised container can go unnoticed. This project addresses these gaps with Zero Trust principles: never trust by default, verify every request, and assume breach.

## Planned capabilities (V1)
- **Declarative tenancy:** a Go operator provisions an isolated namespace, quota, network policy, and RBAC from a single `Tenant` object.
- **Zero Trust isolation:** default-deny networking, strict mTLS, least-privilege access, and admission policies.
- **Runtime threat response:** Falco-based detection, correlation and scoring, and automated pod quarantine with evidence capture.
- **Reliability:** SLOs, burn-rate alerts, load and chaos tests, and blameless postmortems.
- **Delivery:** GitOps with Argo CD and CI security scanning.

## Architecture
```mermaid
flowchart LR
  Dev[Developer commit] --> CI[CI: tests and security scans]
  CI --> Git[(Git: source of truth)]
  Git --> Argo[Argo CD]
  Argo --> API[Kubernetes API]
  Tenant[Tenant object] --> Op[Tenant operator]
  Op --> API
  API --> NS[Isolated tenant namespaces]
  NS -. runtime events .-> Falco[Falco]
  Falco --> Bus[(Event bus)]
  Bus --> Det[Detection engine]
  Det --> Resp[Response engine]
  Resp --> API
  NS --> Obs[Prometheus and Grafana]
  Det --> Obs
```

## Tech stack
Kubernetes, Go, Terraform, Istio, Falco. Supporting tools: Argo CD, Kyverno, Prometheus, Grafana, Python.

## Repository layout
| Path | Purpose |
|---|---|
| `operator/` | Tenant operator (Go) |
| `detection-engine/` | Detection and response engine (Python) |
| `security/` | Falco rules and attack simulations |
| `deploy/` | GitOps manifests and policies |
| `infra/` | Infrastructure as code (Terraform) |
| `observability/` | Dashboards, alerts, SLO definitions |
| `tests/` | End-to-end, isolation, load, and chaos tests |
| `docs/` | Design docs, ADRs, threat model, runbooks, postmortems |

## Progress (V1)
- [x] Repository structure
- [x] Problem statement
- [ ] design doc
- [ ] Threat model
- [ ] Local cluster and GitOps setup
- [ ] Tenant operator (Go)
- [ ] Zero Trust policies and mTLS
- [ ] Observability and SLOs
- [ ] Runtime detection and response (Falco)
- [ ] Attack simulations and measured results
- [ ] First postmortem

## Roadmap
- **V1:** secure multi-tenant platform with runtime detection and response (in progress)
- **V2:** multi-cloud control plane
- **V3:** serverless runtime

## Results
Measured results, such as tenant provisioning time, detection-to-containment time, and isolation test outcomes, will be published here after V1 testing.

## License
Licensed under the [Apache License 2.0](LICENSE).
