# A virtual instrument as software

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 01
:::

:::{container} ce-page-lead
How do we turn an instrument model into software that we can explore, test and explain?
:::

## The question for this session

A physicist provides a model of the instrument. We need software that accepts inputs, runs the model, displays the result and keeps enough information to understand what happened.

Our focus is the **software around the model**: how the parts connect, how data move between them, and how we check that the result can be trusted. The physics chapters provide the detailed detector background.

:::{figure} figures/software-flow.svg
:alt: Four software responsibilities: configuration, model, analysis and interface

Four responsibilities to keep clear when reading the application. This is a conceptual view, not a diagram of separate deployed services.
:::

## Follow the lesson

| Step | Software question |
| :--- | :--- |
| **1 · The virtual instrument** | What does the application help us do? |
| [**2 · Why build it?**](why-simulate.md) | What do we gain from controlled experiments? |
| [**3 · Components**](model.md) | What is each part responsible for? |
| [**4 · Data flow**](one-event.md) | How does an input become a result? |
| [**5 · A scenario**](simulator.md) | How do we run a fair comparison? |
| [**6 · Trace the output**](read-results.md) | Can we explain where a result came from? |
| [**7 · Tests and evidence**](validation.md) | What do our checks establish? |
| [**8 · The next experiment**](next-test.md) | How would we turn a question into a test? |

## Two tools we will keep separate

**The browser simulator** brings together orbital replay, modelled background and a burst response. We use its interface to run a scenario and inspect the output.

**The prepared Geant4 example** starts with saved simulation data. A small Python notebook reads those files, checks them and draws plots. It is an optional example of a reproducible data workflow; it does not run Geant4 in the browser.

Both help us ask the same software question: can someone else understand the inputs, the processing and the result?

:::{admonition} Indicazione per il relatore
:class: dropdown
Mostra lo schema software e presenta il percorso della lezione. Usa il rivelatore come contesto, senza aprire una spiegazione delle interazioni fisiche. Le formule del seminario restano nella parte di fisica.
:::
