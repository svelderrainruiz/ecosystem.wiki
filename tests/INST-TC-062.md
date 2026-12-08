# INST-TC-062

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-062.
- **Level:** L0, L2
- **Requirements:** 106
- **Precondition:** `installer/pins.json` at the release's tag; the release's wheels; npTDMS's published metadata; at L2, a clean Windows 11 VM with the release's CPython and no network
- **Steps:** Resolve npTDMS's `Requires-Dist` for CPython 3.14 on Windows amd64, recursively; compare the result with the pinned packages; compute each wheel's size and sha256, also for a copy with one byte changed; at L2, install the wheels offline into the release's interpreter, run `import nptdms`, then read each installed distribution's version with `importlib.metadata.version(...)` for npTDMS and for every pinned package of the closure, and compare each with its pin
- **Expected result:** The pinned packages are exactly npTDMS and its closure, each a `cp314`/`win_amd64` or pure-Python wheel from PyPI; each wheel has its pinned size and sha256; the changed copy is refused; the import succeeds; each installed version equals its pin, and a mismatch fails the case
