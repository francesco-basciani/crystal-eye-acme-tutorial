# Design your next experiment

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 08
:::

:::{container} ce-page-lead
Turn one question into a test that someone else can understand and repeat.
:::

## Write a small test plan

1. State the question in one sentence.
2. Choose one input to change and record the other settings.
3. Predict which output should respond.
4. Run the scenario and record the result.
5. Explain the difference, including what the test cannot establish.
6. List the versions and data needed to repeat the workflow.

Try this with the [browser simulator](simulator.md). For a file-based example, use the [prepared-data notebook](geant4-reference.ipynb) and trace how a selected dataset becomes a plot.

## Questions for a software review

- Can we tell which input produced this result?
- Are field meanings and units clear between components?
- Can we separate a display issue from a data or model issue?
- Which checks would detect an unintended change?
- What would we need before connecting this workflow to a real instrument?

## What the lesson has shown

The model is one part of the system. Configuration, data handling, analysis, the interface and version records make the model usable and its results explainable.

The [workshop Python notebook](../notebook/Crystal-Eye-ACME-Python.ipynb) provides the separate scientific hands-on work on burst generation, detection and template-based localization.

:::{admonition} Indicazione per il relatore
:class: dropdown
Chiudi sullo schema software, non su una formula. Riprendi input, componenti, dati, risultati e test. Invita a proporre un piccolo esperimento ripetibile, poi lascia spazio alle domande.
:::
