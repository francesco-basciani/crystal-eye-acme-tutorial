# What is a Digital Twin?

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 01
:::

:::{container} ce-page-lead
A Digital Twin is a digital representation of a particular system. Data help us check it, update it and use it to answer questions about that system.
:::

## A water tank and a pump

Imagine a water tank filled by a pump. A sensor measures the water level. Its Digital Twin holds the latest reading, the pump state and a model that helps us explore the effect of a possible pump action.

There are **two directions**. Measurements update the digital state. An approved decision returns to the real pump and changes what the physical system does. A **new measurement** then shows what actually happened and updates the twin again.

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/tank-and-twin-mobile.svg"><img src="../_static/digital-twin/tank-and-twin.svg" alt="A water tank and pump exchange measurements and approved pump actions with a Digital Twin. New measurements verify the physical effect and refresh the digital state."></picture><p class="ce-dt-caption">Illustrative example: the approved action changes the real pump; the next sensor reading brings the result back to the digital side. No measured tank data are presented.</p></div>

The full cycle is: **measure → explore an action → approve and apply it → measure again → compare and update**. Sending a command is not enough: we must check its effect on the real tank.

## The idea in plain words

For this lesson, use three questions:

- **What real system are we talking about?** Give it a clear identity.
- **What information connects it to the digital representation?** Know the source and time of the data.
- **How does a decision return to the real system?** Apply an approved action, then measure its effect and update the digital state.

This is a teaching explanation, not a claim that one formal definition covers every Digital Twin. [NIST's introduction](https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8356.pdf) discusses representations, state and the connection with real-world systems.

## Our route through the lesson

| Step | Question |
| :--- | :--- |
| **1 · The idea** | What is a Digital Twin? |
| [**2 · The purpose**](why-simulate.md) | What does it help us understand? |
| [**3 · The connection**](model.md) | What links the real and digital sides? |
| [**4 · The feedback loop**](one-event.md) | How can new information lead to an improvement? |
| [**5 · Crystal Eye**](simulator.md) | What can we explore in this demonstration? |
| [**6 · Evidence**](read-results.md) | Which values were observed and which were predicted? |
| [**7 · Keeping it useful**](validation.md) | How do we check changes over time? |
| [**8 · Your explanation**](next-test.md) | Can you describe the whole idea without equations? |

:::{admonition} Indicazione per il relatore
:class: dropdown
Parti dal serbatoio e dalla pompa. Indica entrambe le frecce: la misura aggiorna lo stato digitale; il comando approvato cambia la pompa reale. Chiudi il giro con una nuova misura. Non servono formule o numeri.
:::
