# Register an existing VMaaS workload cluster at runtime

| Field | Value |
|-------|-------|
| Author(s) | OSAC PRD review eval |
| Jira | [OSAC-7828](https://redhat.atlassian.net/browse/OSAC-7828) |
| Date | 2026-11-29 |

## Problem Statement

Today, a Cloud Provider Admin configures the VMaaS workload cluster during
OSAC installation. Providers that later prepare a dedicated cluster must
rerun installation to use it, delaying tenant VM capacity and adding
operational work unrelated to the new cluster.

## In Scope

- The initial release covers provider-admin registration of one prepared
  OpenShift Virtualization cluster as the VMaaS target at runtime, including
  a cluster outside ACM; tenants do not select a cluster.
- Registration checks connectivity and access and shows actionable errors.
- Credential updates take effect without reinstalling OSAC.
- The UI and CLI route registration through the workload-cluster API.

## Out of Scope

- Provisioning or preparing the cluster, adopting existing VMs, multiple
  targets, and replacing a registered target.

## User Stories

### Cloud Provider Admin

- As a Cloud Provider Admin, I want to register an existing prepared VMaaS
  cluster after installation so that I can expand tenant VM capacity without
  rerunning OSAC installation.
- As a Cloud Provider Admin, I want to see whether registration is usable and
  what access or connectivity problem blocks it so that I can correct the
  problem before tenant VM requests fail.
- As a Cloud Provider Admin, I want to update credentials for the registered
  cluster so that expired credentials do not interrupt tenant VM operations.

## Assumptions

- The provider supplies a prepared OpenShift Virtualization cluster.
