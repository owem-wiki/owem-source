---
title: Fick's Laws of Diffusion
layout: default_title
parent: Equations
permalink: /equations/ficks-laws
author: Anderson Fuller
email: anderson.fuller@byu.edu
---

{: .note}
> Fick's laws of diffusion describe diffusion and were first posited by Adolf Fick in 1855 on the basis of largely experimental results. They can be used to solve for the diffusion coefficient, $$D$$. Fick's first law can be used to derive his second law, which in turn is identical to the diffusion equation.
> 
> \- [Wikipedia](https://en.wikipedia.org/wiki/Fick's_laws_of_diffusion)  (Licensed under the [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/))

In electrochemistry, Fick's Laws of Diffusion are fundamental in describing mass transport. Below are the one-dimensional definitions of the two laws:

## Fick's First Law

$$\Large J_i(x,t)=-D_i\frac{\partial C_i(x,t)}{\partial x}$$

## Fick's Second Law

$$\Large \frac{\partial C_i(x,t)}{\partial t}=D_i\frac{\partial^2 C_i(x,t)}{\partial x^2}$$


# Symbols

|       Symbol        |                                                    Meaning                                                     | [Typical Units](/symbols#common-units)/Empirical Value |
| :-----------------: | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| $$\Large J_i(x,t)$$ | Flux of species $$i$$ at position $$x$$ and time $$t$$                                                         | $$\mathrm{mol\cdot cm^{-2}\cdot s^{-1}}$$              |
|   $$\Large D_i$$    | [Diffusion coefficient](/vocab/diffusion#diffusion-coefficient) of species $$i$$                               | $$\mathrm{cm^2\cdot s^{-1}}$$                          |
| $$\Large C_i(x,t)$$ | [Concentration](https://en.wikipedia.org/wiki/Concentration) of species $$i$$ at position $$x$$ and time $$t$$ | $$\mathrm M$$                                          |
|    $$\Large x$$     | Position                                                                                                       | $$\mathrm{cm}$$                                        |
|    $$\Large t$$     | Time                                                                                                           | $$\mathrm s$$                                          |
