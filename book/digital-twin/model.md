# What we put in the model

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 03
:::

:::{container} ce-page-lead
A useful test needs a source, a detector, physics models and a clear way to save the result.
:::

| Part | What it describes |
| :--- | :--- |
| **Source** | Particle type, energy, starting position and direction |
| **Geometry** | Shape, size and position of crystals, shielding and supports |
| **Materials** | What each part is made of, with its density and composition |
| **Physics** | Models used to follow particles and their interactions |
| **Output** | Quantities saved for later checks and analysis |

## The prepared Geant4 example

The CESimulation checkout used for our prepared runs selects geometry **V2R8**, with **126 pixels**, **GAGG upper crystals** and **LYSO lower crystals**. Plastic scintillator is used for anticoincidence, and other materials form the surrounding structure. These are the settings of this code version; an image from another design stage does not establish them.

A support can change a photon's energy or direction before it reaches a crystal. Sizes, materials and units matter as well as the shape.

## What Geant4 does

Geant4 follows particles through matter using the chosen physics models. For our 1 MeV example, Compton scattering and photoelectric absorption help explain the deposits. An interaction can create secondary particles, which the program follows as well.

We do not choose a separate path for each photon. We set the starting conditions and let the calculation follow the event.

## A deposit is one step in a measurement

A real detector must turn deposited energy into light and then an electronic signal. Thresholds, calibration and energy resolution affect the recorded result. The prepared energy plots do not add a measured energy-resolution model or a full electronics response.

The browser demonstration works with its modelled response and count stream. It provides another view of the instrument, rather than a live display of individual tracks from these Geant4 runs.

Source configuration: [CESimulation detector construction at the recorded commit](https://github.com/ritabrata-s/CESimulation/blob/52bf8e89c405bb5e76bd4bffb19764a1bc2ab150/src/geometry/CrystalEyeDetectorConstructionV2.cc). See the [reference notebook](geant4-reference.ipynb) for run provenance.

:::{admonition} Indicazione per il relatore
:class: dropdown
Indica cristalli e strutture sulla figura iniziale. Spiega sorgente, geometria, materiali e fisica con parole semplici. Non aprire classi C++ o log di compilazione.
:::
