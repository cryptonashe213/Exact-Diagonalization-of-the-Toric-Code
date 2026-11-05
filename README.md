
# Exact Diagonalization of the Toric Code

> Work in progress — computational quantum physics project.

## Overview

This project investigates the Toric Code, a paradigmatic model of topological quantum order and quantum error correction.

The objective is to understand the mathematical structure of the model and explore its properties through numerical simulations and exact diagonalization.

The project focuses on the relationship between local stabilizer operators, ground-state properties, and topological excitations.

## Theoretical Background

The Toric Code Hamiltonian is defined as:

H = -Jₛ Σₛ Aₛ - Jₚ Σₚ Bₚ

where:

- Aₛ are star operators.
- Bₚ are plaquette operators.
- Jₛ and Jₚ are coupling constants.

The operators are constructed from products of Pauli matrices:

Aₛ = ∏ σˣ
Bₚ = ∏ σᶻ

The products act on the edges adjacent to each vertex or surrounding each plaquette.

The stabilizer operators satisfy:

[Aₛ, Bₚ] = 0

and commute with the Hamiltonian.

## Project Objectives

- Construct the star and plaquette operators.
- Verify their algebraic properties.
- Implement the Toric Code Hamiltonian.
- Investigate its energy spectrum.
- Study the ground-state subspace.
- Understand stabilizer constraints and projectors.
- Explore topological excitations and their physical interpretation.

## Numerical Approach

The project uses Python and exact diagonalization techniques to study finite-size realizations of the Toric Code.

The numerical calculations are intended to complement the theoretical description of the model.

## Technologies

- Python
- NumPy
- SciPy
- Matplotlib
- Jupyter Notebook

## Current Status

This project is under active development.

The theoretical framework and numerical implementation are being progressively extended and validated.

The repository will be updated as additional calculations and analyses are completed.

## Future Work

- Complete the numerical analysis.
- Validate the stabilizer structure.
- Investigate the ground-state subspace.
- Explore topological excitations.
- Improve documentation and reproducibility.

## Author

Rubén Orleans Aguilar

Physics Undergraduate  
University of Zaragoza

Research interests: Quantum Computing, Topological Quantum Order, Computational Physics, and Quantum Many-Body Systems.
