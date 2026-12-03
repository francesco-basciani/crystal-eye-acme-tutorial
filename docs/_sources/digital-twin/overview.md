# What is a Digital Twin?

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 01
:::

:::{container} ce-page-lead
A Digital Twin is a digital representation of a particular system. Data help us check it, update it and use it to answer questions about that system.
:::

## One aircraft engine and its own Digital Twin

Imagine two engines of the same design. They have different flight histories and operating conditions. We want to understand **how this particular engine might behave next**, and assess maintenance options before intervening.

**Sensors show what is happening now.** The Digital Twin combines measurements, the history of that engine and a model to explore possible future behaviour. Engineers use the evidence to decide what to inspect or maintain on the real engine.

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/engine-and-twin-mobile.svg"><img src="../_static/digital-twin/engine-and-twin.svg" alt="An individual aircraft engine sends measurements and history to its Digital Twin. The model explores future behaviour and maintenance options. Engineers approve a real intervention; its record and new measurements update the twin."></picture><p class="ce-dt-caption">Simplified teaching workflow: measurements and engine history support predictions; engineers decide on real maintenance; the maintenance record and new observations update the twin. No engine measurements or forecasts are presented here.</p></div>

This is a real application area: [Rolls-Royce describes using engine Digital Twins](https://www.rolls-royce.com/innovation/digital/digital-twin.aspx) to support maintenance schedules based on the conditions of individual engines. Our diagram simplifies the idea; it is not a description of their internal software or maintenance procedure.

The useful question is: **“What might happen to this engine, and which intervention should we assess before acting?”** An alarm alone does not require a Digital Twin. The value here is the model tied to the history and condition of one specific engine.

## The idea in plain words

For this lesson, use three questions:

- **What real system are we talking about?** Give it a clear identity.
- **What information connects it to the digital representation?** Know the source and time of the data.
- **How does a decision return to the real system?** Experts carry out an approved intervention, then record it and check new observations.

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
Parti dal motore d’aereo. Spiega la differenza tra vedere il presente e valutare cosa potrebbe succedere a quel preciso motore. La manutenzione decisa dai tecnici è il ritorno al sistema reale; dati e registro dell’intervento aggiornano il gemello. Non serve spiegare il funzionamento del motore.
:::
