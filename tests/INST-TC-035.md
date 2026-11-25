# INST-TC-035

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-035.
- **Level:** L1
- **Requirements:** 040
- **Precondition:** Update with an injected failing health check: the service leaves the running state within the fixed time; in a forge mode, a fake forge that shows the runner offline
- **Steps:** Run the update in each case, then once healthy
- **Expected result:** Backup made, swap done, check fails in each failing case, backup restored, service running; the healthy update passes (in a forge mode only when the runner also shows online)
