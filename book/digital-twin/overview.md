# What is a Digital Twin?

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 01
:::

:::{container} ce-page-lead
Start with how information moves. Then follow one engine, the return to the real system and its information history.
:::

<span id="digital-model-digital-shadow-digital-twin"></span>

## 1.1 Model / Shadow / Twin

One classification looks at **how information moves** between a real system and its digital representation. The distinction below follows the data-integration classification reported in [Eckhart and Ekelhart, section 2.1.2 and Table 1](https://publications.sba-research.org/publications/2019%20-%20MEckhart%20-%20Digital%20Twins%20for%20CPS.pdf#page=6), following Kritzinger and colleagues.

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/model-shadow-twin-mobile.svg"><img src="../_static/digital-twin/model-shadow-twin.svg" alt="Data-integration classification: Digital Model has manual exchange in both directions; Digital Shadow has automatic real-to-digital exchange and manual return; Digital Twin has automatic exchange in both directions."></picture><p class="ce-dt-caption">One classification by data integration. Solid arrows mean automatic exchange; dashed arrows mean manual exchange. People may still approve decisions.</p></div>

- **Digital Model:** no automatic exchange with the real system. People transfer the information.
- **Digital Shadow:** data automatically arrive from the real system. The return is manual.
- **Digital Twin, in this classification:** automatic exchange **in both directions**. People can still approve decisions.

This is one classification, not a universal definition. It describes data exchange, not the quality of a prediction. A Model or Shadow can also support predictions.

<span id="one-aircraft-engine-and-its-own-digital-twin"></span>

## 1.2 One aircraft engine

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/engine-and-twin-mobile.svg"><img src="../_static/digital-twin/engine-and-twin.svg" alt="An individual aircraft engine sends measurements and history to its Digital Twin. Experts review model evidence, approve a real intervention and record what happened. New observations refresh the twin."></picture><p class="ce-dt-caption">Simplified teaching workflow. Experts decide on real maintenance; its record and new observations update the twin. No engine measurements or forecasts are presented here.</p></div>

Imagine two engines of the same design, used on different flights. They now have different histories. We ask: **how might this particular engine behave next?**

Sensors tell us about its condition today. An alarm can flag a problem. The twin connects this engine's **identity**, measurements, configuration and **history** with a model. Engineers use it to explore possible future use and assess maintenance options.

Experts review the evidence. Technicians carry out the approved intervention on the **real engine**. They record what was done and collect **new observations**. Both update the twin.

## 1.3 The return to the real engine

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/engine-and-twin-mobile.svg"><img src="../_static/digital-twin/engine-and-twin.svg" alt="An individual aircraft engine sends measurements and history to its Digital Twin. Experts review model evidence, approve a real intervention and record what happened. New observations refresh the twin."></picture><p class="ce-dt-caption">Simplified teaching workflow. Experts decide on real maintenance; its record and new observations update the twin. No engine measurements or forecasts are presented here.</p></div>

This example shows a **human-mediated loop**: people perform the maintenance. It does not demonstrate every automatic link in the stricter classification.

[Rolls-Royce describes using engine Digital Twins](https://www.rolls-royce.com/innovation/digital/digital-twin.aspx) to support maintenance based on individual engine conditions. Our example is simplified. It does not describe their internal software or an actual diagnosis.

<span id="where-people-fit-into-the-loop"></span>

## 1.4 Digital Thread and Crystal Eye

A **Digital Thread** links information across a system's life, such as designs, versions and maintenance records. It is not a fourth level in the three-part classification. See [Eckhart and Ekelhart, section 2.2](https://publications.sba-research.org/publications/2019%20-%20MEckhart%20-%20Digital%20Twins%20for%20CPS.pdf#page=8).

For **Crystal Eye**, the current demonstration uses replayed context and modelled responses. It does not demonstrate live detector measurements or automatic actions on a physical instrument.

Next, follow the connections, the questions they help answer and the checks we need.
