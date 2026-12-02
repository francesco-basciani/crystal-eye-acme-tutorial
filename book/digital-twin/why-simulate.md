# Why build a digital twin?

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 02
:::

:::{container} ce-page-lead
A virtual instrument gives us a place to try scenarios, inspect results and ask better questions before comparing with the real system.
:::

## Make a complex system easier to explore

A detector involves geometry, position, background, a source and several analysis steps. An interactive application brings these elements into one place. A learner can change an input and see which outputs respond.

For this introduction, think of the digital-twin idea as a useful link between a model and a real system. The application shown here uses orbital replay and simulated responses. It does not demonstrate a live hardware connection or automatic updates from detector data.

## Controlled experiments

If we change several settings at once, it becomes hard to explain the result. A better experiment changes one setting and records the others.

In our demo, we keep burst direction and duration fixed and change its intensity. We first make a prediction, then inspect the count plots and direction estimate separately.

## Three useful software goals

| Goal | What it means for a learner |
| :--- | :--- |
| **Understand the state** | Know which settings and scenario are currently active |
| **Trace the result** | Connect a displayed value to its inputs and processing |
| **Repeat the experiment** | Keep the versions, data and settings needed to run it again |

A clear picture helps communication. A clear record helps us investigate mistakes. Neither replaces a comparison with real measurements.

:::{admonition} Indicazione per il relatore
:class: dropdown
Chiedi: “If I change three settings at once, can I explain which one caused the difference?” Raccogli una risposta. Non introdurre formule di area efficace o sensibilità.
:::
