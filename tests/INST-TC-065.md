# INST-TC-065

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-065.
- **Level:** L0
- **Requirements:** 109
- **Precondition:** `tests/test_filing.py` (`BoundedRunner`, `VipmDetection`, `RuntimeDetection`, `FetchPinned`)
- **Steps:** Put `vipm.exe`, `git.exe` and `node.exe` only in a user folder on PATH; set `ProgramW6432`, `ProgramFiles`, `ProgramFiles(x86)`, `SystemRoot`, `windir` and `ProgramData` to a user folder holding VIPM, Git, Node, msiexec and the LabVIEW CLI, run the whole setup, and (on Windows) read the known folders in a child with those variables; run a child that sleeps past a 2-second limit; run a child that reads its input and prints `VIPM_NONINTERACTIVE` after the caller set it to 0; run a missing program; run the whole setup on a fake machine and list every call; download a body that sends one byte per read, each well inside the socket timeout
- **Expected result:** None of the PATH-only programs is found; no program is started from the planted folder, msiexec and the ACL PowerShell come from the System folder Windows reports, and the known folders are the same as without the variables; the sleeping child is ended at its limit and reported as timed out; the child reads empty input and sees 1; the missing program is reported, not raised; every call of the setup has a limit of at most 1800 seconds and `VIPM_NONINTERACTIVE=1`; the dripping download is ended at its deadline with `download-timeout`, the partial file is deleted and no further attempt starts
