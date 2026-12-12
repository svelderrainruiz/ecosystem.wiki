# INST-TC-008

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-008.
- **Level:** L1
- **Requirements:** 009, 010
- **Precondition:** PATH without Git, then without the container engine; then a Git and an engine whose `--version` fails, hangs or prints output that cannot be decoded
- **Steps:** Run the build and the check
- **Expected result:** Tool named as missing; nothing installed; present tools only reported; a version that cannot be read is reported as `version unknown` within the short timeout, and the check and the build go on without a traceback
