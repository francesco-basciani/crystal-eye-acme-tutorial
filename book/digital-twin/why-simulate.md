# What does a Digital Twin help us do?

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 02
:::

:::{container} ce-page-lead
Understand what is happening, explore what could happen and make better-informed decisions.
:::

## Three useful questions

| Question | What the Digital Twin can help us do |
| :--- | :--- |
| **What is happening?** | Bring the current information about a system together |
| **What could happen?** | Explore a scenario using a model |
| **What should we check or change?** | Use the result as evidence for a decision |

The question comes first. We do not need to model every detail of a system to answer one useful question.

## A familiar example

In the tank example, we want to bring the water level towards a chosen target. We read the current level and use the model to explore a pump action. A person approves the action and it is applied to the real pump. We then read the level again and compare it with the expectation for that later situation.

This is an illustrative story, not a result from a deployed application. It makes both connections visible: measurements reach the twin, and approved actions reach the real system.

## A picture, a record and a model have different jobs

A picture shows appearance or position. A record tells us what was reported and when. A model helps us reason about behaviour. A Digital Twin workflow brings these roles together for a particular purpose.

A moving 3D scene alone does not establish a connection to current measurements. The questions to ask are: **which system, which data, which model, and which decision?**

## Why this matters for software engineering

People must be able to follow a result back to its inputs. They also need to know when information is old or a model has changed. Clear data handling and version records make the explanation useful beyond a single demonstration.

:::{admonition} Indicazione per il relatore
:class: dropdown
Chiedi al pubblico: “If I only show you a moving 3D picture, what information is still missing?” Aiuta a far emergere dati, tempo, modello e scopo. Evita dettagli del rivelatore.
:::
