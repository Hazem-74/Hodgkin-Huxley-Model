# Hodgkin-Huxley Model Project

This repository contains a collection of Jupyter notebooks dedicated to exploring the Hodgkin-Huxley (HH) model, a fundamental framework in computational neuroscience describing action potential generation in neurons. The project covers classical simulations of neuronal activity, phase-space analysis, and delves into a theoretical quantization of the HH model.

## Table of Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [How to Run Notebooks](#how-to-run-notebooks)
- [Notebook Summaries](#notebook-summaries)
  - [Simplified Classical Hodgkin-Huxley Model.ipynb](#simplified-classical-hodgkin-huxley-modelipynb)
  - [Classical Hodgkin-Huxley model.ipynb](#classical-hodgkin-huxley-modelipynb)
  - [Phase_Space_Animation_For_K_Cl_Na.ipynb](#phase_space_animation_for_k_cl_naipynb)
  - [Quantizing the Hodgkin-Huxley Model.ipynb](#quantizing-the-hodgkin-huxley-modelipynb)
- [References](#references)
- [License](#license)

## Project Overview

The Hodgkin-Huxley model is a cornerstone for understanding how neurons generate and propagate electrical signals. This project provides a comprehensive computational study, starting from basic classical implementations, moving to dynamic phase-space visualizations, and finally exploring a theoretical quantum reformulation of the model, which could have implications for neuromorphic computing and quantum biology.

## Repository Structure

```
Hodgkin-Huxley Model/
├── Classical Hodgkin-Huxley model.ipynb
├── Simplified Classical Hodgkin-Huxley Model.ipynb
├── Phase_Space_Animation_For_K_Cl_Na.ipynb
├── Quantizing the Hodgkin-Huxley Model.ipynb
├── Zewail-City.png
├── circuit.jpg
└── circuit2.png
```

## Getting Started

To run these notebooks, you'll need Python and the specified libraries.

### Prerequisites

*   Python 3.x
*   Jupyter Notebook
*   `numpy`
*   `scipy`
*   `matplotlib`

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Hazem-74/Hodgkin-Huxley-Model.git
    cd Hodgkin-Huxley-Model
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: `venv\Scripts\activate`
    ```

3.  **Install the required packages:**
    ```bash
    pip install numpy scipy matplotlib jupyter
    ```
    Alternatively, you can create a `requirements.txt` file from the above list and run `pip install -r requirements.txt`.

### How to Run Notebooks

1.  **Start Jupyter Notebook:**
    ```bash
    jupyter notebook
    ```
    This will open a new tab in your web browser displaying the Jupyter dashboard.

2.  **Navigate and open:**
    From the dashboard, navigate to the `Hodgkin-Huxley Model` directory and open any of the `.ipynb` files.

3.  **Run cells:**
    You can run each cell sequentially by pressing `Shift + Enter` or run all cells from the "Cell" menu in the notebook interface.

## Notebook Summaries

### `Simplified Classical Hodgkin-Huxley Model.ipynb`

*   **Purpose**: This notebook demonstrates the Hodgkin-Huxley model by simulating the membrane potential dynamics of different neuron types: sensory, motor, and interneurons. It highlights how varying specific biophysical parameters can lead to distinct electrical responses.
*   **Methods**: It employs the standard Hodgkin-Huxley system of coupled ordinary differential equations (ODEs) for membrane potential ($V$) and gating variables ($n, m, h$). The `scipy.integrate.odeint` function is used for numerical integration.
*   **Main Logic**:
    1.  Define universal constants and the voltage-dependent rate functions ($\alpha_x(V), \beta_x(V)$) for gating variables.
    2.  Set up distinct sets of Hodgkin-Huxley parameters (maximal conductances, reversal potentials, external current) for each neuron type.
    3.  Solve the ODEs for each neuron type over time.
    4.  Plot the membrane potential ($V$) for all neuron types on a single graph to visually compare their characteristic responses to an external stimulus.

### `Classical Hodgkin-Huxley model.ipynb`

*   **Purpose**: This notebook provides a detailed implementation and analysis of the classical Hodgkin-Huxley model, focusing on the fundamental mechanisms of action potential generation and the inherent memristive behavior of ion channels.
*   **Methods**: The notebook uses `scipy.integrate.solve_ivp` to solve the Hodgkin-Huxley ODEs. It applies a sinusoidal external current to elicit dynamic responses and comprehensively visualizes various aspects of the model.
*   **Main Logic**:
    1.  Define all Hodgkin-Huxley parameters (capacitance, maximal conductances, reversal potentials) and voltage-dependent rate functions.
    2.  Implement the full system of ODEs for $V, n, m, h$, incorporating a sinusoidal external current.
    3.  Solve the system numerically from initial conditions representing a resting state.
    4.  Visualize:
        *   Membrane voltage ($V$) over time, showing action potentials.
        *   Gating variables ($n, m, h$) dynamics.
        *   Individual ionic currents ($I_{Na}, I_K, I_L$) over time.
        *   Time-dependent conductances ($g_K, g_{Na}$) and their dependence on membrane voltage.
        *   A phase-space plot of membrane voltage vs. input current, illustrating hysteresis and the memristive nature.
    5.  Calculate and plot the asymptotic values ($x_\infty(V)$) and time constants ($\tau_x(V)$) of the gating variables, providing insight into their voltage-sensitive kinetics.

### `Phase_Space_Animation_For_K_Cl_Na.ipynb`

*   **Purpose**: This notebook visualizes the phase-space dynamics of the Hodgkin-Huxley model, specifically illustrating the relationship between an oscillatory input current and the membrane voltage, as well as the behavior of ion conductances in a 3D phase space. It includes a constant Chloride leak conductance.
*   **Methods**: The model's ODEs are solved using `scipy.integrate.solve_ivp`. `matplotlib.animation` is utilized to create an animation of the 2D phase loop, and `mpl_toolkits.mplot3d` for 3D visualization. Numerical stability for exponentials is enhanced with a `safe_exp` function.
*   **Main Logic**:
    1.  Define HH constants, rate functions, and initial conditions, explicitly including a constant Chloride leak conductance ($g_{Cl}$).
    2.  Define a function `run_simulation` that solves the HH system for a given input current frequency ($\Omega$).
    3.  Create an animation that sweeps through different frequencies ($\Omega$), plotting the phase-space loop of input current vs. membrane voltage, demonstrating the frequency-dependent hysteresis.
    4.  Generate a static 3D scatter plot showing the input current ($I$), membrane voltage ($V$), and potassium conductance ($g_K$), with the sodium conductance ($g_{Na}$) represented by color, to reveal complex interdependencies.

### `Quantizing the Hodgkin-Huxley Model.ipynb`

*   **Purpose**: This notebook introduces a theoretical framework for quantizing the Hodgkin-Huxley model, proposing how classical neuronal dynamics could be reformulated in a quantum mechanical context. It explores concepts from quantum circuit theory, field quantization, and includes a numerical comparison between a simplified adiabatic quantum-inspired model and the classical HH model.
*   **Methods**:
    *   **Theoretical**: Discusses key concepts like circuit quantization ($\hat{\phi}, \hat{q}$), Hamiltonian formulation, quantum Langevin equations, Fock space representation, and Lindblad master equations. It presents mathematical derivations for a quantum circuit with transmission lines and scattering matrices.
    *   **Numerical (Adiabatic Model)**: Implements an adiabatic approximation of the HH model, where conductances are slowly updated based on the voltage response to an applied sinusoidal current. This is compared to a classical HH simulation.
    *   **Analysis**: Computes and plots scattering coefficient magnitudes and phases across a range of frequencies and effective impedances, and simulates a voltage response under thermal noise.
*   **Main Logic**:
    1.  **Theoretical Exposition**: Detailed explanation of quantum concepts relevant to quantizing the neuron, including circuit quantization, Hamiltonian construction, and the use of Quantum Langevin and Master Equations.
    2.  **Circuit Formulation**: Derivation of the Lagrangian for a transmission line model of ion channels and the resulting scattering matrix elements ($R, S, T$) that describe signal reflection and transmission in the quantum circuit.
    3.  **Adiabatic HH Simulation**:
        *   Define parameters for a simplified HH model.
        *   Implement an iterative update rule for gating variables and voltage based on an adiabatic approximation of effective impedance.
        *   Compare the voltage trace of this adiabatic model with a classical HH simulation.
        *   Plot time-varying conductances, input current, and effective impedance from the adiabatic model.
    4.  **Scattering Analysis**:
        *   Calculate and plot the magnitudes of reflection and transmission coefficients as a function of frequency.
        *   Visualize complex reflection coefficients in 3D plots showing magnitude and phase against frequency and effective impedance.
    5.  **Thermal Noise Simulation**: Simulate and plot the voltage response of the system when subjected to an input current combined with thermal noise, demonstrating potential quantum noise effects.
    6.  **References**: Provides citations for the theoretical foundations.

## References

The theoretical discussions within the `Quantizing the Hodgkin-Huxley Model.ipynb` notebook refer to the following works:

*   [1] Tasio Gonzalez-Raya, X.-H. Cheng, I. L. Egusquiza, X. Chen, M. Sanz, and E. Solano, “Quantized Single-Ion-Channel Hodgkin-Huxley Model for Quantum Neurons,” Physical Review Applied, vol. 12, no. 1, Jul. 2019, doi: https://doi.org/10.1103/physrevapplied.12.014037.
*   [2] T. Gonzalez-Raya, E. Solano, and M. Sanz, “Quantized Three-Ion-Channel Neuron Model for Neural Action Potentials,” Quantum, vol. 4, p. 224, Jan. 2020, doi: https://doi.org/10.22331/q-2020-01-20-224.

## License

This project is open-source and available under the MIT License. See the `LICENSE` file for more details.