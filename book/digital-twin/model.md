# What connects the real and digital sides?

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 03
:::

:::{container} ce-page-lead
Identify the system, keep meaning with its data and connect the software through clear interfaces.
:::

## 3.1 Identify / Connect / Understand

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/twin-layers-mobile.svg"><img src="../_static/digital-twin/twin-layers.svg" alt="Three connected responsibilities: identify the system, maintain its digital state, and support understanding and decisions."></picture><p class="ce-dt-caption">Identify the system, connect meaningful information and help people understand the result.</p></div>

**Identify**, **connect** and **understand** give us a useful path.

First, identify the system. In our example, it is Engine A. If several engines look alike, keep their information separate. The same applies to instruments with different settings or histories.

Next, connect the information. We need its **source**, its **time** and its meaning. Was it measured? Did a model produce it? Did a person choose it?

<span id="carry-meaning-with-the-data"></span>

## 3.2 Keep meaning with the data

| Keep with a value | Why it matters |
| :--- | :--- |
| **System or source** | Identify where it belongs |
| **Time** | Know when it was observed or produced |
| **Meaning** | Know what the value describes |
| **Origin** | Distinguish an observation, a model output and a user setting |
| **Version** | Identify the software or model behind the result |

Suppose a reading from Engine B is attached to Engine A. The software may accept it and the screen may look normal. But the information describes the wrong engine. A maintenance record also needs the right identity: an intervention on Engine A must be recorded for Engine A.

Or suppose a reading is from Engine A, but it is old. It may still be useful as history. Show that it describes an earlier situation. If the latest reading is missing, make that clear too.

## 3.3 Connect the software

<div class="ce-dt-visual"><picture><source media="(max-width: 600px)" srcset="../_static/digital-twin/twin-layers-mobile.svg"><img src="../_static/digital-twin/twin-layers.svg" alt="Three connected responsibilities: identify the system, maintain its digital state, and support understanding and decisions."></picture><p class="ce-dt-caption">Identify the system, connect meaningful information and help people understand the result.</p></div>

Different parts of the software must agree on what they send and receive. That agreement is an **interface**. It includes the meaning of the information, not just its format.

One part may read data. Another may run a model. Another may record the approved intervention and what technicians actually did. A changed part or setting belongs in the configuration and history. New observations then help check the engine after the intervention.

A user should be able to ask **where a result came from** and **which situation it describes**.
