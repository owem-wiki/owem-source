---
title: Cyclic Voltammetry
layout: default_title
parent: Methods
permalink: /methods/cyclic-voltammetry
author: Anderson Fuller
email: anderson.fuller@byu.edu
---

Cyclic voltammetry (CV) is one of the most regularly used electrochemical methods.

Strictly speaking, it is extension of [linear sweep voltammetry](/methods/linear-sweep-voltammetry) and is a [voltammetric method](/methods#voltammetry).

# Applied Waveform
![](/owem-source/assets/CV_waveform.png)

|        Symbol        |      Parameter      | [Typical Units](/symbols#common-units) |
| :------------------: | ------------------- | -------------------------------------- |
|    $$\Large E_i$$    | Initial potential   | $$\mathrm V$$                          |
| $$\Large E_\lambda$$ | Switching potential | $$\mathrm V$$                          |
| $$\Large t_\lambda$$ | Switching time      | $$\mathrm s$$                          |
| $$\Large \nu$$ (nu)  | Scan rate           | $$\mathrm{V/s}$$                       |


The slope of the CV's waveform is the **scan rate** and can be calculated using the switching potential and the switching time:

$$\Large \nu=\left|\frac{E_i-E_\lambda}{t_\lambda}\right|$$

Due to the cyclic nature of CV, the scan rate is conventionally reported as positive.

The applied waveform can be described mathematically as the following:

$$\Large E(t)=\cases{   
    E_i&if  $t<0$\\
    E_i-\nu t&if  $0\le t< t_\lambda$\\
    E_i-E_\lambda+\nu t&if  $t_\lambda\le t<2t_\lambda$
}$$

# Typical Response
## Reversible, Soluble-Soluble (RSS)
Reversible, soluble-soluble CVs have a typical response similar to the figures below. 

The relations are described by the [Randles-&Scaron;ev&#269;&iacute;k Relations](/equations/randles-sevcik).

![](/owem-source/assets/CV_response_time_RSS.png)
![](/owem-source/assets/CV_response_RSS.png)

## Reversible, Soluble-Insoluble

**Work in progress**

## Quasireversible

## Irreversible