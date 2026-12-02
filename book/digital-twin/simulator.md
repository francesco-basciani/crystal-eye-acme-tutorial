# Run a controlled scenario

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 05
:::

:::{container} ce-page-lead
Use the interface to change one input, observe the output and record what happened.
:::

## Make a prediction

Keep direction, duration and the other burst settings fixed. Change only intensity between two trials. Predict what might change in the count view and in the direction estimate.

<a class="ce-dt-launch" href="https://francesco-basciani.github.io/crystal-eye-simulator/" target="_blank" rel="noopener">Open the simulator in a full tab ↗</a>

## Run the demo

1. Select **Start simulation**. In **Adaptive Background Analysis**, select **Simulation** and watch a few bins before injecting a burst.
2. In the burst controls, set a direction and intensity, then select **Generate burst**. Watch how the count view changes.
3. Open **Burst Direction Reconstruction**. Compare the estimated direction with the injected direction, using the reported angular separation.
4. Let the burst finish. Change only intensity and repeat. Record the count excess and direction result separately.

This is a controlled comparison, not a guarantee of identical replay. Background fluctuations and the active scenario can also affect what you see. Record the context rather than attributing every difference to the edited setting.

:::{admonition} Cosa mostrare durante la demo
:class: dropdown
Mostra prima i controlli e lo stato attivo. Avvia la simulazione, lascia osservare il fondo e poi genera il burst. Passa dal grafico alla ricostruzione dicendo quale parte del software stai osservando. Non aprire formule o log tecnici.
:::

<div class="ce-simulator-embed">
  <iframe src="https://francesco-basciani.github.io/crystal-eye-simulator/" title="Interactive Crystal Eye orbital and burst simulator" loading="lazy" allowfullscreen></iframe>
</div>

## Keep a trial record

| Trial | Settings kept fixed | Setting changed | Output observed |
| :--- | :--- | :--- | :--- |
| First | Direction, duration and other chosen inputs | Initial intensity | Count view and direction result |
| Second | Record the same chosen inputs | New intensity | Compare the two results separately |

The public browser demo uses a noisy aggregate count stream for detection and expected pixel responses at a selected frame for its centroid direction estimate. The [software steps](detection-localization.md) explain this distinction without equations.

:::{admonition} Indicazione per il relatore
:class: dropdown
Se la pagina non si carica, continua sullo schema dei componenti e descrivi i passaggi. Puoi usare il notebook dei dati preparati come esempio separato di lettura e controllo dei file, dichiarandolo esplicitamente.
:::
