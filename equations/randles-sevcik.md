---
title: Randles-&Scaron;ev&#269;&iacute;k Relations
layout: default_title
parent: Equations
permalink: /equations/randles-sevcik
author: Anderson Fuller
email: anderson.fuller@byu.edu
---

The Randles-&Scaron;ev&#269;&iacute;k relations[^1]<sup>,</sup>[^2] consist of three equations that characterize a [cyclic voltammogram](/methods/cyclic-voltammetry) (CV) of a [reversible](/vocab/reversibility) [soluble-soluble](/vocab/solubility) reaction.

{: .note-title}
> On this page
> <!-- Table of contents -->
> - TOC
> {:toc}

---

For CVs of other reactions:
* Reversible, soluble-insoluble: [Berzins-Delahay relations](/equations/berzins-delahay)
* Quasireversible
* Irreversible: [Delahay relations](/equations/delahay)

The equations below are described when the **forward scan is in the cathodic direction**:

![](/owem-source/assets/CV_waveform.png)

For a reversible soluble-soluble reaction, the response should look like the following:

![](/owem-source/assets/CV_response_RSS.png)

Where:

|        Symbol        |                                              Name                                              |                                          Meaning                                          |
| :------------------: | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
|    $$\Large i_b$$    | Baseline current density                                                                       | The baseline current density before the [analyte](/vocab/analyte) reacts                  |
|  $$\Large i_{p,c}$$  | Peak cathodic current density                                                                  | The maximum cathodic current density                                                      |
| $$\Large i_{p,c/2}$$ | Half-peak cathodic current density                                                             | The current density halfway between halfway between $$\Large i_b$$ and $$\Large i_{p,c}$$ |
|  $$\Large E_{p,c}$$  | Peak cathodic potential                                                                        | The potential where $$\Large i_{p,c}$$ occurs                                             |
| $$\Large E_{p,c/2}$$ | Half-peak cathodic potential  (not to be confused with $$E_{1/2}$$, the half-*wave* potential) | The potential where $$\Large i_{p,c/2}$$ occurs                                           |

# Equations

## Peak Cathodic Current Density ($$\large i_{p,c}$$)


$$\Large i_{p,c}=-0.4463\cdot C^*_\text{ox}\sqrt{\dfrac{n^3F^3D_\text{ox}\nu}{RT}}$$

## Peak Cathodic Potential ($$\large E_{p,c}$$)

$$\Large E_{p,c}=E^{\circ^\prime}+\frac{RT}{nF}\left[\ln\left(\sqrt\frac{D_\text{red}}{D_\text{ox}}\right)-1.109\right]$$

## Peak Separation ($$\large \Delta E_{p,c}$$)

$$\Large\Delta E_{p,c}=|E_{p,c}-E_{p,c/2}|=2.20\frac{RT}{nF}$$

Wondering where these constants come from? See this [supplementary article](/supplementary/cv-constants).

# Symbols

|           Symbol            |                                                  Meaning                                                  | [Typical Units](/symbols#common-units)/Empirical Value |
| :-------------------------: | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
|     $$\Large i_{p,c}$$      | Peak cathodic current density                                                                             | $$\mathrm A$$                                          |
|  $$\Large C_\text{ox}^*$$   | [Concentration](https://en.wikipedia.org/wiki/Concentration) of the oxidized species in the bulk solution | $$\mathrm M$$                                          |
|        $$\Large n$$         | Number of electrons exchanged                                                                             | (n/a)                                                  |
|        $$\Large F$$         | [Faraday constant](https://en.wikipedia.org/wiki/Faraday_constant)                                        | $$\mathrm{96,485\ C\cdot mol^{-1}}$$                   |
|   $$\Large D_\text{ox}$$    | [Diffusion coefficient](/vocab/diffusion#diffusion-coefficient) of the oxidized species                   | $$\mathrm{cm^2\cdot s^{-1}}$$                          |
|   $$\Large D_\text{red}$$   | [Diffusion coefficient](/vocab/diffusion#diffusion-coefficient) of the reduced species                    | $$\mathrm{cm^2\cdot s^{-1}}$$                          |
|     $$\Large\nu$$ (nu)      | Voltage scan rate of                                                                                      | $$\mathrm{V\cdot s^{-1}}$$                             |
|        $$\Large R$$         | [Gas constant](https://en.wikipedia.org/wiki/Gas_constant)                                                | $$\mathrm{8.314\ J\cdot K^{-1}\cdot mol^{-1}}$$        |
|        $$\Large T$$         | Temperature                                                                                               | $$\mathrm K$$                                          |
|     $$\Large E_{p,c}$$      | Peak cathodic potential                                                                                   | $$\mathrm V$$                                          |
|    $$\Large E_{p,c/2}$$     | Half-peak cathodic potential (not to be confused with $$E_{1/2}$$, the half-*wave* potential)             | $$\mathrm V$$                                          |
| $$\Large E^{\circ^\prime}$$ | [Formal Reduction Potential](/vocab/formal-reduction-potential)                                           | $$\mathrm V$$                                          |

# Assumptions/Caveats
* **Only for [reversible](/vocab/reversibility) [soluble-soluble](/vocab/solubility) reactions**
* Zero [resistance](/vocab/resistance) (or fully [$$iR$$ compensated](/vocab/ir-compensation))
* [One-dimensional](/vocab/one-dimensional) [semi-infinite linear diffusion](/vocab/semi-infinite-linear-diffusion)
* "True linear" sweep (not staircase)
* Zero [convection](/vocab/convection)
* Zero [migration](/vocab/migration) of the analyte
* Zero [double-layer](/vocab/double-layer) effects
* Only one analyte reacting within the electrochemical window of the CV

# Interactive Module
**Work in progress**

# Experimental Tips
**Work in progress**

# History
**Work in progress**

# Related Pages

* [Cyclic voltammetry](/methods/cyclic-voltammetry)
* [Derivation of the Randles-&Scaron;ev&#269;&iacute;k relations](/supplementary/cv-constants#randles-&scaron;ev&#269;&iacute;k)

# Other Resources
* [Bard, Faulkner, & White](/bard-faulkner-white) 7.2 (pages 313-317)
* [Compton & Banks](/compton-banks) 4.5 (pages 126-132)

# References

[^1]:
    J. E. B. Randles, “A cathode ray polarograph. Part II.—The current-voltage curves,” *Trans. Faraday Soc.*, vol. 44, no. 0, pp. 327–338, 1948, doi: [10.1039/TF9484400327](https://doi.org/10.1039/TF9484400327).

[^2]:
    A. &Scaron;ev&#269;&iacute;k, “Oscillographic polarography with periodical triangular voltage,” *Collect. Czech. Chem. Commun.*, vol. 13, pp. 349–377, 1948, doi: [10.1135/cccc19480349](https://doi.org/10.1135/cccc19480349).
