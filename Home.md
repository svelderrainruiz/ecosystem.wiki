# ecosystem

The requirements of the ecosystem, held by [ecosystem](https://github.com/svelderrainruiz/ecosystem): the system requirements of the ecosystem as a whole (`SYS-REQ`), and the software requirements of the Ecosystem Runner installer (`INST-REQ`), which the repository publishes as test kits. The repository also holds the claim-verification loop in `verify/`. The wiki follows the ecosystem wiki standard (`rsr/ecosystem-wiki-standard@8`), with its profile in `.wiki-profile.json` (`rsr/wiki-profile@2`). The RSR consumer kit's `wiki_generate.py` writes it from `docs/installer-spec/`: one page per installer requirement, with the specification's exact text, and one page per test case of the test plan (`INST-TC`). The system requirements specification (`syrs.md`) keeps the table format of the standard's system scope and is published as a document page. Its pages, one per system requirement, follow when the RSR consumer kit generates the system scope (repo-standards-review issue #1).

Every test page is a stub: no execution evidence is recorded for the installer requirements yet, so no installer requirement page claims that a requirement is verified, and each installer requirement's status is `specified`. The system requirements carry their own statuses in `syrs.md`: after batches 1 to 3 of ecosystem#33, the re-checks of seven rows and the DRS intake of ecosystem#52, 23 rows are `Verified`, 6 are `Partial` and 49 are `specified`, and the page `System-Requirements-Verification-Evidence` (`syrs-evidence.md`) records the evidence for each checked row. The installer specification has 104 requirements, and each has a page.

The installer specification was imported from ecosystem-control at commit `4d71a8a`, the commit that the published test kit `installer-test-4d71a8a09e98` was built from. All of the specification's files are published: the system requirements and their verification evidence, the installer requirements, the traceability matrix, the test plan, the architecture, the slice plan, the decision register, the risks and open questions, and its README.

Every page is generated from the repository's `docs/` folder on `main` by `wiki_generate.py`. Edit `docs/`, not these pages; a change made here is overwritten.

## Specifications

- [[Software-Requirements-Specification]]: 104 requirements, one page each under `software-requirements/`.
- [[Requirements-Traceability-Matrix]]: each requirement with its status and tests.
- [[Test-Plan]]: 60 test items, one stub page each under `tests/`.

## More documentation

- [[README]]: Installer framework specification
- [[Architecture]]: Installer framework: architecture
- [[Decisions]]: Installer framework: decision register
- [[DIAdem-Adoption-Program-Record]]: Program record: DIAdem adoption
- [[Risks-And-Open-Questions]]: Installer framework: risks, unverified claims and open questions
- [[RTM]]: Installer framework: requirements traceability matrix
- [[Slice-Plan]]: Installer framework: slice plan
- [[System-Requirements-Verification-Evidence]]: Ecosystem: system requirements verification evidence, batches 1 to 3 and 5
- [[System-Requirements-Specification]]: Ecosystem: system requirements specification

<!-- sections -->
- [[Architecture]]
- [[DIAdem-Adoption-Program-Record]]
- [[Decisions]]
- [[README]]
- [[RTM]]
- [[Requirements-Traceability-Matrix]]
- [[Risks-And-Open-Questions]]
- [[Slice-Plan]]
- [[Software-Requirements-Specification]]
- [[System-Requirements-Specification]]
- [[System-Requirements-Verification-Evidence]]
- [[Test-Plan]]
<!-- /sections -->
