# Infrastructure wiki

Infrastructure as Code, operations, and reproducible engineering for the hybrid HPC + Kubernetes + quantum research environment.

**Audience:** researchers, students, administrators, platform engineers and automated assistants. **Published source:** reviewed `dev` documentation. The native Wiki is published from `dev`, not necessarily the `main` release or running cluster. Check the source commit, image digest and actual operational state before using privileged commands.

## Start here

| You want to… | Read |
|---|---|
| Understand platform layers, responsibilities and topology | [Architecture](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Architecture) |
| Join as a researcher and use notebooks/Slurm | [Researcher guide](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Researcher-guide) |
| Reproduce an installation in your own cloud | [Installation](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Installation) |
| Inspect or operate the existing deployment | [Operator runbook](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Operator-runbook) |
| Diagnose a failure without destroying evidence | [Troubleshooting](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Troubleshooting) |
| Review security and credential ownership | [Security and recovery](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Security-and-recovery) |
| Modify Terraform, Ansible, Argo CD or tests | [Developer guide](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Developer-guide) |
| Report or contribute a change | [Contributing](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Contributing) |

## Platform ownership

`infra-hpc-qc-k8s` owns provider infrastructure, operating systems, networks, Kubernetes, Slurm, shared storage, observability, security monitoring and deployment manifests. [Quantum Platform](https://github.com/nyameko/quantum-platform) owns human identity, programmes and the portal; [Quantum Workflows](https://github.com/nyameko/quantum-workflows) owns science; [ACP](https://github.com/nyameko/agent-control-plane) owns canonical agent context; [PhotonicsLab](https://github.com/nyameko/photonicslab) owns optical models. A deployed component does not imply this repository owns its product behavior.

## Verified versus planned

The historical M3 acceptance documented a restricted Slurm CPU smoke job with durable scientific artifacts. M4 agent persistence, richer programme integration, GPU federation, remote QPUs and terminal pairing have additional schema, authorization, image-promotion and live-conformance gates. **Do not infer a feature is usable from an Argo Healthy status alone.** Inspect the current release and evidence before advising users.

Canonical references: [README](https://github.com/nyameko/infra-hpc-qc-k8s/blob/main/README.md), [installation and operations guide](https://github.com/nyameko/infra-hpc-qc-k8s/blob/main/docs/INSTALLATION.md), [M3→M4 handoff](https://github.com/nyameko/infra-hpc-qc-k8s/blob/main/docs/architecture/current-platform-state-m3-m4.md), [recent release notes](https://github.com/nyameko/infra-hpc-qc-k8s/tree/main/docs/releases).

## Guide and automated help

See [Guide integration and ticket routing](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Guide-assistance) and the [machine-readable discovery index](https://github.com/nyameko/infra-hpc-qc-k8s/blob/dev/docs/wiki/guide-index.json). Public documentation is not an execution authorization.


## Subsystem deep dives

- [Networking and private access](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Networking-and-private-access)
- [Kubernetes GitOps and deployments](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Kubernetes-GitOps-and-deployments)
- [Slurm and resource scheduling](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Slurm-and-resource-scheduling)
- [Storage postgresql and recovery](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Storage-postgresql-and-recovery)
- [Monitoring and security operations](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Monitoring-and-security-operations)
- [Cloud portability and contribution patterns](https://github.com/nyameko/infra-hpc-qc-k8s/wiki/Cloud-portability-and-contribution-patterns)
