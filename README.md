Project 1 - Clustering Benchmark Experiment
===========================================

This repository contains the clustering benchmark notebook, the generated report, the presentation, and the saved figures/results used for the assignment.

Requirements
------------

- `uv`
- Visual Studio Code
- The Python and Jupyter extensions in VS Code

The project targets Python 3.14 as declared in `pyproject.toml`. `uv` will create and manage the virtual environment for you.

Setup
-----

1. Open the repository in VS Code.
2. Install the recommended extensions if they are not already available:
	- Python
	- Jupyter
3. Create the environment and install dependencies:

	```bash
	uv sync
	```

4. In VS Code, select the workspace interpreter from `.venv`.

Running the project
-------------------

Smoke test the command-line entry point:

```bash
uv run python main.py
```

Run the clustering notebook in VS Code:

1. Open `project_1_clustering_updated.ipynb`.
2. Select the `.venv` kernel when prompted.
3. Run the notebook cells from top to bottom.

You can also launch Jupyter Lab from the same environment:

```bash
uv run jupyter lab
```

Generated outputs
-----------------

- `results/` contains the CSV summaries from the notebook run.
- `figures/` contains the plots used in the report and presentation.
- `report/` contains the LaTeX report source and PDF.
- `presentation/` contains the Beamer presentation source and PDF.

Rebuilding the report or presentation
-------------------------------------

If you have a TeX distribution installed, you can rebuild the PDF outputs from the source directories.

```bash
cd report && latexmk -pdf -interaction=nonstopmode -halt-on-error report.tex
cd ../presentation && latexmk -pdf -interaction=nonstopmode -halt-on-error project1_presentation.tex
```

Notes
-----

- The notebook is the authoritative implementation for the assignment workflow.
- The repository includes both the original notebook and the updated notebook for reference.
