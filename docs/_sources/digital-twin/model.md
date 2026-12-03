# What connects the real and digital sides?

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 03
:::

:::{container} ce-page-lead
The connection needs an identifiable system, meaningful data and a model suited to the question.
:::

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/twin-layers-mobile.svg"><img src="../_static/digital-twin/twin-layers.svg" alt="Three connected responsibilities: identify the system, maintain its digital state, and support understanding and decisions."></picture><p class="ce-dt-caption">The Digital Twin brings identity, data, models and decisions together. The display is one way to explore this information.</p></div>

## Give the system an identity

The digital representation must tell us which system or configuration it refers to. A result for one instrument version should not silently be presented as a result for another.

A measurement from Engine B must not update the twin of Engine A. A maintenance record must also identify the engine and the intervention actually carried out. The same software issue appears whenever several devices or configurations share similar data.

## Carry meaning with the data

| Keep with a value | Why it matters |
| :--- | :--- |
| **System or source** | Identify where it belongs |
| **Time** | Know when it was observed or produced |
| **Meaning** | Know what the value describes |
| **Origin** | Distinguish an observation, a model output and a user setting |
| **Version** | Identify the software or model behind the result |

Data may arrive from sensors, stored measurements or a replay. Those sources should be labelled clearly rather than presented as equivalent. For a physical return path, also record the approved intervention and whether it was carried out on the intended engine. A recommendation on screen is not a completed maintenance action.

## Connect software through clear interfaces

One part collects or reads data. Another maintains the digital state. Models produce expected behaviour, and views help people inspect the result. These are logical responsibilities, not a claim that the application uses separate deployed services.

The software agreement between parts must make field meanings and missing information clear. Otherwise, a correct calculation can be attached to the wrong system, time or context.

:::{admonition} Indicazione per il relatore
:class: dropdown
Indica sistema, dati e modello sull’immagine. Spiega “state” come “what the software currently knows about the system”. Usa una misura del motore sbagliato o un intervento di manutenzione registrato sul gemello sbagliato. Dopo l’intervento servono il suo registro e nuove osservazioni.
:::
