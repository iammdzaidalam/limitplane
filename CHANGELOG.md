# Changelog

## Unreleased

- Kubernetes operator tested on a real kind cluster: chart RBAC, CRD schema,
  status, failover and shared usage. This runs in CI too.
- README rewritten in plain words, with a link to the landing page.

## 0.1.0 (10 Nov 2026)

First release: binaries for Linux, macOS and Windows, a Helm chart and
checksums.

- Per-route request costs, short-term burst limits and monthly quotas per plan.
- Shared limits across copies through Redis or Redis Cluster, with a degraded
  local mode when Redis is down, or `--fail-closed`.
- Bans by IP or range, from the dashboard or from autopilot, shared across
  copies.
- XDP fast path that drops banned and flooding clients in the NIC driver.
- Live dashboard and a Kubernetes operator.
