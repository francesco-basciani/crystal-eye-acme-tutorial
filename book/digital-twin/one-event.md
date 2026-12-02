# What happens to one photon

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 04
:::

:::{container} ce-page-lead
One incoming photon can leave energy in more than one place. Keep those deposits linked to the same event.
:::

:::{figure} figures/photon-to-data.png
:alt: Four steps from generating a photon to reading its saved event data

The path from a chosen input to a plot in the prepared Geant4 example.
:::

## Follow the event

The source creates a photon with a chosen energy, position and direction. In our prepared runs, photons start on a circular plane above the detector. That plane also covers space around the crystals, so some generated photons may never reach a crystal.

Imagine a photon that scatters in an upper crystal and gives energy to an electron. The scattered photon then reaches a lower crystal and may leave more energy there. Add the upper and lower deposits **from the same event** to find the total crystal deposit.

## Four tables, four roles

| ROOT table | What to look for |
| :--- | :--- |
| **PRIMARY** | Incoming particle: type, energy, position and direction |
| **TOTAL** | Sums for each event, including upper and lower crystal deposits |
| **ACD** | Information from the anticoincidence detector |
| **CAL** | Information about the calorimeter hits |

The event ID is the number that keeps records together. Do not combine an upper deposit from one event with a lower deposit from another.

## Check before interpreting

Check the event count, particle type, energy units, direction and event IDs. Energies in the ROOT output use **MeV**; the figures in this lesson use **keV**.

The calculation uses random numbers. Photons with the same starting energy can have different histories. Many events let us study how often the different outcomes occur. Fixed seeds help us repeat a test under the same software and run conditions.

[Inspect the prepared event data in Python](geant4-reference.ipynb)

:::{admonition} Indicazione per il relatore
:class: dropdown
Mostra lo schema e indica i quattro nomi delle tabelle. Apri il notebook dei risultati preparati se vuoi mostrare dati evento per evento. Non presentare queste tabelle come l’archivio del simulatore orbitale nel browser.
:::
