# Explore the Crystal Eye Digital Twin

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 05
:::

:::{container} ce-page-lead
Use Crystal Eye as a concrete example of a digital representation, its context and the information we can inspect.
:::

## Start with the instrument and its context

Crystal Eye is an instrument concept for observing signals from the sky. For this introduction, you only need to recognise the instrument, its position and the information displayed around it.

:::{figure} ../figures/detector-geometry.png
:alt: Reference image of the segmented Crystal Eye instrument concept
:width: 70%

Crystal Eye instrument concept from the supplied workshop material. This reference image does not show an operational instrument connected to the demonstration.
:::

## What the demonstration shows

The Crystal Eye Digital Twin demonstration lets us explore an orbital scene, modelled responses and example events through linked views. It uses replayed context and modelled data; a live connection to detector measurements is not demonstrated here.

<a class="ce-dt-launch" href="https://francesco-basciani.github.io/crystal-eye-simulator/" target="_blank" rel="noopener">Open the Crystal Eye Digital Twin ↗</a>

## A guided tour, without physics calculations

1. **Find the instrument.** Point out its position and the surrounding scene.
2. **Start the time progression.** Observe how the scene and displayed information change. The existing start control is labelled **Start simulation**.
3. **Find the inputs and outputs.** Point to a setting and then the view that helps you inspect its effect.
4. **Introduce one example event.** Use **Generate burst** to add a brief example signal. You do not need to explain its physical units.
5. **Compare the views.** Ask what each view tells us and where its information comes from.

The goal is to explain the Digital Twin workflow. We are not measuring instrument performance or changing a hardware configuration during this tour.

:::{admonition} Cosa mostrare durante la demo
:class: dropdown
Apri la dimostrazione in una scheda intera. Mostra scena, avanzamento del tempo, un controllo e il risultato visibile. Chiama lo strumento “Crystal Eye Digital Twin”. “Start simulation” è soltanto l’etichetta del pulsante da riconoscere, non il nome della tua lezione. Non parlare di energie o unità che non servono a questa spiegazione.
:::

<div class="ce-simulator-embed">
  <iframe src="https://francesco-basciani.github.io/crystal-eye-simulator/" title="Crystal Eye Digital Twin demonstration" loading="lazy" allowfullscreen></iframe>
</div>

## Connect the tour to the feedback picture

Which information can we inspect here? What would be needed to compare it with real observations, apply an approved real-system action and check its effect? Use these questions to connect the demonstration to the [feedback loop](one-event.md), without suggesting that the full loop is already connected to hardware.

:::{admonition} Indicazione per il relatore
:class: dropdown
Se la dimostrazione non si apre, usa la figura dello strumento e torna al feedback loop. Puoi spiegare rappresentazione, dati e aggiornamenti senza avviare alcuna elaborazione scientifica.
:::
