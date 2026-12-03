# The feedback loop

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 04
:::

:::{container} ce-page-lead
Feedback means using new information to check our understanding and decide whether something needs to change.
:::

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/crystal-eye-feedback-loop-mobile.svg"><img src="../_static/digital-twin/crystal-eye-feedback-loop.svg" alt="Conceptual Crystal Eye feedback loop: observations with source, time and conditions feed the Digital Twin; people review comparisons and decide on checked updates or possible approved actions. The current demo does not demonstrate a live detector connection."></picture><p class="ce-dt-caption">Crystal Eye and its Digital Twin: a conceptual feedback loop. Solid arrows show information, review and checked model updates. The dashed path is a possible approved action on the real system. The current demonstration uses replayed context and modelled responses; a live detector connection is not demonstrated.</p></div>

## Follow one complete cycle

1. **Observe.** Collect information about the system and its context.
2. **Represent.** Bring the relevant information into the digital representation.
3. **Compare.** Look at the observations beside what the model expected for matching conditions.
4. **Review.** Investigate a difference before choosing a cause.
5. **Update and check.** If a change is justified, record it and check the new version.

The next observations help us check whether the revised understanding remains useful. The cycle is about learning from evidence; it does not mean changing a parameter every time a value moves.

## Feedback can lead to different changes

A review might lead to a model update, better data collection, or a recommendation about the real system. A person may approve an action, then observe what happened afterwards. An update to the digital model and an action on the physical system are different decisions.

In this teaching workflow, neither is an unexplained automatic command. The diagram shows a conceptual cycle, not an already-connected control system.

## A room example

The room behaves differently from what the model expected. Perhaps the door state changed. Perhaps the data are old. Perhaps a sensor has a problem. First check the evidence. Then decide whether to correct the input, improve the model or take an action in the room.

Human review and the distinction between model problems and data problems are central to [NIST's human-centred update framework](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=936651).

:::{admonition} Indicazione per il relatore
:class: dropdown
Questa è la figura centrale del tuo intervento. Percorri le frecce lentamente: observe, represent, compare, review, update. Poi indica la freccia tratteggiata: un’azione sul sistema reale richiede una decisione, non è un collegamento automatico già dimostrato in Crystal Eye.
:::
