# INST-TC-060

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-060.
- **Level:** L0, L2
- **Requirements:** 104
- **Precondition:** Installed; a standard account; L0: `tests/test_installer_uninst.py`
- **Steps:** Start uninstall.exe with a window and decline the prompt; start it again and accept; run `uninstall.exe /S _?=<folder>` without administrator rights
- **Expected result:** One prompt per start; declined: one box, exit code 38, nothing removed; accepted: the elevated copy uninstalls and its exit code (0, or 40 on a leftover) is the one returned, with no second prompt; silent: no prompt, exit code 38; an exit code that cannot be read is 51
