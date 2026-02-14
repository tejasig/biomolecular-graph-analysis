# Biomolecular Graph Analysis

## Overview

This project studies the structural organization of biomolecular assemblies through graph-theoretic representations derived from structural (PDB) data. The objective is to construct mathematically structured models that preserve geometric interaction features while enabling systematic analysis of connectivity and structural cohesion.

Rather than treating graph construction as a black-box abstraction, the project explicitly examines how modelling assumptions — particularly distance-based interaction thresholds — induce specific topological properties in the resulting network.

---

## Conceptual Framework

Given a biomolecular complex with spatial coordinates, we define a family of threshold graphs \( G_\epsilon \) parameterized by an interaction radius \( \epsilon \). The adjacency matrix is constructed as:

\[
A_{ij} =
\begin{cases}
1 & \text{if } d_{ij} \leq \epsilon \\
0 & \text{otherwise}
\end{cases}
\]

where \( d_{ij} \) denotes Euclidean distance between selected structural elements (atoms or residues).

Varying \( \epsilon \) induces connectivity transitions, allowing the study of:

- Emergence of connected components
- Degree distributions
- Clustering behaviour
- Interface connectivity between substructures

This framing makes explicit the relationship between geometric constraints and induced graph topology.

---

## Graph-Theoretic Concepts Engaged

The analysis draws upon standard tools from graph theory and network science, including:

- Adjacency and distance matrices  
- Connected component analysis  
- Degree centrality  
- Local clustering coefficients  
- Threshold graph behaviour and connectivity transitions  

The focus is not merely on computing these quantities, but on interpreting how they reflect underlying structural organization in biomolecular systems.

---

## Computational Approach

The computational pipeline consists of:

1. Structured parsing of PDB coordinate data  
2. Construction of pairwise distance matrices  
3. Threshold-based adjacency generation  
4. Graph construction and metric evaluation  
5. Analysis of connectivity across interaction scales  

The implementation emphasizes reproducibility, modular design, and transparency of modelling assumptions.

---

## Research Context

This work was conducted under the guidance of  

**Dr. Debayan Chakraborty**  
Department of Theoretical Physics  
The Institute of Mathematical Sciences (IMSc), Chennai  

The project serves as an exploratory investigation into how mathematically grounded graph models can be used to study structural organization in biomolecular assemblies.

---

## Code Availability

This repository provides a high-level overview of the project.

The full implementation, including computational notebooks and supporting analysis scripts, is archived in a private GitHub research repository.
