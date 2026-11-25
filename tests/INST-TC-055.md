# INST-TC-055

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-055.
- **Level:** L2
- **Requirements:** 099
- **Precondition:** Container mode with both boxes unticked, then ticked; a fake registry
- **Steps:** Run the installer; watch the engine's pull log
- **Expected result:** No pull before both boxes are ticked; then one pull by the pinned digest, on the test PC
