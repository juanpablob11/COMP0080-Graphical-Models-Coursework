# COMP0080 Graphical Models Coursework

Starter workspace for the summative assignment. No implementations or solutions have been added.

## Structure

Of the five assignment topics, the following require implementations:

- `three_weather_stations/`: Section 1, question 3; implement EM. Empty for now.
- `ldpc_codes/`: Section 2; encoder, belief-propagation decoder, and message recovery. Empty for now.
- `part_3_mean_field_approximation_and_gibbs_sampling/`: Section 3 (the fifth topic), containing three Python notebooks:
  - `direct_factor_graph.ipynb`: exact inference by grouping each lattice column into one variable and passing messages on the induced factor graph.
  - `mean_field_approximation.ipynb`: mean field with coordinate ascent.
  - `gibbs_sampling.ipynb`: Gibbs sampling.

Two Earthquakes and Meeting Scheduling have no explicit implementation requirement, so they have no folders. The two empty folders contain only `.gitkeep`, because Git does not track empty directories.

## Part 3

Each method will estimate the joint probability table of the top and bottom nodes in the rightmost column of a 10 x 10 Ising lattice, for beta = 4, 1, and 0.01. The report must describe each method and its update equations.

The brief does not prescribe a code file format. Python Jupyter notebooks are used here to keep code, probability tables, and explanations together. Open them in VS Code with its Python and Jupyter extensions, or in JupyterLab, and select a Python 3 kernel when ready to implement.

The assignment PDF remains in the parent `coursework` directory. Data files are not included in this starter repository.
