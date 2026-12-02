# ACME Digital Twin lesson integration

Task: ACME-DT-LESSON-20261202. Date: 2026-12-02 (Europe/Rome).

## Objective and authorization

Integrate the eight-part simple-English talk into the existing GitHub Jupyter Book section, with a coherent visual structure and Italian presenter cues. User instruction: “vai integra”. Integration is authorized. Publication approval is pending under the parent AGENTS.md; no remote push or live-site deployment is part of this execution record.

## Versions and sources

- Tutorial starting revision: d7d569b, main equal to origin/main after fetch. Working branch: feature/digital-twin-lesson. The working tree was clean before integration.
- Talk: ACME_45min_English_Speaker_Manuscript.docx and its eight-part content in the sibling ACME Tutorial workspace. The online lesson retains the argument and order, adapting the live demo to the public browser simulator.
- CESimulation source commit: 52bf8e89c405bb5e76bd4bffb19764a1bc2ab150. See the bundled reference-data/provenance.json for source ROOT filenames, original and exported CSV hashes, source geometry, units, runtime, seeds, execution checks and limits.
- Browser workflow: existing detection-localization.md and simulator.md, plus the deployed simulator HTML retrieved with curl on this date. Deployed labels Start simulation, Adaptive Background Analysis, Burst Direction Reconstruction and Generate burst were present. The sibling simulator working tree has newer unpublished UI labels, which were not used for these instructions.
- No changes were made to the simulator, Materiale, Appunti or the scientific paper.

## Implementation

Expanded book/digital-twin into eight connected main chapters. Kept the detection/localization explanation as a detailed reference. Added four figures, a small executable reference notebook, two event-level CSVs and their provenance. Updated the book introduction, table of contents, theme-compatible styles and README. Generated docs/ is synchronized from the successful book build, since Pages serves main:/docs.

The browser demo varies burst intensity with direction and duration held fixed. The 1 MeV/511 keV comparison reads separately prepared Geant4 data. It is not a new Geant4 execution in the browser. The original workshop template notebook remains separate from the browser centroid and from event-deposit analysis.

## Agents and tools

- Root agent: integration, data extraction, notebook execution, Jupyter Book build, link and browser checks.
- ce_coordinator: independent content and scope review; checked the exported CSV arrays, IDs and SHA-256 hashes against the original ROOT outputs. No substantive scientific/scope fixes requested.
- Tools: Git, Python/nbformat/nbclient/NumPy/Matplotlib/uproot, Jupyter Book 1.0.4.post1, Chrome headless via DevTools, and local HTTP preview.

## Checks and outcomes

- Jupyter Book build with -W --keep-going succeeded. No new dependencies introduced.
- CSV hashes checked. PRIMARY/TOTAL event-ID alignment, requested energies and directions, photon type, table counts and finite nonnegative crystal sums checked in the source ROOT files.
- 1 MeV: 1,000 generated photons, 484 nonzero crystal deposits. 511 keV: 1,000 generated photons, 523 nonzero crystal deposits.
- Reference notebook executed with the bundled data, checksum checks and embedded Matplotlib output.
- Browser review at 1440 and 390 pixels across all eight main chapters and the reference notebook: no page-width overflow or broken images. Local links and download targets resolve. Presenter notes are collapsed initially and can be expanded.
- Source whitespace check passed (`git diff HEAD^ --check -- book README.md provenance`). Generated HTML retains whitespace emitted by the Sphinx theme. CSV exports use LF line endings; hashes and notebook checks match the final exports.

## Limits and scientific status

VERIFIED refers to the execution, data export and numerical checks above. These checks do not constitute DOMAIN-VALIDATED instrument performance. No new detector response model, calibration result, measured resolution, hardware link or automatic data assimilation is claimed. Numerical deposit fractions describe their recorded source and detector setup and are not final detection efficiencies. Integration authorization does not replace scientific author review or publication approval.
