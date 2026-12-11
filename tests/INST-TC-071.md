# INST-TC-071

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-071.
- **Level:** L0
- **Requirements:** 117
- **Precondition:** `tests/test_filing.py` (`FetchPinned`, `Pins`, `Setup`)
- **Steps:** Download a body that matches its pin, then with a wrong size, a wrong sha256 and an `http` URL, and a response truncated once and then always; run the setup with a download that fails its check
- **Expected result:** Only the matching download is kept; each mismatch deletes the file and names its reason; the `http` URL is refused; a truncated response is retried, and when it never completes the partial file is deleted and `download-failed` is raised; the failed step is in the receipt and the installer is not run
