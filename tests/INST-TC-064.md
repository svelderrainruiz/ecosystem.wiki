# INST-TC-064

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-064.
- **Level:** L2
- **Requirements:** 108
- **Precondition:** Clean Windows 11 VM; the release's installer and its CPython ZIP; a copy of the ZIP with one byte changed. On `main` the Runner installer installs only `program\runner.exe` and the `EcosystemRunner` service in `%ProgramData%\EcosystemRunner`, so no installed ecosystem tool runs Python yet, and this case fails until one does
- **Steps:** Install; run the ecosystem tools' interpreter with `--version`; compare its files with the ZIP's entries; run one installed ecosystem tool through its installed entry point, printing `sys.executable` and `sys.version`; uninstall, then install with the changed copy
- **Expected result:** The interpreter is in the install folder and prints `Python 3.14.4`; its files equal the ZIP's entries; the tool's `sys.executable` is that interpreter's `python.exe` in the install folder and its `sys.version` is 3.14.4; a missing entry point fails the case; the changed copy is refused before anything is installed
