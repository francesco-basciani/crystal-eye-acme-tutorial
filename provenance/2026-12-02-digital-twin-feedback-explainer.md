# Digital Twin concept and feedback lesson

Date: 2026-12-02 (Europe/Rome). Starting tutorial revision: 683bbf6. Branch: feature/digital-twin-lesson.

## User instruction and scope

The user asked not to call this lesson/tool a simulator, to explain what a Digital Twin is using pictures and a feedback loop, and to avoid particle-physics terms such as MeV. This authorizes a plain-language teaching revision. It does not adopt a formal standard definition or alter the application architecture, scientific model, detector configuration or published application.

## Content and assets

Rewrote the eight main chapters around a real system, its digital representation, meaningful data, a conceptual feedback loop, the Crystal Eye Digital Twin demonstration, observed/predicted/chosen values, reviewed updates and a short explanation exercise. Added three original SVG illustrations with mobile layouts: an everyday room example, real/digital linking responsibilities, and a feedback loop. Room observations are illustrative; no real measurements are claimed.

The feedback image separates information flow, checked model updates and a possible approved real-system action. Both model updates and real-system actions follow human review/decision. The model-update arrow returns from People decide to Digital Twin; the dashed action arrow returns to Real system. No automatic hardware control is depicted as an implemented capability.

Moved optional detector-data and algorithm references from the Digital Twin navigation to Workshop reference without breaking their URLs. Main lesson text has no particle-energy units, formulas or Geant4 runtime terminology. The existing external URL is retained. The app's exact Start simulation button label appears only to identify the control; the lesson and launch link use Crystal Eye Digital Twin.

## Sources verified on original material

- Voas et al., NIST IR 8356, February 2025: https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8356.pdf. Read the original report sections on representations, state, definitions and temporal correspondence. Used for teaching context, not as a newly adopted normative definition.
- Denno and Kibira, A human-centered framework to update digital twins, Manufacturing Letters 37 (2023), 45–49: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=936651. Read original article, especially the update/refinement cycle and distinction between model, data and counterpart changes. No Bayesian formulation or physical model imported into the lesson.
- NASA JSTAR Digital Twins: https://www.nasa.gov/jstar-digital-twins/. Read the original agency page for a brief software-testing example. It is not evidence that Crystal Eye implements NASA's approach.

## Review and verification

Root agent implemented content/graphics, built the book and checked the rendered pages. ce_coordinator independently reviewed teaching scope and feedback-loop claims. Its recommended arrow correction was applied: reviewed model updates now leave People decide, not an unexplained automated comparison step.

Jupyter Book build with -W --keep-going succeeded. Main-page terminology/equation checks passed. Browser checks at 1440 and 390 pixels covered the lesson and reference pages: no missing images, page overflow or missing local targets. Responsive illustrations have dedicated mobile variants. Expandable Italian presenter notes remain available. No detector datasets or calculation code were changed in this revision.

## Capability boundary and publication

The Digital Twin demonstration shows replayed orbital context and modelled responses. A live detector-data connection and a full physical feedback loop are not demonstrated. Images explain a conceptual workflow and are labelled accordingly. This work verifies teaching artifacts and software rendering; it is not DOMAIN-VALIDATED instrument performance.

Source and generated docs/ are synchronized in the local repository. No remote push or live-site publication is authorized by this content revision alone; the previous publication approval request remains pending.
