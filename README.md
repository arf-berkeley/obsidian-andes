# Andean Obsidian Geochemical Sourcing Notebook

[![Voici](https://img.shields.io/badge/launch-Voici-blue.svg)](https://arf-berkeley.github.io/obsidian-andes/)
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/arf-berkeley/obsidian-andes/HEAD?urlpath=%2Fdoc%2Ftree%2Fnotebooks%2Fobsidian_geochem.ipynb)

This is an interactive tool for **visually sourcing obsidian artifacts from the Andes** using XRF (X-ray fluorescence) geochemical data. You upload your elemental concentration data, and the notebook compares it against a table of chemistry from known Andean obsidian sources to help you identify where your artifacts came from. Ellipses show 90% Confidence Level.

**No coding experience is required to use this tool.** You can run it entirely in your web browser without installing anything.

---

## Quick start (no installation needed)

Click one of the buttons below to launch the tool directly in your browser:

- **[Launch the Voici App](https://arf-berkeley.github.io/obsidian-andes/)** — Opens the app in your browser without installing software. Allow time for the browser environment to load.

- **[Launch in JupyterLab](https://mybinder.org/v2/gh/arf-berkeley/obsidian-andes/HEAD?urlpath=%2Fdoc%2Ftree%2Fnotebooks%2Fobsidian_geochem.ipynb)** — Opens the full notebook environment if you want to see or modify the underlying code.

> **Tip:** The JupyterLab option uses Binder, which may take 1–2 minutes to start.

---

## What you'll need

- **Your data** in a CSV (spreadsheet) file with ppm elemental concentrations from XRF analysis. [Use this repo to convert a Bruker results.csv to ppm](https://github.com/arf-berkeley/bruker-xrf-ppm-plot/tree/main).

- **Source Data** in a CSV (spreadsheet) file with elemental concentrations from Andean obsidian sources preferably from a calibrated XRF intrument. 

- **Source Location Data** in a CSV (spreadsheet) file with fields containing Latitude and Longitude for sources in the Andes and Group field that precisely matches the Source Data group field.

---
## How to use

- In the Voici app, upload each table as CSV, TSV, or TXT using **Browse...** and **Load**, then click **Load & Continue**. Excel files must first be saved as CSV.

- Lasso-select sources within your study area on the map and click **Get Selection**.

- Use the buttons to toggle sample labels and the points used to create the 90% confidence ellipses. Biplot axes are labeled in ppm.

- Use **Export PDF** for a vector PDF or the camera icon for a PNG.
 
---

## Installing on your own computer (optional)

If you'd prefer to run the tool locally — for example, if you're working offline, with sensitive data, or want faster performance — follow the steps below. If any of this feels unfamiliar, the cloud version above works just as well.

### Recommended: Miniconda

[Miniconda](https://docs.conda.io/en/latest/miniconda.html) is a lightweight tool that manages software dependencies so everything works together smoothly. Install it, then open a terminal (on Mac: Terminal app; on Windows: Anaconda Prompt) and type:

```bash
conda env create -f environment.yml
conda activate obsidian-geochem
jupyter lab
```

This will open the notebook in your browser. Navigate to `notebooks/obsidian_geochem.ipynb` and click **Run > Run All Cells** (or the ▶▶ button).

### Alternative: Run in a local IDE like VS Code

If you already use a local code editor:

1. Open this folder in code editor file browser.
2. Set up the conda environment as above.
3. Open `notebooks/obsidian_geochem.ipynb`, select the `obsidian-geochem` kernel when prompted, and run all cells.

### Alternative: pip (advanced)

If you can't install Miniconda, you can use pip, though this sometimes requires additional system tools on certain computers:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

---

## For collaborators and archival use

- The Voici site is built and deployed automatically on pushes to `voici-spike`; the workflow can also be run manually.

If you're publishing results generated with this tool, citing it, or depositing data to a repository like Zenodo, here are some best practices:

- **Keep your data with the notebook.** Include your CSV files in the same folder/repository rather than relying on Google Sheets links, which can break over time.
- **The tool is designed for long-term reuse.** Dependency versions are specified flexibly so the software can be rebuilt on future systems without breaking — you shouldn't need to worry about this, but it means your results should be reproducible years from now.
- **For Zenodo deposits,** include the full repository and reference the specific version (release tag or commit) used to generate your published results.
- **Citation:** Update `CITATION.cff` with the release version and DOI once a Zenodo archive is created, so others can cite the exact version you used.

---

## Questions or problems?

Open an [issue](../../issues) on this repository and we'll help you out.
