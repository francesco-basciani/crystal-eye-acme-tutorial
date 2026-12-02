# Tests, versions and evidence

:::{container} ce-dt-eyebrow
CRYSTAL EYE DIGITAL TWIN / 07
:::

:::{container} ce-page-lead
Software checks tell us whether the workflow behaves as intended. Measurements tell us whether the model describes the instrument well enough.
:::

## Check different things at different levels

| Check | A simple example | What it establishes |
| :--- | :--- | :--- |
| **Input check** | Units, coordinate frame and required fields are clear | Components interpret the input consistently |
| **Data check** | IDs match and file contents match their recorded checksums | We are reading the intended records |
| **Workflow check** | The chosen input reaches the expected analysis and view | The parts work together for this test |
| **Regression check** | Compare a known case before and after a code change | A previously checked behaviour has not changed unexpectedly |
| **Measurement comparison** | Compare the same quantity under recorded conditions | Evidence about how well the model represents the instrument |

Passing a software test does not, by itself, validate the physics. A comparison with measurements also needs domain expertise and a clear purpose.

## Keep versions with the result

Keep software version, input data, settings and outputs together. A checksum is a file fingerprint: it helps us check that the file has not changed. It does not prove that the file describes the real detector correctly.

For random calculations, record the seed when available and keep the software and run conditions. Repeating a test under those conditions is useful; it does not replace checking whether the starting assumptions were right.

## Update with evidence

:::{figure} figures/model-checking.png
:alt: A proposed workflow from a real detector and measurements to comparison and a checked model update

A workflow to build and test. It does not show an implemented automatic connection to hardware.
:::

If measurements reveal a difference, investigate it before changing a parameter. Record the change and its reason. Check the updated model with another sample or another set of conditions, and keep the earlier version available for older results.

The current lesson demonstrates a browser scenario and a separate prepared-data workflow. It does not establish a live detector connection or automatic calibration updates.

:::{admonition} Indicazione per il relatore
:class: dropdown
Spiega la differenza tra un test del software e una validazione del modello. Usa “checksum” come impronta del file. Mostra il ciclo di confronto e aggiornamento senza entrare nelle formule di calibrazione.
:::
