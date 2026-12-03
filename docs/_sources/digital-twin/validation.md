# Keep the Digital Twin useful over time

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 07
:::

:::{container} ce-page-lead
A useful Digital Twin needs care as the system, its data and our understanding change.
:::

## Update for a reason

A change in a plot is a reason to investigate. It is not, on its own, a reason to rewrite the model. Check the source, timing and context first.

When a change is justified, keep the old version and record what changed, who reviewed it and how the new version was checked. This lets us understand older results as well as new ones.

## Check the software and the connection to reality

| Software question | System question |
| :--- | :--- |
| Are we reading the intended data? | Do the observations describe the intended system? |
| Do components agree on field meanings? | Are the model assumptions appropriate? |
| Does the update reach the right view? | Does the updated understanding fit independent evidence? |
| Can we repeat a known test? | Does it remain useful under other relevant conditions? |

These questions need software expertise and domain expertise working together. A test that passes does not prove that every model assumption is right.

## The update cycle needs people

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/crystal-eye-feedback-loop-mobile.svg"><img src="../_static/digital-twin/crystal-eye-feedback-loop.svg" alt="Conceptual Crystal Eye feedback loop with observations, comparison, human review and checked updates; a live detector link is not demonstrated."></picture><p class="ce-dt-caption">Conceptual feedback loop. Solid arrows show information and review; the dashed return path represents a possible approved action, not automatic hardware control.</p></div>

Review can lead to better data, a revised model or a decision about the real system. Keep those outcomes explicit. An application should not silently turn an uncertain explanation into an accepted change.

## A useful lesson from space software

NASA's [JSTAR Digital Twins](https://www.nasa.gov/jstar-digital-twins/) uses software representations to support testing spacecraft systems before relying on physical hardware. It is an example of a software-engineering use of Digital Twins; it is not evidence that Crystal Eye has the same implementation.

Our focus is the same practical habit: make the system understandable, make the evidence traceable, and check a change before trusting it.

:::{admonition} Indicazione per il relatore
:class: dropdown
Spiega cosa fa l’informatico: identità dei dati, interfacce chiare, versioni, test e tracciabilità. Spiega cosa si verifica con gli esperti del dominio: se il modello descrive bene lo strumento. Non occorrono nozioni specialistiche di fisica.
:::
