# INST-TC-010

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-010.

- **Linked requirements, not verified here:** [[INST-REQ-013]]
- **Level:** L0
- **Requirements:** 013
- **Precondition:** Source checkout
- **Steps:** Inspect the `.nsi`, the build script and `installer/pins.json`; run the pinned makensis with a planted profile `nsisconf.nsh`
- **Expected result:** Each fixed input of [[INST-REQ-013]] is present, `-NOCONFIG` once among the pinned compile flags; no date or time macro; the planted `nsisconf.nsh` does not reach a compile with the flag (ecosystem#166)
