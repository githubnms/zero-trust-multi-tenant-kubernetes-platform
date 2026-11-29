# Roadmap

Each version starts from a written proposal. A version is done when its exit criteria are met and its measured results are published.

## Completed so far
- Repository structure, license, and README
- Local environment: Ubuntu on WSL2, Docker Engine, kind, kubectl, Helm
- Feasibility check: Falco (modern eBPF) runs on this environment and detects a sensitive file read, tagged with pod and namespace
- Problem statement

## V1: Zero Trust multi-tenant platform with runtime response (in progress)
Runs on a single-node kind cluster. Estimated 6 to 8 weeks at part-time pace. This is a planning estimate and will be adjusted.

| Phase | Goal | Exit criteria |
|---|---|---|
| 1. Design | Write the design before building | Design doc, threat model, ADRs for major decisions |
| 2. Tenancy | Provision tenants declaratively | A `Tenant` object creates a namespace, quota, network policy, and RBAC; deletion cleans up; unit tests pass |
| 3. Zero Trust | Enforce isolation | Default-deny networking, least-privilege RBAC, mTLS in tenant namespaces, automated cross-tenant isolation test passing |
| 4. Delivery and observability | Ship and measure | GitOps with Argo CD, CI security scans, Prometheus and Grafana, SLO definitions |
| 5. Runtime security | Detect and contain | Custom Falco rules mapped to MITRE ATT&CK, detection engine, automated quarantine with evidence capture |
| 6. Proof | Measure and document | Simulated attacks, measured provisioning and containment times, load and chaos tests, first postmortem |

### Principles
- Design documents come before the code they describe.
- Results are published only after they are measured.
- No feature is listed as complete until it can be demonstrated.

### Scope control
This environment has limited memory, so components are installed in stages and resource use is measured. If scope must be cut, cut in this order:
1. Reduce detection rules from 10 to 6
2. Reduce chaos testing to a single pod-kill experiment
3. Simplify the observability stack

**Never cut:** default-deny networking, mTLS, least-privilege RBAC, and the automated isolation test. These are what make the platform Zero Trust.

## V2: Multi-cloud control plane (planned)
Starts only after V1 is documented and measured. The proposal will list V1's measured limitations, for example single cluster, single cloud, and manual rule tuning, and turn each into a V2 item with evidence.

Planned direction: a cloud adapter interface, a reconciliation loop across environments, and drift detection with automated correction.

## V3: Serverless runtime
Started only if V1 and V2 are solid. The first step is a measured spike: install a serverless framework on the cluster, measure cold starts, and decide what to build and what to reuse.