# Crystal Eye · ACME Hands-on

[Open the tutorial on GitHub Pages](https://francesco-basciani.github.io/crystal-eye-acme-tutorial/).

The Jupyter Book presents the detector, background and response simulations using figures from Ritabrata's tutorial outline. The Python exercise walks through burst generation, detection and localization. The notebook in `book/notebook/` contains the Python implementations in executable cells.

The eight-part lesson in `book/digital-twin/` follows one photon through a detector model, introduces a controlled browser burst trial, explains the plots and discusses comparison with measurements. Expandable Italian notes guide the presenter. `geant4-reference.ipynb` reads the included event-deposit CSV files from prepared 1 MeV and 511 keV CESimulation runs; it does not launch Geant4 or control the browser simulator. File hashes, source version, run conditions and scope are recorded in `book/digital-twin/reference-data/provenance.json`.

## Run the notebook

[Launch on Binder](https://mybinder.org/v2/gh/francesco-basciani/crystal-eye-acme-tutorial/03dc63ffdc902c6d959490553bf7f2cc8e98819a?urlpath=lab/tree/book/notebook/Crystal-Eye-ACME-Python.ipynb) to open a JupyterLab session with the Python environment and data. Results appear after running the cells.

Use a Jupyter kernel with CERN ROOT (PyROOT), NumPy and Matplotlib. The exercise was previously checked locally with Python 3.14 and PyROOT 6.40.04. Place the five tutorial input files in `ACMETutorial/` at the repository root, or set `ACME_TUTORIAL_DIR` to the input directory.

Download `allBackground.root`, `allEffArea.root`, `templates5deg.root`, `temEdepPix2degNew.root` and `upCal.txt` from the [workshop inputs release](https://github.com/francesco-basciani/crystal-eye-acme-tutorial/releases/tag/workshop-data-v1). The Pages edition provides the instructions and source files. Running the cells requires a Python session with those inputs.

## Build and preview the book

```sh
python -m pip install -r requirements-book.txt
jupyter-book build book -W
python -m http.server 8892 --bind 127.0.0.1 --directory book/_build/html
```

GitHub Pages serves `main:/docs`. To update it, synchronize the generated HTML after a successful build and commit the source and site together.

```sh
rsync -a --delete book/_build/html/ docs/
touch docs/.nojekyll
```

Notebook execution is disabled during the book build. The workshop source notebook starts with empty output cells; the prepared Geant4 reference notebook includes saved outputs checked against its bundled CSV data.
