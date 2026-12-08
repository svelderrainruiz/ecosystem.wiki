# INST-TC-061

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-061.
- **Level:** L0, L2
- **Requirements:** 105
- **Precondition:** `installer/pins.json` at the release's tag; the release's assets; a copy of the ZIP with one byte changed and one with a byte removed
- **Steps:** Check the CPython pin (version 3.14.4, a python.org URL of the amd64 embeddable ZIP, a size, 64 hex digits of sha256); compute the size and sha256 of the release's ZIP and of both copies; at L2, unpack the ZIP and run its `python.exe --version`
- **Expected result:** The pin is complete; the release's ZIP has the pinned size and sha256; each copy is refused; `python.exe` prints `Python 3.14.4`
