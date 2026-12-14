# INST-TC-079

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-079.
- **Level:** L0, L2
- **Requirements:** 125
- **Precondition:** `tests/test_filing.py` (`Setup`); at L2, the fresh Windows Sandbox run of `filing/VM-TEST.md` section 1
- **Steps:** Run the setup on a fake machine without Git, with an installer that installs it, with one that fails, with one that leaves no Git, and with Git present; at L2, run the kit
- **Expected result:** Git for Windows is installed from its pin with its silent arguments and the receipt's `steps.git` is `ready`, as it is on the rerun of a machine where Git is found (`git: present`); a failed install, or one that leaves no Git, is `failed` with its reason, no copy is made (`git-missing`) and the exit code is 3; a Git that is present is never installed or replaced; at L2 the log says `git: installed`, then `git: present` on the rerun, and `steps.git` is `ready` both times
