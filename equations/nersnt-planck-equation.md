---
title: Nernst-Planck Equation
layout: default_title
parent: Equations
permalink: /equations/nernst-planck-equation
author: Anderson Fuller
email: anderson.fuller@byu.edu
---

{: .note }
> The Nernst–Planck equation is a conservation of mass equation used to describe the motion of a charged chemical species in a fluid medium. It extends Fick's law of diffusion for the case where the diffusing particles are also moved with respect to the fluid by electrostatic forces. It is named after Walther Nernst and Max Planck. 
>
> \- [Wikipedia](https://en.wikipedia.org/wiki/Nernst%E2%80%93Planck_equation) (Licensed under the [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/))

**Work in progrress**

Describes the total [flux](/vocab/flux) of a species as the result of three mass-transfer phenomena:
* [diffusion](/vocab/diffusion),
* [migration](/vocab/migration), and
* [convection](/vocab/convection).

# Equation

$$\Large J_i(x,t)=-\ {\color{#264caf}\underbrace{D_i\frac{\partial C_i(x,t)}{\partial x}}_\text{Diffusion}}\ -\ {\color{#e94c4c}\underbrace{\frac{nF}{RT}D_iC_i(x,t)\frac{\partial\phi(x,t)}{\partial x}}_\text{Migration}}\ +\ {\color{#009c7b}\underbrace{C_i(x,t)\upsilon(x,t)\vphantom{\frac\ \ }}_\text{Convection}}$$

# Assumptions/Caveats

* Only describes flux in one dimension.