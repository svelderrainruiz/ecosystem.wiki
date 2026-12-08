# INST-TC-063

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-063.
- **Level:** L0
- **Requirements:** 107
- **Precondition:** The release pull request's checks; the release's assets and pins
- **Steps:** Run the licence check; run it again with one component's entry removed, and again with one required notice file removed
- **Expected result:** The check passes and names NSIS, CPython, npTDMS and NumPy, each with its licence; each removal fails the check, naming the component or the missing notice
