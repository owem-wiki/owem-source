---
title: Nernst Equation
layout: default_title
parent: Equations
permalink: /equations/nernst-equation
author: Anderson Fuller
email: anderson.fuller@byu.edu
---

{: .note }
> Fundamental equation in electrochemistry that describes the dependence of the equilibrium electrode potential on the composition of the contacting phases.
> 
> \- [IUPAC Gold Book](https://doi.org/10.1351/goldbook.09068)  (Licensed under the [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/))


Relates the [reaction potential](/vocab/reaction-potential) (in volts)  of a [half-cell reaction](/vocab/half-cell-reaction) to the [activity](https://en.wikipedia.org/wiki/Thermodynamic_activity) of the reduced and oxidized species. To relate the equilibrium potential to concentration, use the [simplified Nernst equation](#simplified-nernst-equation) below. Not to be confused with the [Nernst-Planck Equation](/equations/nernst-planck-equation).

# Equation

$$\Large E=E^\circ+\frac{RT}{nF}\ln\left(\frac{a_\text{ox}^{\nu_\text{ox}}}{a_\text{red}^{\nu_\text{red}}}\right)$$

# Simplified Nernst Equation

$$\Large E=E^{\circ^\prime}+\frac{RT}{nF}\ln\left(\frac{C_\text{ox}}{C_\text{red}}\right)$$

# Assumptions/Caveats

Only applicable for [reversible](/vocab/reversibility) or "Nernstian" reactions.

# Symbols

|            Symbol             |                                                    Meaning                                                    | [Typical Units](/symbols#common-units)/Empirical Value |
| :---------------------------: | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
|         $$\Large E$$          | [Potential](/vocab/potential)                                                                                 | $$\mathrm V$$                                          |
|      $$\Large E^\circ$$       | [Standard Reduction Potential](/vocab/standard-reduction-potential)                                           | $$\mathrm V$$                                          |
|  $$\Large E^{\circ^\prime}$$  | [Formal Reduction Potential](/vocab/formal-reduction-potential)                                               | $$\mathrm V$$                                          |
|         $$\Large R$$          | [Gas constant](https://en.wikipedia.org/wiki/Gas_constant)                                                    | $$\mathrm{8.314\ J\cdot K^{-1}\cdot mol^{-1}}$$        |
|         $$\Large T$$          | Temperature                                                                                                   | $$\mathrm K$$                                          |
|         $$\Large n$$          | Number of electrons exchanged                                                                                 | (n/a)                                                  |
|         $$\Large F$$          | [Faraday constant](https://en.wikipedia.org/wiki/Faraday_constant)                                            | $$\mathrm{96,485\ C\cdot mol^{-1}}$$                   |
|    $$\Large a_\text{ox}$$     | [Activity](/vocab/activity) of the oxidized species at the electrode surface                                  | Dimensionless                                          |
|    $$\Large a_\text{red}$$    | [Activity](/vocab/activity) of the reduced species at the electrode surface                                   | Dimensionless                                          |
| $$\Large\nu_\text{ox}$$ (nu)  | Stoichiometric coefficient of the oxidized species (not to be confused with scan rate)                        | (n/a)                                                  |
| $$\Large\nu_\text{red}$$ (nu) | Stoichiometric coefficient of the reduced species (not to be confused with scan rate)                         | (n/a)                                                  |
|    $$\Large C_\text{ox}$$     | [Concentration](https://en.wikipedia.org/wiki/Concentration) of the oxidized species at the electrode surface | $$\mathrm M$$                                          |
|    $$\Large C_\text{red}$$    | [Concentration](https://en.wikipedia.org/wiki/Concentration) of the reduced species at the electrode surface  | $$\mathrm M$$                                          |