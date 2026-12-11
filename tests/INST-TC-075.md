# INST-TC-075

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-075.
- **Level:** L0, L2
- **Requirements:** 121
- **Precondition:** `tests/test_filing.py` (`Setup`)
- **Steps:** Run the setup twice; install VS Code and Node, then run again; then damage `filing.json`, add one program and run again; at L2, run the kit twice
- **Expected result:** The second run leaves the bytes and modification times of all three files unchanged and clones, fetches, checks out and installs nothing; the run after an install leaves the files unchanged too; the repair rewrites `filing.json` and the inventory and leaves the unchanged receipt alone
