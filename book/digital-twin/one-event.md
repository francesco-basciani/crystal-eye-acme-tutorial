# The feedback loop

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 04
:::

:::{container} ce-page-lead
Measurements and digital state → approve and act → observe again → update the state or review the model.
:::

## 4.1 Measurements and digital state

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/crystal-eye-feedback-loop-mobile.svg"><img src="../_static/digital-twin/crystal-eye-feedback-loop.svg" alt="Complete conceptual Crystal Eye loop: new measurements update the Digital Twin; people compare and decide; an approved action changes real operation; new measurements verify the effect. Model correction is a separate reviewed path."></picture><p class="ce-dt-caption">Complete conceptual loop. The current Crystal Eye demonstration uses replayed context and modelled responses; live detector measurements and physical-command links are not demonstrated.</p></div>

Information from the real system reaches the twin. A decision informed by the model leads to a real intervention. Records and new observations then come back to update the twin.

In the engine example, measurements and records describe its current condition and history. Keep the source, time and configuration clear. They update the **digital state**: what the software currently knows about this engine.

Use the model to explore a possible future use or assess a maintenance option. Ask what behaviour to expect under those conditions. This is an expectation to review, not a promise that the model can predict every problem.

## 4.2 Approve and act on the real system

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/crystal-eye-feedback-loop-mobile.svg"><img src="../_static/digital-twin/crystal-eye-feedback-loop.svg" alt="Complete conceptual Crystal Eye loop: new measurements update the Digital Twin; people compare and decide; an approved action changes real operation; new measurements verify the effect. Model correction is a separate reviewed path."></picture><p class="ce-dt-caption">Complete conceptual loop. The current Crystal Eye demonstration uses replayed context and modelled responses; live detector measurements and physical-command links are not demonstrated.</p></div>

Engineers review the evidence and decide what to do. Technicians carry out any approved inspection or maintenance on the **real engine**. This is the physical return path. It can involve people; it does not have to be an automatic command.

A recommendation on screen does not mean that maintenance has happened. Record **what was actually done**, to which engine and when. If a part or setting changed, update that information too.

## 4.3 Observe again

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/crystal-eye-feedback-loop-mobile.svg"><img src="../_static/digital-twin/crystal-eye-feedback-loop.svg" alt="Complete conceptual Crystal Eye loop: new measurements update the Digital Twin; people compare and decide; an approved action changes real operation; new measurements verify the effect. Model correction is a separate reviewed path."></picture><p class="ce-dt-caption">Complete conceptual loop. The current Crystal Eye demonstration uses replayed context and modelled responses; live detector measurements and physical-command links are not demonstrated.</p></div>

Collect **new observations**. Compare them with the expectation for the corresponding time and operating conditions. Do not compare a prediction about future use with a reading from before the intervention.

The cycle is: **observe → explore possible outcomes → review → intervene on the real system → record → observe again**. The new information brings the digital state up to date.

## 4.4 Update the state or review the model

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/crystal-eye-feedback-loop-mobile.svg"><img src="../_static/digital-twin/crystal-eye-feedback-loop.svg" alt="Complete conceptual Crystal Eye loop: new measurements update the Digital Twin; people compare and decide; an approved action changes real operation; new measurements verify the effect. Model correction is a separate reviewed path."></picture><p class="ce-dt-caption">Complete conceptual loop. The current Crystal Eye demonstration uses replayed context and modelled responses; live detector measurements and physical-command links are not demonstrated.</p></div>

Updating the state is different from changing the model. A maintenance record or new reading updates what we know about the engine. Changing how the model describes behaviour needs a separate reason, review and check. [NIST's human-centred update framework](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=936651) discusses review of model and data problems.

If observations differ from expectations, investigate the data, the conditions and the assumptions. Do not change the model just to make the values look equal.

For Crystal Eye, this is a **complete conceptual workflow**. The current demonstration uses replayed context and modelled responses. It does not demonstrate live detector measurements or physical commands to an instrument.
