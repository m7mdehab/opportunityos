# FR-007 cloud observability paused

Owner requested this workflow stop running on 2026-12-07. The original definition is preserved unchanged outside `.github/workflows/` to stop scheduled, push, and dispatch triggers on the default branch. Restore it only when monitoring is wanted again.

## Incident diagnosis

Run 47785189151: web, API and database connectivity passed; queue and source freshness warned; backup heartbeat failed (133 hours old, limit 26 hours). Backup run 47637926107 failed in Founder-state export with FounderStateBackupError. Read-only staging aggregate checks on 2026-12-07 found 14,879 distinct referenced/protected opportunities versus a 10,000 cap, and a conservative source-row estimate of 362,341,130 bytes versus an 8 MiB cap. Founder CV selections were a major contributor (14,859 rows). The backup guard is working as designed; do not bypass it or fabricate a heartbeat. Underlying backup remediation requires a bounded, lossless backup design and verification before restarting monitoring.

No backup, data mutation, deployment or hosted test was requested as part of this pause. Other workflow definitions are unchanged.
