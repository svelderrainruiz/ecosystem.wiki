# INST-TC-068

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-068.
- **Level:** L0
- **Requirements:** 113
- **Precondition:** `tests/test_filing.py` (`RuntimeDetection`)
- **Steps:** Detect Node 24.24.0, 25.1.0 and 22.12.0, no Node and a hanging Node; detect Python from its PEP 514 key and with no key
- **Expected result:** The versions are recorded; Node 24 and 25 meet the minimum and 22 does not; no Node is `absent` and the hang is `timeout`; Python 3.14.4 matches the pinned minor version
