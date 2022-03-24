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
svn checkout https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/trunk/HCm-opt/HCm_v5.21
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

For those versions of the code aimed at the calculation of chemical abundances, the first iteration is used to provide an estimation for the abundance ion (N for HCm-opt and HCm-ir, or C for HCm-UV), relative to oxygen, as these are based on emission line ratios very low sensitive to log(U). This also has the advantage that the grid can be constrained in a second iteration, once N/O or C/O are fixed, to calculate both O/H and log(U) using N or Clines without any a-priori assumption for the relation between O and the respective secondary element,

In the case of *HCm-Teff* this previous iteration is not performed, but the grid of models is interpolated to fix the value of O/H to the inout value in order to minimized the dependence of both T<sub>*</sub> and log(U) on the metallicity.

## HCm in the optical

### Running the program

To run the HCm version 5.21 (analogous for other versions), we must typed in the terminal prompt:
```bash
python HCm_v5.2.py
```
a text describing the code will appear on the screen and it will ask for the input containing the observational information:
```
-------------------------------------------------
This is HII-CHI-mistry v. 5.21
 See Perez-Montero, E. (2014) and Perez-Montero et al. (2019, 2021) for details
 Insert the name of your input text file with all or some of the following columns:

[OII] 3727
[NeIII] 3868
[OIII] 4363
[OIII] 4959 or [OIII] 5007
[NII] 6584
[SII] 6725 or [SII] 6717 and [SII]6731
with their corresponding labels and errors in adjacent columns
-------------------------------------------------

Insert input file name: 
```

Alternative, the name of the inout file can be typed when the code is invoked, along with the desired number of iterations for the Monte-Carlo Simulation:
```bash
python HCm_v5.2.py input.txt 100
```
although the number of iterations may not be specied, and the code sets 25 by default.

### The input file

The input file must be an `ascii` file, with as many rows as the number of objects or points for which we want to perform the calculation, plus a mandatory first row indicating the labels of each column. Each introduced column represents the identification for each row and the **reddening corrected relative to Hβ fluxes** with their corresponding errors. Prior to version 5.0, all columns must be introduced, with their corresponding errors in adjacent columns. IF information from a column is missing, this column value must be 0. From version 5.0, the first row of labels is mandatory, but the order is not essential and not all the columns need to be introduced. The columns assigned to the errors are neither mandatory. The labels for the emission line in this version are:

- *ID*: To identify each row with a name.<sup>[1](#myfootnote1)</sup>
- *OII_3727* and *eOII_3727*: Emission line ratio [OII] λ3727AA/Hβ and its error. This is assumed to be the addition of [OII] λ3726AA/Hβ and [OII] λ3729AA/Hβ in resolved spectra.
- *NeIII_3868* and *eNeIII_3727*: Emission line ratio [NeIII] λ3868AA/Hβ and its error.
- *OIII_4959* and *eOIII_4959*: Emission line ratio [OIII] λ4959AA/Hβ and its error.
- *OIII_5007* and *eOIII_5007*: Emission line ratio [OIII] λ5007AA/Hβ and its error.<sup>[2](#myfootnote2)</sup>
- *NII_6584* and *eNII_6584*: Emission line ratio [NII] λ6584AA/Hβ and its error.
- *SII_6717* and *eSII_6717*: Emission line ratio [SII] λ6717AA/Hβ and its error.
- *SII_6731* and *eSII_6731*: Emission line ratio [SII] λ6731AA/Hβ and its error.<sup>[3](#myfootnote1)</sup>

Any comments in the input file must be preceded by `#` and written at the beginning of the file.

<sup><a name="myfootnote1">1</a></sup> If missing, the code will assign a number to each row.

<sup><a name="myfootnote2">2</a></sup> When only one of the two strong [OIII] lines is given, the code assumes the theoretical ratio between them into account.

<sup><a name="myfootnote3">3</a></sup> Alternatively it can be given the addition of these two [SII] lines and its propagated error as *SII_6725* and *eSII_6725*.

### Selecting the grid of models

If the input file is correct, the code will ask for the grid of models to perform the calculation. The options are:
```
-------------------------------------------------
Default SEDs
------------
(1) POPSTAR with Chabrier IMF, age = 1 Myr
(2) BPASS v.2.1 a_IMF = 1.35, Mup = 300, age = 1Myr
(3) AGN, double component,  a(UV) = -1.0

Other SED
---------
(4) Different library
-------------------------------------------------
Choose SED of the models:
```

Options (1)-(3) load default libraries downloaded with the code. These grids have been calculated with code `CLOUDY v.17`([Ferland et al. 2017]()) assuming a central ionizing source and a plane-parallel geometry.

- (1) This grid is described in [Pérez-Montero (2014)](https://github.com/Borja-Perez-Diaz/HII-CHI-Mistry/wiki/Papers#pérez-montero-2014) and it has been calculated using `POPSTAR`([Mollá et al. 2009]()) cluster model atmospheres with instantaneous burst at an age f 1 Myr, assumming [Chabrier (2003)]() initial mass function (IMF) and a constant electron density of 100 cm<sup>-3</sup>.
- (2) This grid is described in [Pérez-Montero et al. (2021)]() and it has been calculated with cluster model atmospheres from `BPASS v.2.1` ([Eldridge et al. 2017]()) assuming an instantaneous burst at an age of 1 Myr, an IMF with slope x=-1.35 with an upper mass of 300 solar masses and with binaries, and a constant electron density of 100 cm<sup>-3</sup>. This grid is advisable for the case of Extreme Emission Line Galaxies (EELGs).
- (3) This grid is used to derived chemical abundances in the NLR of AGN and include 4 different grids described in [Pérez-Montero et al. (2019a)](). All models assume a doubled peak power law spectral energy distribution (SED) with a parameter α<sub>UV</sub> = - 1.0 and  an electron density of 500 cm<sup>-3</sup>. If selected, the code will ask for ask for two values: the value for α<sub>OX</sub> (either -0.8 or -1.2) and the value for criterion used to stop models (at an outer radius when the fraction of free electrons is either 98% or 2%). This selection is done via interactive progress:
```
-------------------------------------------------
Choose SED of the models: 3

Choose value for alpha(OX) in the AGN models: [1] -0.8 [2] -1.2:  1

Choose stop criterion in the AGN models: [1] 2% free electrons [2] 98% free electrons:  1
```
- (4) From version version 5.2, the user can introduced his/her personal grid of models. Those grids must be stored in an `ascii` file in the folder "Libraries_opt", with the same format as the default libraries (although the code will automatically check the format of the loaded library and warn the user if some information is missing and which are those missing columns). Until version 5.21, the user should introduced the library sorted by O/H, N/O and U to perform the interpolation. This is no longer required. **IMPORTANT**: Do not delete default libraries since they are used to check format of any extra grid added to the folder.

Default grids cover an input O/H value in the range [6.9, 9.1] in bins of 0.1 dex and N/O in the range [-2.0, 0.0] in bins of 0.125 dex. Regarding log(U), is covered with a resolution of 0.25 dex in the range [-4.0, -1.5] for options (1) and (2) and in the range of [-4.0, -0.5] for AGN grids. Although not mandatory, we suggest that grids introduced by the user (option (4)) present a constant resolution. 

Once the grid of models has been selected, the code will ask for the use of interpolation between the grid of models:
```
Choose models: [0] No interpolated [1] Interpolated:
```
which will increase the resolution by a factor 10 (0.01 dex for O/H, 0.0125 for N/O, 0.025 for log(U)). If the user introduces a grid with variable step, it must present the same resolution as the default libraries.

In a final step, the program will ask for the constraint laws that will be used to limit the grids. This is necessary when a limited set of emission lines is given and the models have to make assumptions on the relations between O/H and N/O (i.e. when N/O cannot be derived) or O/H and U (I.e. when no auroral line is given, so excitation is used to estimate metallicity). For AGN, as for the possible input lines there is a degeneracy of the O2O3 emission-line ratio (see [Pérez-Montero et al. (2019a)]() for discussion details), the code will ask for the preferred log(U) range selected for the calculations: between high-ionization (log(U) ≥ -2.5) or low-ionization (log(U) ≤ -2.5). The prompt terminal will show the options as:
```
Select a file with the constraints to be used to limit the grid of models when the measurement of a quantity is impossible without any relation.


-------------------------------------------------
Default constraints
-------------------
(1) Constraints for Star-Forming Galaxies
(2) Constraints for Extreme Emission Line Galaxies
(3) Constraints for AGNs (no restriction in the ionization parameter)
(4) Constraints for high ionization AGNs (log(U) > -2.5)
(5) Constraints for low ionization AGNs (log(U) < -2.5)

Other constraints
-----------------
(6) Different constraint file
-------------------------------------------------
Choose constraint for the grids:
```
Notice that the user can also introduce a particular file showing her/his own constraint assumption. As in the case of personal grids, the format must similar to the default files and should be located in the folder "Constraints". The code will automatically check the format of the input file and warn the user if the format is incorrect or there are missing columns. **Important**: The code will use as a template for the format the default files, so these files must not be removed.

![**Fig. 1**. At left, relation between total oxygen abundance and ionization parameter for the sample studied in [Pérez-Montero (2014)](). The solid red line encompasses the most probable combination of parameters occupied by the objects. At right, empirical relation between O/H and N/O with the region occupied by the grid of models in case of no available observational information to constrain N/O.](Tutorial/fig1.png)
**Fig. 1**. At left, relation between total oxygen abundance and ionization parameter for the sample studied in [Pérez-Montero (2014)](). The solid red line encompasses the most probable combination of parameters occupied by the objects. At right, empirical relation between O/H and N/O with the region occupied by the grid of models in case of no available observational information to constrain N/O.

After this process, the program will summarise the different grids that are going to be used and the number of models for each grid:
```bash
-------------------------------------------------
Summary of the models
---------------------
Libraries generated with the constraint file: template_OH.dat. The following grids are going to be used:
- Full library (Grid#1): C17_AGN_alpha08_efrac02_CNfix.dat
       Total number of models: 5865
- Library constrained by 12+log(O/H) - log(U) relation (Grid#2): C17_AGN_alpha08_efrac02_CNfix_OH_U_constrained.dat
       Total number of models: 1208
- Library constrained by 12+log(O/H) - log(U) - log(N/O) relation (Grid#3): C17_AGN_alpha08_efrac02_CNfix_OH_U_NO_constrained.dat
       Total number of models: 289
-------------------------------------------------
```

### Results

The code will show on the screen the results for the calculations for each one of the rows, showing as well the ratio of completeness of the task:
```
Calculating...


----------------------------------------------------------------
(%)   ID    Grid  12+log(O/H)  log(N/O)    log(U)
----------------------------------------------------------------
0.0 % NGC435 1  7.89 0.27  -1.03 0.34  -1.92 0.01
1.5 % OBJECT2 1  8.32 0.12  -1.32 0.31  -2.34 0.08
```
At the end, it will create another `ascii` file with all results named in the same way as the input file (removing its extension) and adding "_hcm-output.dat". The first column lists the identification for each row. If this has been not been specified in the input file, a number is assigned. The next columns of this file contain the emission-line fluxes used as input, with their corresponding errors.

The next column is an index that indicates if the whole grid of models has been used or, in contrast, a constrained grid has been used instead. This depends mainly in each row on the introduced emission-lines, as a limited observational set implies additional assumptions to calculate ionic abundances but, as described above, these constraints can be chosen as a function of the models or instead the user can use his/her own.

- An index 1 indicates that the whole grid of models has been used. This is done when a estimation of the electron temperature, similarly as in the direct method (see for instance [Pérez-Montero 2017]()), can be made because both auroral and nebular [OIII] emission lines are present. IF [OIII] λ4363AA is not given, what is a common situation in faint or metal-rich nebulae ([Pérez-Montero & Díaz 2005]()), additional assumptions should be made.
- An index 2 represents the case when electron temperature cannot be estimated and the code assumes an empirical law between O/H and log(U) (see Fig. 1). This relation assumes that metal-poor objects present in average higher excitation and, on the contrary, metal-rich objects have lower excitation. This is the same assumption assumption behind the use of many high- to low-excitation emission-line flux ratios (e.g. O3O2, O3N2) to derive chemical abundances.
- An index 3 denotes the use of a constrained grid assuming an empirical relation between O/h and N/O as shown in Fig. 1. This is necessary in the case that N/O cannot be calculated independently in a first iteration using emission-line ratios such as N2O2 or N2S2. This assumption is behind all strong-line calibrators based on [NII] and implies a constant N/O value for low metallicities  due to a mostly primary production of N, and an increasing N/O with O/H when a certain production of secondary N is assumed. This assumption can lead to non-negligible deviations from the real O/H if N/O does not lie in the expected regime, as discussed in [Pérez-Montero & Contain (2009)]().

The final six columns of the output file give the results for O/H, N/O and log(U) with their corresponding errors. If no solution is found, O/H and U are denoted by 0 and N/O is denoted by -10.

**Tab. 1**. Mean offsets and standard deviation of the residuals of the resulting properties of the resulting properties derived by HCm when `POPSTAR` model for emission lines are used as input as a function of the used emission-line ratios. [OIII]<sub>a</sub> stands for the auroral line at λ4363AA and [OIII]<sub>n</sub> for the nebular lines at λ4959AA and λ5007AA.
| Used lines | Grid | ∆<sub>O/H</sub> | σ<sub>O/H</sub> | ∆<sub>N/O</sub> | σ<sub>N/O</sub> | ∆<sub>U</sub> | σ<sub>U/sub> |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| All lines | 1 | +0.03 | 0.09 | -0.07 | 0.08 | +0.06 | 0.15 |
| [OIII]<sub>a</sub>, [OIII]<sub>n</sub>, [NII], [SII] | 1 | +0.02 | 0.09 | -0.01 | 0.07 | +0.06 | 0.15 |
| [OII], [OIII]<sub>n</sub>, [NII], [SII] | 2 | -0.04 | 0.08 | +0.00 | 0.03 | +0.05 | 0.10 |
| [OIII]<sub>n</sub>, [NII], [SII] | 2 | -0.03 | 0.07 | +0.00 | 0.04 | +0.05 | 0.10 |
| [OII], [OIII]<sub>n</sub>, [NII] | 2 | -0.04 | 0.24 | +0.00 | 0.23 | +0.03 | 0.09 |
| [NII], [SII] | 2 | +0.00 | 0.19 | +0.00 | 0.04 | 0.02 | 0.20 |
| [OIII]<sub>n</sub>, [NII] | 3 | -0.04 | 0.08 |  |  | +0.07 | 0.13 |
| [NII] | 3 | +0.01 | 0.15 |  |  | +0.03 | 0.21 |
| [OII], [OIII]<sub>n</sub> | 3 | +0.00 | 0.01 |  |  | +0.00 | 0.02 |
| [OII], [NeIII] | 3 | -0.01 | 0.02 |  |  | -0.01 | 0.03 |

