# Openspec Coverage Report

**Total Score: 94.81 / 100**

---

## Code to Spec Coverage: 34.81 / 40
  - Reference Coverage:  15.84 / 20
    - Covered via spec 'Covered Code' sections: 61 method(s)
    - Additionally covered via '// Spec:' comments: 0 method(s)
  - Spec Existence:      10.00 / 10
  - Spec Completeness:   5.00 / 5  (1/1 specs have all required sections)
  - No Orphaned Code:    3.96 / 5

### Spec Completeness Detail
  - ✓ `openspec/specs/firmware-update/spec.md`: all required sections present

## Architecture HLA Specification: 10 / 10
  - Presence of HLA Spec:             3 / 3
  - Clarity of Architecture Diagrams: 3 / 3
  - Component/Module Mapping:         2 / 2
  - Traceability to Code:             2 / 2

## Performance Specification: 10 / 10
  - Presence of Performance Spec:  3 / 3
  - Defined Performance Metrics:   3 / 3
  - Test Coverage for Performance: 2 / 2
  - Results & Validation:          2 / 2

## External Interface Specification: 10 / 10
  - Presence of Interface Spec:  3 / 3
  - Defined Inputs/Outputs:      3 / 3
  - Documentation Completeness:  2 / 2
  - Validation/Examples:         2 / 2

## Security Specification: 10 / 10
  - Presence of Security Spec: 3 / 3
  - Threat Model/Analysis:     3 / 3
  - Security Requirements:     2 / 2
  - Validation/Testing:        2 / 2

## Versioning & Compatibility: 10 / 10
  - Presence of Versioning Spec:    3 / 3
  - Versioning Scheme Defined:      3 / 3
  - Backward/Forward Compatibility: 2 / 2
  - Migration/Upgrade Path:         2 / 2

## Conformance Testing Automation and Validation: 10 / 10
  - Presence of Conformance Tests: 3 / 3
  - Test Coverage:                 3 / 3
  - Test Documentation:            2 / 2
  - Validation Results:            2 / 2

---

## Orphaned Code Methods (not covered by any spec) — 16 total
- `plugin/FirmwareUpdateImplementation.h`: `_params`
- `plugin/FirmwareUpdateImplementation.cpp`: `ss`
- `plugin/FirmwareUpdateImplementation.cpp`: `upgradeFileStream`
- `plugin/FirmwareUpdateImplementation.cpp`: `readFile`
- `plugin/FirmwareUpdateImplementation.cpp`: `timerThread`
- `plugin/FirmwareUpdateImplementation.cpp`: `writeFile`
- `plugin/FirmwareUpdateImplementation.cpp`: `if`
- `plugin/FirmwareUpdateImplementation.cpp`: `lock`
- `plugin/FirmwareUpdateImplementation.cpp`: `outfile`
- `plugin/FirmwareUpdateImplementation.cpp`: `fwFile`
- `plugin/FirmwareUpdateImplementation.cpp`: `infile`
- `plugin/FirmwareUpdateImplementation.cpp`: `versionFile`
- `plugin/FirmwareUpdateImplementation.cpp`: `file`
- `plugin/FirmwareUpdateImplementation.cpp`: `currentFileStream`
- `plugin/FirmwareUpdateHelper.h`: `logFile`
- `plugin/FirmwareUpdateHelper.h`: `guard`

---

## Run Notes

- **Previous score:** 51.22 / 100 (3.38 / 20 reference coverage, 64 orphans, 19 / 60 across the six specification categories).
- **Scope:** generated with `.github/skills/openspec-coverage/openspec_coverage.py`, with `CODE_DIRS` overridden to `plugin` because the script's default `src/include/test` does not exist in this repo. Scoring logic is unmodified.
- **Re-runs:** move this report out of `openspec/specs/` before re-running, otherwise the script counts it as a second spec that lacks Overview, Description and Requirements.

## What improved the score

1. **Covered Code (primary source):** header declarations and helper functions are now listed under the exact files where the scorer extracts them (`FirmwareUpdateImplementation.h`, `FirmwareUpdate.h`, `FirmwareUpdateHelper.h`, and the free functions in `FirmwareUpdateImplementation.cpp`). Covered methods went from 13 to 61.
2. **Architecture / Design:** component diagram, and a component-to-file mapping table.
3. **External Interfaces:** method and event tables with parameters, results and error codes, plus JSON-RPC examples.
4. **Performance:** metric table, the tests that assert the 300 s and 630 s holds, and a statement that no benchmark results exist.
5. **Security:** threat and mitigation table, plus the tests that validate input rejection.
6. **Versioning & Compatibility:** semver scheme, enum-value compatibility rule, and the migration position for the initial 1.0.0.
7. **Conformance Testing:** CI workflows, how to run tests, and how results are reported.

## Remaining orphans (16)

All remaining entries are false positives from the script's regular expression, not plugin functions: local variables and objects (`lock`, `infile`, `outfile`, `ss`, `file`, `fwFile`, `versionFile`, `timerThread`, `currentFileStream`, `upgradeFileStream`, `readFile`, `writeFile`), a `Job` data member (`_params`), the `if` keyword, and macro locals (`logFile`, `guard`). They are intentionally not listed in `## Covered Code`. A `// Spec: firmware-update` comment in the affected files would cover them, at the cost of editing source files.

## Remaining gaps

- Reference Coverage is 15.84 / 20 only because of those false positives.
- Performance and Security notes state honestly that no benchmark, audit or authorization requirement exists. The scorer awards points for keywords, so those categories read 10 / 10 although the Open Queries list these areas as unresolved.
