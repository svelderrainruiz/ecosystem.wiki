# INST-TC-077

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-077.
- **Level:** L0, L2
- **Requirements:** 123
- **Precondition:** `tests/test_filing.py` (`Setup`, `Pins`); at L2, Windows Sandbox
- **Steps:** List the files the setup writes; read the kit's sources; at L2, search the user profiles after the run
- **Expected result:** The setup writes exactly the receipt, `filing.json` and the inventory; no source opens `machine.cdx.json` or a VS Code `settings.json`; at L2 no `machine.cdx.json` exists and the user settings are unchanged
