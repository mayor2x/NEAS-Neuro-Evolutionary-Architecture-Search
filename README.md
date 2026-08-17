# Neuro-Evolutionary Design and Architecture

## Bridging Genetic Algorithms and Deep Learning for Automated Model Discovery

This repository provides the **research paper** titled:

**“Neuro-Evolutionary Design and Architecture: Bridging Genetic Algorithms and Deep Learning for Automated Model Discovery.”**

The paper presents **Neuro-Evolutionary Architecture Search (NEAS)**, an integrated framework that combines evolutionary computation and deep learning for automated neural architecture discovery.

## Abstract

The convergence of evolutionary computation and deep learning provides a practical approach to automated neural architecture discovery, particularly for architecture spaces that are discrete, irregular, or subject to non-differentiable constraints.

The proposed **NEAS framework** integrates variable-length graph-based genome encoding, population-based genetic search, age-based regularisation, weight-sharing fitness evaluation, online Graph Neural Network (GNN) surrogate screening, and gradient-based fine-tuning.

The study evaluates the framework using **CIFAR-10, ImageNet-16-120 from NAS-Bench-201, and WikiText-103**. The reported CIFAR-10 results include a mean test error of **2.51%** with a search cost of **0.9 GPU-days**. The study also reports a **58.3% reduction in GPU-hours** through surrogate-assisted evaluation relative to naive full-evaluation evolutionary search.

## Research Focus

The paper focuses on the integration of:

- Genetic algorithms
- Neuro-evolution
- Neural Architecture Search (NAS)
- Deep learning
- Graph-based architecture representation
- Graph Neural Networks
- Surrogate-assisted optimisation
- Weight-sharing evaluation
- Gradient-based optimisation
- Automated Machine Learning (AutoML)

## NEAS Framework

The proposed **Neuro-Evolutionary Architecture Search (NEAS)** framework combines structural exploration and parameter optimisation.

The framework incorporates:

1. Variable-length graph-based genome representation
2. Population-based evolutionary search
3. Tournament selection
4. Two-point crossover
5. Gaussian mutation
6. Age-based regularisation
7. Weight-sharing super-network evaluation
8. Online GraphSAGE surrogate screening
9. Gradient-based fine-tuning

The framework is designed to use evolutionary computation for exploring neural network structures while applying deep-learning optimisation to refine promising architectures.

## Research Objectives

The study investigates how evolutionary search and deep-learning optimisation can be integrated into a practical automated architecture-discovery pipeline.

Particular attention is given to:

- Efficient exploration of neural architecture spaces
- Surrogate-assisted fitness evaluation
- Reduction of computational cost during architecture search
- Preservation of population diversity
- The roles of crossover and mutation
- The effect of age-based regularisation
- Gradient-based refinement of selected architectures

## Benchmarks

The reported experiments evaluate NEAS using:

- **CIFAR-10**
- **ImageNet-16-120 (NAS-Bench-201)**
- **WikiText-103**

The framework is compared with established neural architecture search approaches, including **DARTS, AmoebaNet-A, ENAS, and random search with weight sharing**.

## Reported CIFAR-10 Result

The paper reports the following CIFAR-10 comparison:

| Method | Test Error (%) | Search Cost |
|---|---:|---:|
| NEAS | 2.51 ± 0.07 | 0.9 GPU-days |
| DARTS | 2.76 ± 0.09 | 4.0 GPU-days |
| AmoebaNet-A | 3.12 ± 0.19 | 3150 GPU-days |
| ENAS | 2.89 ± 0.11 | 0.5 GPU-days |

These values are reported in the research paper and should be interpreted within the experimental setup and limitations described in the manuscript.

## Repository Contents

This is a **paper-only public repository**.

Currently, the repository contains the research paper:

```text
NEAS-Neuro-Evolutionary-Architecture-Search/
│
├── README.md
└── Neuro-Evolutionary_Design_and_Architecture.pdf
```

The repository is intended to provide public access to the paper for academic reference and research communication.

## Research Paper

**Full Paper:**  
`Neuro-Evolutionary_Design_and_Architecture.pdf`

The paper contains the complete research background, literature review, methodology, experimental design, results, discussion, conclusion, and references.

## Authors

**Idowu Mayowa Opakunle¹**  
**Omotoso Oluyemisi Adefunke²**  
**Akinwole Agnes Kikelomo¹**

¹ Department of Computer Science  
² Department of Computer and Information Science  
**Lead City University, Ibadan, Nigeria**

## Keywords

Neuro-evolution; Genetic algorithms; Neural architecture search; Surrogate-assisted optimisation; Graph neural networks; Deep learning; Automated machine learning; AutoML.

## Citation

If you reference this paper in academic or research work, please cite:

> Opakunle, I. M., Adefunke, O. O., & Kikelomo, A. A. *Neuro-Evolutionary Design and Architecture: Bridging Genetic Algorithms and Deep Learning for Automated Model Discovery.*

Formal publication details can be added to this citation once the paper receives its final publication information.

## Repository Purpose

This repository is provided as a **public academic record and access point for the research paper**.

It is intended to make the paper easily accessible to researchers, students, academics, reviewers, and other interested readers.

## Status

**Research Paper Repository**

The repository currently provides the paper document only. Additional research materials may be added in the future where appropriate.

---

**© 2026 The Authors**