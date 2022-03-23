Author: Enrique Pérez-Montero (Instituto de Astrofísica de Andalucía - CSIC. Apdo. 3004, 15080, granada, Spain)

PDF: [[download|Tutorial/tutorial_202203.pdf]]

## General description

### What is HII-CHI-Mistry and where can it be found?

Ionised gaseous nebulae are ubiquitous objects in the Universe that provide information about the galaxies where they are located by means of their bright emission lines. Among the different properties that we can derive from them are the relative chemical abundances of the observed ions, the excitation of the gas or the effective hardening of the ionising source. HII-CHI-Mistry (hereinafter, HCm) is a collection of `Python` scripts that help to analyse the observational the observational information from several bright emission lines observed in the ultraviolet, optical or infrared ranges of the spectrum, comparing them with predictions from large grids of photoionization models and providing estimates with their errors for some derived properties, adapting the accuracy of the solutions to the used input lines and their uncertainties.

HCm for the calculation of chemical abundances presents three main advantages in relation to other model-based solutions, including: 

1. The results are totally consistent with the so-called direct method, based on the previous determination of the electron temperature. This is true when the flux of an auroral line, such as [OIII] λ4363AA, is not used (see [Pérez-Montero 2014](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/wiki/Papers#pérez-montero-2014)).
2. HCm provides consistent solutions independently of the set of input emission lines and their errors. This is especially useful when we want to compare results for different sets of objects observed with different spectral ranges or redshifts.
3. As HCm provides independent solutions for N/O (in the optical and infrared) and C/O (in the ultraviolet), it allows the used from N or C emission lines for the derivation of O/H and N/O or C/O.

In this tutorial I explain the features of the different versions of the code and its instructions of use, along with its limitations and future expected improvements. There are four versions of HCm depending on the spectral range or its use for the determination of chemical abundances or the calculation of the hardening of the ionizing source. These are:

- *HII-CHI-Mistry* (available [here](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/tree/main/HCm-opt)): The original HCm package described in [Pérez-Montero (2014)](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/wiki/Papers#pérez-montero-2014) fir the analysis of gaseous nebulae ionized by massive young star clusters and in [Pérez-Montero et al. (2019a)](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/wiki/Papers#pérez-montero-et-al-2019a) for Narrow Line Regions (NLR) ionized by Active Galactic Nuclei (AGN), used to derive the total oxygen abundance (12+log(O/H), hereafter O/H), the nitrogen-to-oxygen abundance ratio (log(N/O), hereafter N/O) and the ionization parameter (log(U)), using optical emission lines from [OII] λ3727AA up to [SII] λλ6717+6731AA.

- *HII-CHI-Mistry-UV* (available [here](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/tree/main/HCm-uv)): Described in [Pérez-Montero & Amorín (2017)](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/wiki/Papers#pérez-montero--amor%C3%ADn-2017), it calculates O/H, the carbon-to-oxygen abundance ratio (log(C/O), hereafter C/O) and log(U), using ultraviolet emission lines from Lyα λ1216AA up to CIII] λ1909AA.

- *HII-CHI-Mistry-IR* (available [here](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/tree/main/HCm-ir)): Described in [Fernández-Ontiveros et al. (2021)](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/wiki/Papers#fernández-ontiveros-et-al-2021), it calculates O/H, N/O and log(U), using infrared emission lines from Brα λ4.05μm up to [NII] λ205μm.

- *HII-CHI-Mistry-Teff* (available [here](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/tree/main/HCm-teff)): It calculates the equivalent effective temperature (T<sub>*</sub>) and log(U) using optical emission lines and O/H, as described in [Pérez-Montero et al. (2019b)](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/wiki/Papers#pérez-montero-et-al-2019b). It can also be used to derive the fraction of escaping photons for objects with HeII λ4686AA as described in [Pérez-Montero et al. (2020)](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/wiki/Papers#pérez-montero-et-al-2020).

All versions of HCm have been writing in `Python` and should work for both versions 2 and 3. All can be downloaded from this [repository](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry) or the [webpage](http://www.iaa.es/epm/HII-CHI-mistry.html) of HCm. In this document I describe features for the public versions of HCm 5.2 and equivalents for other versions, which require the `Python` library `NumPy`. Each package contains the corresponding script (named with `.py` extension), an `ascii` file with instructions, an input text file example, different libraries containing the information from the models, and template files with information about constrained sub-grids used by the code in absence of certain emission lines. 

If downloaded from the [webpage](http://www.iaa.es/epm/HII-CHI-mistry.html), all files from a particular version are included in a compressed `tar.gz` file, which can be uncompressed using from a terminal prompt the command:
```bash
tar xvfz HCm_v5.21.tar.gz
```
The above command will generate a folder named HCm_v5.21 with all files and folders for the code. To uncompressed the file a particular directory, it can be done with the command:
```bash
tar xvfz HCm_v5.21.tar.gz -C /PATH-TO-DIRECTORY/
```

If downloaded using `GitHub`, make sure you have installed on your computer [Subversion package](https://subversion.apache.org/packages.html). Open a terminal prompt and move to the desired folder with the command:
```bash
cd /PATH-TO-DIRECTORY
```
And then retrieved the desired version of the code by selecting its main folder (HCm-opt, HCm-uv, HCm-ir or HCm-teff) and the subversion:
```bash
Svn checkout https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/truck/HCm-opt/HCm_v5.21
```

### How does the code work?

All versions of HCm performs a bayesian-like approach to derive the chemical abundances, ionization parameter or effective temperature. In brief, for a given property X, the final result is:

<img src="https://render.githubusercontent.com/render/math?math={ \large X_{f} = \frac{ \sum_{i} X_{i}/\chi_{i} }{ \sum_{i} 1/\chi_{i}  } }#gh-light-mode-only">

<img src="https://render.githubusercontent.com/render/math?math={ \color{white} \large X_{f} = \frac{ \sum_{i} X_{i}/\chi_{i} }{ \sum_{i} 1/\chi_{i}  }  }#gh-dark-mode-only">

where X<sub>f</sub> is the result, X<sub>I</sub> are the input values in ach one of the models of the grid, and χ are the weights assigned to each one of the models caulated as the quadratic difference between the observed and the predicted values for some specific emission line ratios:

<img src="https://render.githubusercontent.com/render/math?math={ \large \chi^{2}_{i} = \sum_{j} \frac{ \left( O_{j} - T_{ji} \right)^{2}  }{  O_{j} }}#gh-light-mode-only">

<img src="https://render.githubusercontent.com/render/math?math={ \color{white} \large \chi^{2}_{i} = \sum_{j} \frac{ \left( O_{j} - T_{ji} \right)^{2}  }{  O_{j} }  }#gh-dark-mode-only">

being O<sub>j</sub> and T<sub>ji</sub> the observed and model-based values, respectively, for the considered emission-line dependent ratios. These are described in each one of the papers of the different versions of HCm (see [section](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/wiki/Papers) for more details) as a function of the input emission lines.

The errors assigned to each result are calculated as the quadratic sum between the dispersion off all the results obtained following a Monte-Carlo iteration through the nominal values perturbed with the nominal input observational errors, and the mean of all intrinsic uncertainties assigned to the bayesian process, calculated as:

<img src="https://render.githubusercontent.com/render/math?math={ \large \left( \Delta X_{f} \right) ^{2} = \frac{ \sum_{i} \left( X_{f} - X_{i} \right)^{2}/\chi_{i} }{ \sum_{i} 1/\chi_{i}  } }#gh-light-mode-only">

<img src="https://render.githubusercontent.com/render/math?math={ \color{white} \large \left( \Delta X_{f} \right) ^{2} = \frac{ \sum_{i} \left( X_{f} - X_{i} \right)^{2}/\chi_{i} }{ \sum_{i} 1/\chi_{i}  } }#gh-dark-mode-only">