# The feedback loop

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 04
:::

:::{container} ce-page-lead
The complete loop connects measurements, digital decisions, actions on the real system and new measurements of their effect.
:::

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/crystal-eye-feedback-loop-mobile.svg"><img src="../_static/digital-twin/crystal-eye-feedback-loop.svg" alt="Complete conceptual Crystal Eye loop: new measurements update the Digital Twin; people compare and decide; an approved action changes real operation; new measurements verify the effect. Model correction is a separate reviewed path."></picture><p class="ce-dt-caption">Complete conceptual loop for Crystal Eye. The orange return path changes real operation; new measurements verify the effect and refresh the twin. The current demo uses replayed context and modelled responses: live detector measurement and physical-command connections are not demonstrated.</p></div>

## Follow the physical return path

1. **Measure.** Read the real system and record source, time and conditions.
2. **Explore.** Update the digital state and use the model to examine a possible action.
3. **Approve and apply.** Review the choice and carry out the approved intervention on the intended real system. Record what was actually done.
4. **Measure again.** Observe the physical effect after the action.
5. **Compare and update.** Compare that new observation with the expectation for the same later situation. Refresh the digital state and review any difference.

The return path to the physical system is part of the complete cycle shown here. A changed value on the screen is not an applied action. A recommendation is not a completed intervention; new observations are needed to check the physical effect.

## The engine example, from prediction to intervention

Measurements and the engine's history update its twin. Engineers use the model to explore how that engine might behave under a possible future use, or to assess a maintenance option. This adds a prediction to the picture of its current condition.

Experts review the evidence and decide on an inspection or maintenance action. The intervention changes the **real engine**. They record what was actually done. New observations after the intervention update the digital state and help check expectations for the corresponding conditions and time.

This is a simplified workflow, not an actual engine diagnosis or maintenance instruction. A prediction can be wrong. Differences call for investigation; the model does not replace engineering judgement.

## Two different updates

**Updating the digital state** means bringing in the latest observed condition of the real system. **Updating the model** means changing how the model represents behaviour; this needs a separate reason, review and check. Human review of model and data problems is discussed in [NIST's human-centred update framework](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=936651).

Fresh observations help keep the digital state aligned with the real system. This does not guarantee perfect agreement at every instant. Keep the observation time visible and investigate differences rather than forcing the model to match.

## What this means for Crystal Eye

The diagram explains a complete conceptual connection to a physical Crystal Eye counterpart. It does not claim that such a command link is already operating. The current demonstration uses replayed context and modelled responses; live detector measurements, physical commands and verification of their real effect are not demonstrated here.

:::{admonition} Indicazione per il relatore
:class: dropdown
Segui il giro esterno completo: misura → Digital Twin → confronto e decisione → azione sul sistema reale → nuova misura. Indica il ramo tratteggiato separato: correggere il modello è un’altra operazione. Non dire che un clic nella demo comanda Crystal Eye reale.
:::
