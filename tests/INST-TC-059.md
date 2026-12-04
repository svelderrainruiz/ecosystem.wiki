# INST-TC-059

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-059.
- **Level:** L0, L2
- **Requirements:** 103
- **Precondition:** Clean PC, no stored signer, a standard account; L0: `tests/test_installer_signerpage.py`
- **Steps:** Double-click the installer; type a malformed value, then the published fingerprint; answer No once (new run), then Yes; go on to the administrator prompt and accept it
- **Expected result:** The signer fingerprint page is the first page; a malformed value shows a box naming the problem and keeps the page; No ends with exit code 3 and stores nothing; Yes stores the fingerprint; the elevated copy asks nothing again; a given malformed fingerprint, a silent run and the elevated copy without one still exit 3
