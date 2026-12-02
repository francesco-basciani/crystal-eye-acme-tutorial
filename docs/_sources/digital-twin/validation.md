# Check the model with real data

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 07
:::

:::{container} ce-page-lead
A program that runs correctly still needs to be compared with measurements.
:::

## Two different checks

**Did we run and read the model correctly?** Check source settings, units, event counts, event IDs and repeatability under the same software and random seeds.

**Does the model describe the instrument well enough?** Measure a known source under recorded conditions. Model the same test and compare the same quantities.

:::{figure} figures/model-checking.png
:alt: Conceptual workflow from a real detector and measurements to comparison and a checked model update

A workflow to build and test. This diagram does not show a measured comparison or an implemented automatic connection to hardware.
:::

## Make the comparison fair

For a calibration source, compare the peak energy, its width and the shape below it. A difference may come from the model, detector response or measurement conditions. Investigate before choosing a cause.

If one data sample is used to adjust a parameter, test the updated model with another sample or another set of conditions. Keep measurement errors and simulation uncertainty in the comparison.

## Connect the model to the instrument

For this introduction, think of the digital-twin idea as a useful link between a model and a real system. Measurements help us check the model and improve it. If the detector or its calibration changes, the model may need an update too.

Keep a record of what changed, why it changed, and which model belongs to which detector setup and data period. The useful update timescale depends on the question being studied.

The browser provides orbital replay and simulated responses. The prepared Geant4 outputs provide a separate view of particle interactions. This lesson does not demonstrate a live hardware connection, automatic calibration updates, or a validated match to real measurements.

:::{admonition} Discuss
:class: tip
The measured peak and the predicted peak are at different energies. What would you check first?
:::

:::{admonition} Indicazione per il relatore
:class: dropdown
Mostra lo schema e raccogli una o due risposte. Parla di unità, calibrazione e risposta, senza attribuire la differenza a una causa certa. Non mostrare un confronto sperimentale che non possediamo.
:::
