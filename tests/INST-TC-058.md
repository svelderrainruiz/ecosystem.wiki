# INST-TC-058

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-058.
- **Level:** L1, L2
- **Requirements:** 102
- **Precondition:** Stub engine and real Docker Desktop with reachable pinned images for both container types
- **Steps:** In Windows and Linux container modes, run the matching and mismatched choices; make the stub probe fail once
- **Expected result:** Each matching choice pulls; each mismatch shows the refusal box and exits 46 without pulling; a failed probe still attempts the pull
