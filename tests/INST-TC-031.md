# INST-TC-031

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-031.
- **Level:** L2
- **Requirements:** 036, 091 to 094
- **Precondition:** After local-only is released; a standard user and an account without the service log-on right; a PC with a GitHub runner installed
- **Steps:** Run the GitLab mode with a fake authentication token; run it again on the PC with the GitHub runner
- **Expected result:** Install step runs only after the administrator prompt; service runs under the dedicated virtual service account (D-R6-13); missing log-on right gives a typed error; the token is only in the runner's configuration file in the install folder; on the PC with the GitHub runner the mode is refused with a plain reason and nothing changes
