Clustering Benchmark Study
==========================

This repository contains a reproducible clustering benchmark study based on the `clustering-data-v1` collection. It compares six clustering families, handles DBSCAN separately, and evaluates partitions with both external and internal cluster validity metrics.

Results at a Glance
-------------------

Median external scores across the 43 evaluated datasets:

| Method | ARI | NMI | NCA |
| --- | ---: | ---: | ---: |
| DBSCAN | 0.926 | 0.823 | 0.895 |
| Genie | 0.797 | 0.870 | 0.833 |
| Gaussian mixture model | 0.662 | 0.726 | 0.848 |
| Spectral clustering | 0.659 | 0.786 | 0.765 |
| K-means | 0.538 | 0.605 | 0.703 |
| Agglomerative clustering | 0.444 | 0.527 | 0.592 |

![ARI heatmap by dataset and method](figures/heatmap_ari.png)

What Is Included
----------------

- `project_1_clustering_updated.ipynb`: main implementation and analysis notebook.
- `report/report.tex`: LaTeX report source.
- `presentation/project1_presentation.tex`: presentation source.
- `LICENSE`: MIT license for public use.
- `results/`: CSV summaries generated from the experiment run.
- `figures/`: plots used in the report and presentation.

Methods
-------

The experiment compares the following clustering algorithms:

- K-means
- Gaussian mixture model
- Genie with $g \in \{0.1, 0.3, 0.5, 0.7, 0.9\}$
- Agglomerative hierarchical clustering with single, average, complete, and Ward linkage
- DBSCAN
- Spectral clustering

The benchmark workflow uses the original `labels0` reference labels from the dataset repository. If a dataset contains reference label `0`, those points are treated as natural noise and can be removed before clustering. DBSCAN is handled separately because it estimates its own number of clusters, can mark points as noise, and needs parameter selection for `epsilon` and `MinPts`.

For scoring, the repository uses:

- Adjusted Rand Index (ARI)
- Normalised Clustering Accuracy (NCA)
- Normalized Mutual Information (NMI)
- Internal validity measures from `genieclust.cluster_validity`

Repository Requirements
-----------------------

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

Data Setup
----------

The benchmark datasets come from `clustering-data-v1`. If the `external/clustering-data-v1/` folder is not already present in your clone, download it before running the notebook.

```bash
git clone https://github.com/gagolews/clustering-data-v1 external/clustering-data-v1
```

If you already have the dataset repository elsewhere, you can also copy it into `external/clustering-data-v1/`.

Reproduce The Experiment
------------------------

1. Open the repository in VS Code.
2. Run `uv sync` to install dependencies.
3. Make sure `external/clustering-data-v1/` is available locally.
4. Open `project_1_clustering_updated.ipynb`.
5. Select the `.venv` kernel.
6. Run the notebook cells from top to bottom.
7. Review the generated CSV files in `results/` and the plots in `figures/`.

```bash
uv run python main.py
```

The command-line entry point is only a smoke test. The notebook is the authoritative implementation of the full experiment.

Optional Notebook Workflow
--------------------------

If you prefer Jupyter Lab, launch it from the same environment and open the notebook there:

```bash
uv run jupyter lab
```

Build The Report And Presentation
----------------------------------

If you have a TeX distribution installed, rebuild the PDF artifacts from their source directories:

```bash
cd report && latexmk -pdf -interaction=nonstopmode -halt-on-error report.tex
cd ../presentation && latexmk -pdf -interaction=nonstopmode -halt-on-error project1_presentation.tex
```

Outputs
-------

- `results/` contains the CSV summaries from the notebook run.
- `figures/` contains the plots used in the report and presentation.
- `report/` contains the LaTeX report source and PDF.
- `presentation/` contains the Beamer presentation source and PDF.

Notes
-----

- The notebook is the authoritative implementation for the benchmark workflow.
- The repository is designed so the experiment can be rerun from the notebook and the dataset repository alone.
- The project is released under the MIT License.
