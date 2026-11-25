# INST-TC-029

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-029.
- **Level:** L1, L3
- **Requirements:** 034, 066
- **Precondition:** L1: fake registrar, also a PC that already has a GitLab runner; L3: the operator's own forge
- **Steps:** Register with a typed address; repeat on the PC with the GitLab runner
- **Expected result:** Service created at L1; L3 shows the real registration; no address other than the typed one is contacted; with a GitLab runner present the GitHub mode is refused with a plain reason and nothing changes
