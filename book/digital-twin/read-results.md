# Read and trace the output

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 06
:::

:::{container} ce-page-lead
A result becomes useful when we can explain what it means, where it came from and what it leaves out.
:::

## A view is not the whole system

The count plot, the direction panel and the orbital scene are different views. A change in one view does not automatically tell us what happened in another.

| View | Question to ask |
| :--- | :--- |
| **Count plot** | Which time interval and count stream are shown? |
| **Direction panel** | Which response and analysis produced this estimate? |
| **Orbital scene** | Which scenario and time provide the context? |
| **Saved-data notebook** | Which file and processing steps produced this plot? |

In the browser demo, the count stream includes random fluctuations in Simulation mode. The direction centroid uses expected pixel responses at the selected peak frame. This distinction matters when explaining the result.

## Make a result traceable

Before quoting an output, connect it to four things:

- **Input:** which scenario and settings were used?
- **Processing:** which model and analysis produced it?
- **Meaning:** what quantity is actually shown?
- **Limits:** which effects or checks are outside this result?

A screenshot is useful for communication. Settings, versions and data make it useful for investigation too.

## An example with a saved file

The optional Geant4 reference contains 1,000 generated events. In the prepared 1 MeV dataset, 484 have a nonzero crystal deposit. Some plots show only those nonzero deposits, while the file retains every event.

This is a software question about **filtering**: which records enter the view, and which remain in the source data? A plot can be correct and still be misunderstood if its filter is not clear. The count of nonzero deposits is not the final detection efficiency.

[Inspect the prepared data and code](geant4-reference.ipynb) if you want to follow this file-to-plot example. The energy spectra are reference material, rather than a physics derivation in this session.

## Explain the result before changing the display

If an output looks wrong, first check its input and processing path. Changing a colour scale or camera view does not fix a data or calculation problem.

[Follow the detection and localization steps](detection-localization.md) for a plain-language example of how two outputs use different processing paths.

:::{admonition} Indicazione per il relatore
:class: dropdown
Mostra un risultato e ricostruisci a voce input, elaborazione, significato e limiti. Se usi l’esempio dei 484 eventi, concentrati sul filtro dei dati e sull’identità del dataset, senza calcolare efficienze o errori statistici.
:::
