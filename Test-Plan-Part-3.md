# Installer framework: test plan (part 3 of 3)

| Id | Level | Requirements | Precondition | Steps | Expected result |
|----|-------|--------------|--------------|-------|-----------------|
| [[INST-TC-062]] | L0, L2 | 106 | `installer/pins.json` at the release's tag; the release's wheels; npTDMS's published metadata; at L2, a clean Windows 11 VM with the release's CPython and no network | Resolve npTDMS's `Requires-Dist` for CPython 3.14 on Windows amd64, recursively; compare the result with the pinned packages; compute each wheel's size and sha256, also for a copy with one byte changed; at L2, install the wheels offline into the release's interpreter, run `import nptdms`, then read each installed distribution's version with `importlib.metadata.version(...)` for npTDMS and for every pinned package of the closure, and compare each with its pin | The pinned packages are exactly npTDMS and its closure, each a `cp314`/`win_amd64` or pure-Python wheel from PyPI; each wheel has its pinned size and sha256; the changed copy is refused; the import succeeds; each installed version equals its pin, and a mismatch fails the case |
| [[INST-TC-063]] | L0 | 107 | The release pull request's checks; the release's assets and pins | Run the licence check; run it again with one component's entry removed, and again with one required notice file removed | The check passes and names NSIS, CPython, npTDMS and NumPy, each with its licence; each removal fails the check, naming the component or the missing notice |
| [[INST-TC-064]] | L2 | 108 | Clean Windows 11 VM; the release's installer and its CPython ZIP; a copy of the ZIP with one byte changed. On `main` the Runner installer installs only `program\runner.exe` and the `EcosystemRunner` service in `%ProgramData%\EcosystemRunner`, so no installed ecosystem tool runs Python yet, and this case fails until one does | Install; run the ecosystem tools' interpreter with `--version`; compare its files with the ZIP's entries; run one installed ecosystem tool through its installed entry point, printing `sys.executable` and `sys.version`; uninstall, then install with the changed copy | The interpreter is in the install folder and prints `Python 3.14.4`; its files equal the ZIP's entries; the tool's `sys.executable` is that interpreter's `python.exe` in the install folder and its `sys.version` is 3.14.4; a missing entry point fails the case; the changed copy is refused before anything is installed |


Test case count: 64. Requirement numbers from 067 up are rows split out for the singular rule or added later by operator answers; their test cases are the ones named in [[Software-Requirements-Specification]].

---

Generated from [docs/installer-spec/test-plan.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/test-plan.md) on `main`. Edit the source in the repository, not this page.

