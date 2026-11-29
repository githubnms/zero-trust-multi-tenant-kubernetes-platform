# Problem Statement

## Summary
Engineering teams in a company often share one Kubernetes platform. Sharing saves money, but it creates three risks: slow and inconsistent environment setup, weak separation between teams, and slow response when a container is attacked. This project builds a Zero Trust multi-tenant Kubernetes platform that provisions isolated environments from a single request and detects and contains runtime attacks automatically.

## Who has the problem
- **Platform teams** run the shared cluster and receive every environment request.
- **Engineering teams (tenants)** need a safe place to deploy and cannot afford delays.
- **Security teams** need to know when a workload is compromised and need evidence to investigate.

## Problems
1. **Setup is slow and inconsistent.** Teams wait days for an environment, and manual configuration makes no two environments identical. Over time they drift from the intended design.
2. **Teams are not reliably separated.** A single wrong network rule or permission lets one team's workload reach another's. A bug or breach in one tenant can spread to the rest.
3. **Attacks go unnoticed.** An attacker who enters a container can open a shell, read credentials, and run unwanted programs for hours before anyone sees it. Even after an alert, manual response takes minutes.
4. **Reliability is not measured.** Teams cannot say how fast the platform provisions, how quickly it recovers, or how much downtime it allows.

## Proposed solution
The platform lets a team request an environment with one declarative object. A Kubernetes operator then creates a separate namespace with resource limits, access rules, and network rules, and keeps those settings correct over time.

Every tenant starts from default-deny: no traffic is allowed until a rule permits it, and services prove their identity with mutual TLS. A runtime sensor watches container behavior at the system level. A detection engine scores suspicious activity, and a response engine isolates the affected workload, removes its permissions, and saves evidence.

The platform also defines reliability targets and measures them, so claims about performance come from tests.

## Goals
These are targets. Measured results replace them after testing.

| Goal | Target |
|---|---|
| Provision a tenant | Under 30 seconds (p95) |
| Isolate tenants | Zero cross-tenant traffic, verified by an automated test |
| Contain an attack | Under 10 seconds from first event to containment (p95) |
| Platform availability | 99.9% over 28 days |
| Recover from a killed pod | Under 15 seconds |

## Non-goals (V1)
- Multi-cloud or multi-cluster management (planned for V2)
- Serverless function hosting (optional V3)
- Multi-region failover
- Replacing a commercial endpoint security product

## How success is measured
- Time from tenant request to a ready environment, recorded over repeated runs
- An automated test that tries to connect tenant A to tenant B and must fail
- Time between the first suspicious event and completed containment during simulated attacks
- False-positive rate of detection rules, tracked and reduced in a tuning log

## Constraints and assumptions
- V1 runs on a single-node local Kubernetes cluster (kind) at no cost.
- Measurements reflect that environment and are not claims about production scale.
- Attacks are simulated in a lab, and no real customer data is used.
- Each later version starts from a written proposal based on what the previous version showed.
