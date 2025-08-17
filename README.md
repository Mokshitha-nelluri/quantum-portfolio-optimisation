# Bond Portfolio Optimization with QUBO and QAOA

This project explores **portfolio optimization** using **Quadratic Unconstrained Binary Optimization (QUBO)**.
We apply both **classical optimization methods** and the **Quantum Approximate Optimization Algorithm (QAOA)** on a synthetic bond dataset to study how quantum-inspired techniques can complement traditional solvers.

## Features

* **Synthetic dataset generation**

  * Bonds with attributes: price, duration, credit rating, yield.
  * Customizable portfolio targets (e.g., desired yield, credit rating, duration).

* **QUBO formulation**

  * Translate portfolio selection into a quadratic optimization problem.
  * Include constraints like budget and maximum number of bonds.

* **Optimization Approaches**

  * **Classical solvers**:

    * [CVXPY](https://www.cvxpy.org/) for convex optimization.
    * [SciPy](https://scipy.org/) minimizers for local search.
  * **Quantum-inspired solvers**:

    * [PennyLane](https://pennylane.ai/) QAOA implementation using variational circuits.

* **Visualization & Analysis**

  * Graph-based view of the QUBO using NetworkX.
  * Plots comparing classical and QAOA results.
  * Insights into portfolio trade-offs.

## Tech Stack

* **Python 3.9+**
* **Core libraries**:

  * `numpy`, `pandas` – data generation and handling
  * `cvxpy`, `scipy` – classical optimization
  * `pennylane[default]` – QAOA simulation
  * `networkx` – QUBO graph visualization
  * `matplotlib` – plotting results

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
pip install -r requirements.txt
```

Or install manually:

```bash
pip install numpy pandas scipy cvxpy matplotlib networkx "pennylane[default]"
```

## Usage

Run the Jupyter notebook:

```bash
jupyter notebook main.ipynb
```

The notebook will:

1. Generate a synthetic bond dataset.
2. Construct the QUBO matrix for portfolio optimization.
3. Solve using **classical solvers**.
4. Solve using **QAOA simulation**.
5. Compare results and visualize findings.

## Project Structure

```
├── main.ipynb          # Main notebook
├── requirements.txt    # Dependencies
├── README.md           # Documentation
```

---

## Example Workflow

1. Generate random bond dataset with 10 bonds.
2. Define target portfolio metrics (e.g., yield = 4%).
3. Build QUBO matrix with budget and max-bond constraints.
4. Solve classically (CVXPY, SciPy).
5. Run QAOA via PennyLane.
6. Compare bond selections and performance metrics.

## Future Improvements

* Use **real bond market datasets** instead of synthetic ones.
* Add **diversification and liquidity constraints**.
* Run QAOA on **actual quantum hardware** (IBM Q, Xanadu).
* Generalize framework for other asset classes (stocks, ETFs).

