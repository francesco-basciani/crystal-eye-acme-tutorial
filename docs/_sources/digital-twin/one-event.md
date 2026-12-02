# From an input to a result

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 04
:::

:::{container} ce-page-lead
Follow one piece of information through the software. Keep its meaning and identity along the way.
:::

## Follow one browser scenario

1. The user chooses burst settings.
2. The application uses those settings in the selected scenario.
3. The modelled response feeds the count view and the direction analysis.
4. The interface displays their results.
5. We record the settings and outputs before trying another scenario.

The count view and the direction estimate answer different questions and use different inputs. We will inspect that distinction during the demo.

## State is part of the experiment

**State** means the information that describes what the application is doing now: current scenario, time, settings and selected view.

If we look at a plot from one trial and settings from another, we can tell the wrong story even when both were computed correctly. Before comparing runs, check that each result belongs to the intended input.

## Identity also matters in saved data

In the optional Geant4 example, each event has an ID. The ID lets us connect records that belong to the same event. Energy deposits from different events must not be mixed.

The exported CSV files have four named columns: event ID, incoming energy, upper deposit and lower deposit. Their units are recorded with the data. This is a small example of a **data contract**: field names, meaning, units and identity.

## A short record is better than memory

| Keep | Why it helps |
| :--- | :--- |
| Scenario and settings | Explain what was requested |
| Software and data versions | Identify what produced the result |
| Output or a labelled capture | Preserve what was observed |
| Notes about limits or failures | Help someone else interpret the result |

Only record a random seed when the workflow provides one. The prepared Geant4 runs have recorded seeds; the browser controls used in this demo do not provide the same replay guarantee.

:::{admonition} Indicazione per il relatore
:class: dropdown
Nel simulatore indica impostazioni, stato e risultati. Se apri il notebook facoltativo, mostra l’ID evento come esempio di tracciabilità. Non spiegare le quattro tabelle ROOT come se fossero l’archivio del browser.
:::
