# Why we need a simulation

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 02
:::

:::{container} ce-page-lead
To understand a signal, we need to understand how the detector responds to incoming particles.
:::

## From a source to useful counts

Crystal Eye is a detector concept for studying gamma rays, including short events such as gamma-ray bursts. We want to know whether extra counts come from a source, what its spectrum looks like, and where it is in the sky.

Even if we know the source spectrum, we still need to ask how many photons will produce useful events. The answer depends on photon energy, arrival direction, the detector materials and the rules used to accept an event.

:::{container} ce-dt-path
**Source → detector interactions → recorded signals → selected events**
:::

## Why direction matters

A photon arriving from the side can cross a different amount of material from a photon arriving from above. It may meet a support before reaching a crystal. The pattern of energy left in the detector can therefore change with direction.

In the browser simulator, the orbital view puts this question in context: where is the source relative to the detector, Earth, Sun and Moon? The per-pixel view shows how the modelled response is distributed across the instrument.

## Change one setting at a time

Change the energy while keeping the source geometry fixed. Or change the burst intensity while keeping its direction and duration fixed. Make a prediction before running, then compare the results.

The detector's physical area alone does not tell us the rate of selected events. The **effective area** describes how an incoming photon flux becomes that rate. To calculate it, we must define which events we accept. A nonzero crystal deposit is only a first, simpler condition.

:::{admonition} Discuss
:class: tip
What could make a photon leave only part of its energy in the detector?
:::

:::{admonition} Indicazione per il relatore
:class: dropdown
Resta sulla figura del rivelatore. Indica un possibile ingresso dall’alto e uno laterale. Sono esempi a voce: non modificare l’orbita durante questa spiegazione.
:::
