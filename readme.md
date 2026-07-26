# Spin-Squeezed States Notebook

This repository contains an introductory computational notebook on spin-squeezed states:

- [`spin_squeezed_states_gentle_introduction.ipynb`](spin_squeezed_states_gentle_introduction.ipynb)

## Prompt used to create the notebook

The notebook was created from the following prompt:

> Using *Kitagawa and Ueda (1993), “Squeezed spin states”* as the primary reference, create an `.ipynb` notebook that gently introduces students to spin-squeezed states. Include static and dynamic plots demonstrating how squeezed spin states are generated from coherent spin states. End with an introduction to their application in optical atomic clocks.

The reference supplied with the prompt was:

> M. Kitagawa and M. Ueda, “Squeezed spin states,” *Physical Review A* **47**, 5138–5143 (1993).  
> DOI: https://doi.org/10.1103/PhysRevA.47.5138

## Notebook contents

The notebook covers:

- collective spins and coherent spin states;
- the standard quantum limit and quantum projection noise;
- one-axis twisting under \(H=\hbar\chi J_z^2\);
- Kitagawa–Ueda and Wineland squeezing parameters;
- static Husimi-distribution and squeezing plots;
- an interactive twisting-time slider;
- over-twisting and the loss of metrological usefulness;
- Ramsey spectroscopy and spin-squeezing-enhanced optical atomic clocks.

The notebook uses NumPy, Matplotlib, IPython, and ipywidgets.
