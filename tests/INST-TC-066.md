# INST-TC-066

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-066.
- **Level:** L0, L2
- **Requirements:** 110
- **Precondition:** `tests/test_filing.py` (`VipmDetection`); at L2, Windows Sandbox with VIPM Community and `VIPM_COMMUNITY_EDITION=1`
- **Steps:** Parse a Pro answer, a Pro answer without a valid activation code, the Community refusal (exit 6), a Community answer, no VIPM, a time-out and three malformed answers; at L2, run the kit
- **Expected result:** Only the activated Pro answer is Pro; the others are `pro-not-activated`, `community`, `absent`, `timeout` or `error`; the installation id is not in the result; at L2 the receipt says `vipm-not-pro`
