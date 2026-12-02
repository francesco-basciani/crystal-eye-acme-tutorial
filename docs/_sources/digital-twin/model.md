# Components and interfaces

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 03
:::

:::{container} ce-page-lead
Give each part a clear job. Make the information passed between parts explicit.
:::

## Read the application through four responsibilities

:::{figure} figures/software-flow.svg
:alt: Configuration passes inputs to a model, analysis processes the result, and the interface displays it

A simple way to explain the flow of information through the application.
:::

| Responsibility | Its job | What to keep clear |
| :--- | :--- | :--- |
| **Configuration** | Choose the scenario and inputs | Accepted values, units and defaults |
| **Model** | Produce the modelled response | Which version and data are used |
| **Analysis** | Turn the response into results | Which inputs each result needs |
| **Interface** | Show state, controls and results | What the user can change and what each view means |

These are logical responsibilities. They do not imply that each one is a separate service.

## An interface is an agreement

An interface is not only a button. It is also an agreement between two parts of the program: what information is provided, what it means and what comes back.

A direction needs a coordinate frame. A time needs a unit and a reference. A count needs a time bin. If two components interpret the same field differently, the application may run and still show a misleading result.

## Keep the display separate from the calculation

A chart presents a result; its appearance does not explain how that result was calculated. When reading the demo, ask which data feed each plot and which calculation produced each value.

The browser, the workshop template notebook and the prepared Geant4 notebook use different processing paths. Shared scientific context does not make their outputs interchangeable.

## Make changes easier to review

Clear responsibilities let us ask focused questions. Did a change affect the input settings, the model, the analysis or only the display? Review and test that part, then check its connection to the rest of the workflow.

:::{admonition} Indicazione per il relatore
:class: dropdown
Indica i quattro blocchi da sinistra a destra. Spiega “interface” come accordo sui dati, non soltanto come interfaccia grafica. Non presentare lo schema come un’architettura a microservizi già implementata.
:::
