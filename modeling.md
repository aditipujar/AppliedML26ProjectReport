---
layout: default
title: "Experimental Design"
nav_order: 5
---

# Experimental Design: Learning and Evaluation 

Our experiments do not follow the standard procedure of train $\rightarrow $ validate $\rightarrow$ test, as there is no "ground truth" that we want to model in a supervised manner. Instead, the principal question we want to answer is: 
### Can cheap offline metrics effectively predict real time playing strength?

The various components of our experimental workflow are represented in the following schematic diagram, and explained more fully below - 



## Models & Rationale
Our value functions were modelled by MLPs that differ in the data recipes they were trained on, and in their size/structure:
<ol>
<li> training data recipe </li>
<li>


<img src="{{ '/assets/img/network-setup.png' | relative_url }}" alt="Overview of the 50 networks: 40 from training data and seeds, 10 from network size variations, compared by offline metrics against Elo" style="max-width:100%; height:auto;">



## Training Method (Validation & Hyperparameter Selection)



## Other Design Choices

<!-- TODO: write this section -->

<!--
Syntax examples (delete this block when done):

Inline equation: $a^2 + b^2 = c^2$

Display equation:
$$
\mathcal{L}(\theta) = -\sum_i \log p_\theta(y_i \mid x_i)
$$

Image:
<img src="{{ '/assets/img/example.png' | relative_url }}" alt="Describe the figure" width="600">
-->

---

[← Previous]({{ '/preprocessing/' | relative_url }}) | [Next →]({{ '/results/' | relative_url }})
