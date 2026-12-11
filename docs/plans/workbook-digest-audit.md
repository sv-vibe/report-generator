# Workbook digests and reference fixtures

| Digest | Writer and reader | Decision and cost |
|---|---|---|
| Staging group name | `staged_outputs` derives it from the ordered resolved paths. A retry finds the same staging directories. | Keep. Hashes path strings once per call, with zero workbook reads. |
| `exclusive.sha256` | Multi-output exclusive publication records the staged file digest before linking. Partial-creation recovery checks the inode and the current destination bytes before unlinking it. | Keep. An in-place edit preserves the inode. Normal creation hashes each of N files once for N > 1. Single-file creation and explicit overwrite hash none. Recovery reads at most one digest per surviving destination. These counts stay the same. |
| `package_sha256` | Annotation hashes sorted part names and uncompressed bytes, omitting the fingerprint attribute itself. Metadata readback validates the envelope and recomputes the fingerprint before trusting workbook identities. | Keep one hash pass per annotation and one per annotated readback. For N ZIP members, annotated readback now inflates N members, down from N + 3. It reuses both package manifests and the identity XML. An unannotated file still requires only the two manifests. |

| Fixture | Bytes before and after | Reader and behavior retained |
|---|---:|---|
| `legacy-characterization.json` | 129,991 | `test_legacy_characterization` compares the public signatures, CLI, defaults, input normalization and developer workbook contents and layout across four class populations. |
| `business-golden.json` | 118,326 | `test_generated_workbook_matches_the_template` compares the generated business workbook to independently captured template values and formats, with explicit exceptions for intentional changes. |
| `business-verdict-excluded.json` | 24,629 | Four cases in `test_business_verdict_and_excluded_sheets_equal_the_previous_builder` check the verdict and excluded classes across shared, disjoint, asymmetric and empty populations. The populated template alone cannot exercise those four cases. |

An instrumented read of the 16-member reference workbook made 19 ZIP reads before the change and 16 afterwards.

The three fixtures retain all 272,946 bytes. None is read by production code.
