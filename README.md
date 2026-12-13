# Leontief Input–Output Model

A NumPy notebook that models the interdependence of economic sectors with a Leontief consumption matrix and solves for output that meets external demand.

## What it does

- Takes inter-industry requirements and a final demand vector as model inputs.
- Builds the Leontief system from the consumption matrix and augments it with demand.
- Implements Gaussian elimination and reduced row-echelon form in NumPy, exposing the intermediate matrices.
- Checks consistency and computes the production levels needed to meet demand.

## Repository contents

- `LA_PHW1_finalproject.ipynb` — Builds the consumption matrix, constructs the augmented system, performs row reduction, checks whether a solution exists, and computes output.

## Run or reproduce

Install NumPy and JupyterLab with `python -m pip install numpy jupyterlab`. Open the notebook, choose the Python kernel, and run all cells from the top. The model inputs are defined in the notebook.

## Notes

Read the row-echelon and reduced row-echelon results before inspecting the final output vector. The notebook keeps the experiment instructions alongside the implementation.
