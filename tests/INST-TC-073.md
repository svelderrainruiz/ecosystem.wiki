# INST-TC-073

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-073.
- **Level:** L0, L3
- **Requirements:** 119
- **Precondition:** `tests/test_filing.py` (`Inventory`, `Setup`); at L3, the operator's PC
- **Steps:** Build the inventory from two copies and a fake uninstall registry; check it; check documents with one fault each (including a component or `metadata.component` whose `type` is not a string); at L3, run `python -m filing validate` on the written file
- **Expected result:** Subjects are 2, 2, then 3 for each program, then 4; the copies carry their commit and purl and the kit its sha256; each fault is found; at L3 the check prints nothing
