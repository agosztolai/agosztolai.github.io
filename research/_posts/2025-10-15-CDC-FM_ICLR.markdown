---
layout: paper
slug: carre-du-champ-flow-matching
redirect_from: "/research/generative modelling/geometry/machine learning/computational neuroscience/2025/09/15/CDC-FM_ICLR.html"
description: "Carré du champ flow matching (CDC-FM) uses geometry-aware noise to give generative models a better quality-generalisation tradeoff. ICLR 2026."
title: "Carré du champ flow matching: better quality-generalisation tradeoff in generative models"
date: 2025-9-15 13:23
categories: [generative modelling, geometry, machine learning, computational neuroscience]
authors:  Bamberger, J., Jones, I., Duncan, D., Bronstein, M., Vandergheynst, P., Gosztolai, A.
journal: ICLR 
year: 2026
thumb: cdc-fm.jpg
paperurl: https://openreview.net/forum?id=psmrKQ5lJe
codeurl: https://github.com/Dynamics-of-Neural-Systems-Lab/cdc-fm
---

## Generative models that generalise rather than memorise

Deep generative models often face a fundamental tradeoff: high sample quality can come at the cost of memorisation, where the model reproduces its training data rather than generalising across the underlying data geometry.

## Geometry-aware noise for flow matching

Carré du champ flow matching (CDC-FM) is a generalisation of flow matching (FM) that improves this quality-generalisation tradeoff by regularising the probability path with geometry-aware noise. Standard FM uses homogeneous, isotropic noise. CDC-FM replaces it with spatially varying, anisotropic Gaussian noise whose covariance captures the local geometry of the latent data manifold. We prove that this geometric noise can be optimally estimated from the data, and that the estimate scales to large datasets.

## Results

We evaluated CDC-FM on diverse datasets (synthetic manifolds, point clouds, single-cell genomics, animal motion capture and images) and with various neural network architectures (MLPs, CNNs and transformers). CDC-FM consistently offers a better quality-generalisation tradeoff. The improvements over standard FM are largest in data-scarce regimes and on highly non-uniformly sampled datasets, which are common in AI for science applications.

Our work provides a mathematical framework for studying the interplay between data geometry, generalisation and memorisation in generative models, together with a robust and scalable algorithm that can be readily integrated into existing flow matching pipelines. The code is on [GitHub](https://github.com/Dynamics-of-Neural-Systems-Lab/cdc-fm), and the paper is also on [arXiv](https://arxiv.org/abs/2510.05930).

See also [Riemannian metric matching](/publications/riemannian-metric-matching/) and [diffusion processes on implicit manifolds](/publications/implicit-manifold-diffusions/), which build on the same carré du champ operator.
