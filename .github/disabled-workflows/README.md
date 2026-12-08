# OpportunityOS GitHub Actions hibernation

On 2026-12-08 the owner requested that every OpportunityOS workflow be disabled. All 30 workflow definitions (including the previously paused FR-007 observability workflow) are preserved byte-for-byte in this directory outside GitHub Actions' discovery path. The default branch contains no executable workflow definitions.

To resume, move only explicitly desired YAML files back into `.github/workflows/` on the default branch. Review schedules, credentials, costs, data freshness, backup safety caps and release gates before restoration. See `FR007-CLOUD-OBSERVABILITY.md` for the outstanding backup incident. Historical branches and external schedulers are not changed by this archive.

No application code, database records, credentials, or external infrastructure were modified. No hosted CI run was requested.

## Definitions archived on 2026-12-08

- `fr006-live-evidence.yml`
- `fr007-cloudflare-staging-deploy.yml`
- `fr007-codex-founder-activity-correction-live.yml`
- `fr007-current-readiness-launcher.yml`
- `fr007-due-source-overnight-catchup.yml`
- `fr007-encrypted-backup.yml`
- `fr007-final-runtime-closure.yml`
- `fr007-founder-staging-ready.yml`
- `fr007-hosted-bootstrap.yml`
- `fr007-hosted-data-plane-proof.yml`
- `fr007-hot-evaluation-capacity-reclaim.yml`
- `fr007-incremental-source-bootstrap.yml`
- `fr007-integration-state-regenerator.yml`
- `fr007-orphan-deadletter-recovery.yml`
- `fr007-overseer-hosted-launch.yml`
- `fr007-portability-proof.yml`
- `fr007-reliability-proof.yml`
- `fr007-runtime-takeover-proof.yml`
- `fr007-storage-v2-postgres.yml`
- `fr007-storage-v2-representative-source.yml`
- `fr007-worker-drain.yml`
- `fr007-zero-dollar-readiness.yml`
- `fr008-w75-live-deploy.yml`
- `guard.yml`
- `heartbeat.yml`
- `mirror.yml`
- `oci-runtime-smoke.yml`
- `state.yml`
- `test.yml`
