# Run a small experiment

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 05
:::

:::{container} ce-page-lead
Watch the background fluctuate, inject one burst, and compare the estimated direction with the direction you supplied.
:::

## Predict before you run

Keep the burst direction, duration and other settings fixed. Change only its intensity between two trials. Will a weaker excess be harder to see? Will its direction estimate change in the same way?

This browser exercise uses orbital replay and modelled counts. The separate [prepared Geant4 comparison](read-results.md) changes photon energy from 1 MeV to 511 keV. These are different experiments with different controls.

<a class="ce-dt-launch" href="https://francesco-basciani.github.io/crystal-eye-simulator/" target="_blank" rel="noopener">Open the simulator in a full tab ↗</a>

## Run one trial

1. Select **Start simulation**. In **Adaptive Background Analysis**, select **Simulation** and watch a few bins before injecting a burst.
2. In the burst controls, set a direction and intensity, then select **Generate burst**. Use the upper plot to inspect the counts and the lower plot to compare the excess with the background fluctuations.
3. Open **Burst Direction Reconstruction**. Compare the reconstructed right ascension and declination with the injected coordinates. Record the angular separation.
4. Let the burst finish. Change only the intensity and repeat. Compare the count excess and the angular separation as two separate outcomes.

:::{admonition} Cosa mostrare durante la demo
:class: dropdown
Apri il simulatore in una scheda intera. Mostra prima il fondo, poi i controlli dell’iniezione. Fai prevedere al pubblico l’effetto di un cambio di intensità. Mostra conteggi e ricostruzione separatamente. Per confrontare 1 MeV e 511 keV torna alla pagina successiva: non cercare questi parametri nel simulatore orbitale.
:::

<div class="ce-simulator-embed">
  <iframe src="https://francesco-basciani.github.io/crystal-eye-simulator/" title="Interactive Crystal Eye orbital and burst simulator" loading="lazy" allowfullscreen></iframe>
</div>

## Record what changed

| Trial | Direction and duration | Intensity | Count excess | Angular separation |
| :--- | :--- | :--- | :--- | :--- |
| First | Record your settings | Record your setting | Describe what you saw | Read the panel |
| Second | Keep the same settings | Change this setting | Compare with the first trial | Read the panel again |

The browser centroid uses expected pixel responses at the selected peak frame. This differs from fitting a noisy measured pixel map. The [detection and localization explanation](detection-localization.md) describes the calculation and its limits.

:::{admonition} Indicazione per il relatore
:class: dropdown
Se la demo non è disponibile, usa gli spettri e i dati preparati nella pagina successiva. Dichiara che provengono da run Geant4 separati, non dalla riproduzione di un burst nel browser.
:::
