# Detection and localization as software steps

:::{container} ce-page-lead
The two outputs answer different questions and use different inputs. Follow the processing steps without equations.
:::

## Detection asks when the burst occurred

In **Adaptive Background Analysis**, the public simulator offers a deterministic reference and a **Simulation** mode with random count fluctuations. In Simulation mode, modelled environmental components set the background level.

The processing path is:

1. Read the aggregate counts for the current time bin. The displayed bins are 0.2 seconds long.
2. Compare them with the adaptive background estimate.
3. Display counts in the upper plot and the signed difference in the lower plot.
4. Inspect the size and duration of the excursion beside the fluctuations seen before injection.

The demonstration knows the injection time and skips background updates in bins with injected signal. This is a controlled exercise; it does not demonstrate a detector that finds unknown bursts without that information.

## Localization asks where the burst came from

Open **Burst Direction Reconstruction** after the event. The public browser demo uses expected pixel responses at the selected peak frame, rather than the noisy aggregate count stream used in the detection view.

The direction calculation follows these steps:

1. Compare each pixel's total expected response with its expected background.
2. Use the positive excess to decide how strongly that pixel contributes.
3. Combine the contributing pixel directions into a centroid, a weighted average direction.
4. Convert the result into sky coordinates.
5. Compare the estimate with the known injected direction and report the angular separation.

A stronger positive excess gives a pixel more influence. The injected direction is used for the final comparison; it is not simply copied into the estimate. A direction cannot be inferred by this averaging step if there is no nonzero weighted direction to use.

## Keep the workflows separate

| Workflow | Role in the lesson |
| :--- | :--- |
| **Browser detection view** | Inspect the aggregate count stream over time |
| **Browser centroid** | Explain a direction estimate from expected pixel responses |
| **Workshop Python notebook** | Compare a pixel pattern with simulated direction templates |
| **Prepared Geant4 notebook** | Read saved event deposits and check the file-to-plot workflow |

These outputs should be interpreted with their own inputs and assumptions. Shared context does not make the processing paths identical.

[Return to the browser exercise](simulator.md) · [Return to tracing the output](read-results.md)
