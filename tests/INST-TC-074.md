# INST-TC-074

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-074.
- **Level:** L0, L2
- **Requirements:** 120
- **Precondition:** `tests/test_filing.py` (`Inventory`, `Setup`); a fake registry with serials (shaped and recorded, and an NI-shaped one in lower case that no registry value records), a licence key, licence keys and serials in lower and mixed case, lower-case commits, digests and uuids, owners, short and long account names, an account and a recorded value named `redacted`, a person's relocated profile whose folder has a system name (`Public`, `Default`) beside service profiles, and profile paths, relocated ones, forward-slash and mixed-separator ones and names with doubled spaces included
- **Steps:** Run the setup; search all three files; redact a receipt whose kit values contain a short account name; redact text already redacted; at L2, search them for the Sandbox account name and `C:\Users\`
- **Expected result:** No serial, licence key (in any case), installation id, owner, account name or user-profile path appears in the receipt or the inventory, the kit's own values (reason codes, names, lower-case hex commits, digests and uuids) are unchanged, and redacted text redacted again is unchanged
