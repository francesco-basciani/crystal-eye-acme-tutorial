# ACME Digital Twin software engineering focus

Date: 2026-12-02 (Europe/Rome). Starting tutorial revision: 5233600. Branch: feature/digital-twin-lesson.

## User instruction and scope

“Togli da questa mia parte del Digital Twin le formule astruse....questa parte è più software engineering / computer science”. The authorized change is an editorial refocus of the Digital Twin lesson. It does not change scientific algorithms, the simulator architecture, deployment or instrument parameters. Publication approval remains pending.

## Changes

The eight main chapters now explain software responsibilities, configuration, interfaces, data contracts, state, data flow, controlled scenarios, result traceability, tests, versions and reproducibility. Added a conceptual configuration → model → analysis → interface diagram, explicitly not a diagram of separate deployed services.

Replaced the centroid formula with plain-language processing steps. Removed the binomial sampling-error derivation, calculation and displayed output from the section and optional notebook. Retained the simple example of 1,000 records and 484 nonzero deposits to explain filtering. The prepared energy spectra are optional reference material, rather than a physics derivation in the main lesson.

Public browser controls remain unchanged. The distinction between noisy browser detection counts, the expected-response centroid, the template notebook and prepared Geant4 event data is preserved. No hardware connection, automatic calibration, full scientific validation or new runtime capability is claimed.

## Verification

- Root agent: editorial revision, reference notebook execution, book build and browser checks.
- ce_coordinator: independent review of scope and scientific qualifications.
- Reference notebook executes with embedded plot and checksum/data-contract checks. Prepared CSV files and their recorded hashes are unchanged.
- No math delimiters, centroid equations or binomial-error expressions remain in Digital Twin Markdown or notebook sources.
- Jupyter Book build with -W --keep-going succeeds; generated docs/ is synchronized for the Pages source layout.
- Source whitespace and local link checks; desktop/mobile review of revised pages.

The evidence is about software execution and content consistency, not DOMAIN-VALIDATED instrument performance. The source and generated site are kept together in the local repository; no remote publication is authorized by this revision alone.
