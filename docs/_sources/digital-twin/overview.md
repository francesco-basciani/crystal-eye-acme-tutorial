# A photon reaches Crystal Eye

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 01
:::

:::{container} ce-page-lead
A photon reaches Crystal Eye. What will the detector record? Follow this question from the source to the saved data, then explore a burst in the interactive simulator.
:::

:::{figure} ../figures/detector-geometry.png
:alt: Segmented Crystal Eye detector geometry from the supplied workshop material
:width: 85%

Crystal Eye geometry from the supplied workshop material. The configuration of each simulation must be checked separately.
:::

## The same input can lead to different results

Imagine a gamma-ray photon with an energy of **1 MeV** arriving from above the detector. It may miss the crystals, pass through them, leave part of its energy, or leave all of its energy. It can also move from one crystal to another.

A simulation helps us study these possible results and how often they occur. We choose the starting conditions and inspect the output instead of assuming that every photon becomes a useful event.

:::{admonition} Think before you continue
:class: tip
Will every generated photon leave exactly 1 MeV in the crystals? Give one reason why the answer could be no.
:::

## Follow the lesson

| Step | The question we will answer |
| :--- | :--- |
| **1 · A photon** | What could happen when a photon reaches the detector? |
| [**2 · Why simulate?**](why-simulate.md) | How does the detector turn a source into counts? |
| [**3 · The model**](model.md) | What do geometry, materials and physics contribute? |
| [**4 · One event**](one-event.md) | How do interactions become saved data? |
| [**5 · Run a trial**](simulator.md) | What can we change and observe in the browser? |
| [**6 · Read the result**](read-results.md) | What do the plots and counts actually mean? |
| [**7 · Check with data**](validation.md) | What connects a model to a real detector? |
| [**8 · Your next test**](next-test.md) | Which small experiment would you try next? |

## Two tools, two views

**Prepared Geant4 runs** show energy deposited by individual photons in the CESimulation detector model. We use 1 MeV and 511 keV examples to explain interactions and output tables.

**The browser simulator** brings together orbital replay, modelled background and a burst response. We use it to inspect a count excess and a direction estimate. Opening that page does not launch a new Geant4 transport run.

Measurements are needed to check how well these models describe the real instrument.

:::{admonition} Indicazione per il relatore
:class: dropdown
Mostra la geometria e parti dalla domanda sul singolo fotone. Lascia rispondere una persona. Non aprire ancora il simulatore. Le note italiane espandibili sono istruzioni per te.
:::
