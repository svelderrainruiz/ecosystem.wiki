# INST-TC-069

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-069.
- **Level:** L0, L2
- **Requirements:** 114, 115
- **Precondition:** `tests/test_filing.py` (`Setup`, `NsisScript`); at L2, Windows Sandbox
- **Steps:** Run the setup on a fake machine without VS Code and Node; read `filing.nsi`; at L2, run the kit, then install LBA as the user
- **Expected result:** VS Code is installed with its silent arguments, Node with `msiexec /qn ALLUSERS=1` and Git for Windows with its silent arguments when no Git is found, each from its pin; no `code --install-extension` or `--list-extensions` call is made and the receipt's extension is `skipped`; the script asks for administrator rights and works for all users; nothing installs an NI product
