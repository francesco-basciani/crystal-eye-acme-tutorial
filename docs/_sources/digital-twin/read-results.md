# Read the plots and counts

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 06
:::

:::{container} ce-page-lead
Start with the axes. Then ask which events are included and which effects the model contains.
:::

## Energy deposits in a prepared Geant4 run

:::{figure} figures/read-the-spectrum.png
:alt: Prepared 1 MeV spectrum with full-energy peak and partial deposits marked, alongside upper and lower layer spectra

Prepared CESimulation output: 1,000 gamma rays at 1 MeV. The histograms show only nonzero crystal deposits.
:::

The horizontal axis shows deposited energy in keV. The vertical axis counts events per energy bin. Near 1,000 keV, the peak contains events that leave about the full incoming energy in the crystals included in our sum.

A photon can scatter, leave part of its energy and escape. This is one way to produce a lower deposit. The narrow peak does not measure the real detector's energy resolution.

The same photon can leave energy in both layers. The two layer curves therefore do not always count different photons. Add upper and lower values with the same event ID to find the total for that photon.

## Change the incoming energy

:::{figure} figures/energy-comparison.png
:alt: Prepared 1 MeV and 511 keV energy-deposit spectra shown with the same energy scale

Two prepared Geant4 runs, each with 1,000 photons and the same source geometry. These figures are not produced by the browser burst controls.
:::

Predict which feature should move. Then find the full-energy peaks and compare the deposits at smaller energies. These results belong to this source and detector setup.

## What does 48.4% mean?

:::{container} ce-dt-result
**1,000 generated photons · 484 nonzero crystal deposits**

**48.4%** deposit fraction in the prepared 1 MeV run.
:::

The denominator includes photons that leave no energy in the crystals. The histograms leave those zero deposits out, but the fraction must still use all generated photons.

This fraction belongs to the source plane, energy, direction and deposit rule. It does not include full science-event selection, such as anticoincidence cuts and crystal thresholds. It is **not the final detection efficiency**.

With 1,000 photons, a simple binomial estimate gives a sampling error of about **1.6 percentage points**. More photons reduce this part of the error. They do not fix wrong materials, missing structures or an incorrect response model.

## Counts and direction in the browser

The browser plots ask **when** an excess appears and **where** the estimated direction lies. Compare the excursion with the background fluctuations, then read the angular separation separately.

A clear time excess does not by itself establish an accurate direction. The browser uses a centroid of expected pixel responses; the workshop Python notebook compares pixel patterns with templates.

[Open the reproducible reference notebook](geant4-reference.ipynb) · [Read how detection and localization work](detection-localization.md)

:::{admonition} Indicazione per il relatore
:class: dropdown
Indica prima gli assi, poi picco e depositi parziali. Chiedi: “Can one photon contribute to both layer curves?” Presenta 484 su 1.000 come risultato del run preparato. Quando torni ai grafici del browser, esplicita che stai cambiando osservabile.
:::
