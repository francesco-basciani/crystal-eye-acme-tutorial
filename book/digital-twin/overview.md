# What is a Digital Twin?

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 01
:::

:::{container} ce-page-lead
A Digital Twin is a digital representation of a particular system. Data help us check it, update it and use it to answer questions about that system.
:::

## Digital Model, Digital Shadow, Digital Twin

Start with **how information moves** between the real system and its digital representation. The distinction below follows the data-integration classification reported in [Eckhart and Ekelhart, section 2.1.2 and Table 1](https://publications.sba-research.org/publications/2019%20-%20MEckhart%20-%20Digital%20Twins%20for%20CPS.pdf#page=6), following Kritzinger and colleagues.

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/model-shadow-twin-mobile.svg"><img src="../_static/digital-twin/model-shadow-twin.svg" alt="Data-integration classification: Digital Model has manual exchange in both directions; Digital Shadow has automatic real-to-digital exchange and manual return; Digital Twin has automatic exchange in both directions."></picture><p class="ce-dt-caption">One classification by data integration. Solid arrows mean automatic exchange; dashed arrows mean manual exchange. Automatic exchange does not mean that people lose control of decisions.</p></div>

- **Digital Model:** a digital representation with no automatic exchange with the real system. People transfer the information.
- **Digital Shadow:** real-system data automatically update the representation. The return is manual.
- **Digital Twin, in this classification:** automatic exchange in both directions. Decisions can still require human approval.

The distinction concerns **data exchange**, not the quality of a 3D image or the ability to predict. A Model or Shadow can also support predictions.

### Where people fit into the loop

Our engine example below shows a **human-mediated workflow**: experts decide and technicians perform maintenance. This illustrates the physical feedback loop; it does not document all the automatic links required by the strict classification above. When describing a system, name the definition you use and show which connections actually exist.

For **Crystal Eye**, the current demonstration uses replayed context and modelled responses. It establishes neither a live automatic detector-data link nor an automatic return to a physical instrument.

:::{admonition} Another useful term: Digital Thread
:class: dropdown
A **Digital Thread** links information across a system's life: design, versions, observations and maintenance records. It helps us follow where information came from and what changed. It is not a fourth category in the exchange-direction classification. See [Eckhart and Ekelhart, section 2.2](https://publications.sba-research.org/publications/2019%20-%20MEckhart%20-%20Digital%20Twins%20for%20CPS.pdf#page=8).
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
Parti dalle tre definizioni e segui le frecce. Specifica che la classificazione riguarda lo scambio automatico dei dati. Poi passa al motore d’aereo. Spiega la differenza tra vedere il presente e valutare cosa potrebbe succedere a quel preciso motore. La manutenzione decisa dai tecnici è il ritorno al sistema reale; dati e registro dell’intervento aggiornano il gemello. Non serve spiegare il funzionamento del motore.
:::
