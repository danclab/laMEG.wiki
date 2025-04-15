# MRI sequences

This page outlines the MRI protocols required for laminar MEG studies. MRIs are used for two key purposes:
1. [[Headcast Construction]]: to extract an accurate scalp surface and minimize co-registration error.
2. Forward modelling: to define dipole location and orientation constraints for source reconstruction via accurate cortical surface extraction.

***

## Overview of Required Sequences
### 1. Scalp Surface for Head-cast Construction
For accurate head-cast design, a short, motion-robust scan is needed to capture the scalp without skin distortion (Meyer et al., 2017). We recommend:

* **1.0 mm isotropic T1-weighted MPRAGE**
  * Acquisition time: ~3–4 minutes
  * No padding or foam inserts
  * Fast Water Excitation or Fat Saturation recommended
  * Head straight (neutral neck position)

See [[Headcast Construction]] for details.

***

### 2. Cortical Surface Extraction for Source Modelling
Accurate white and pial surface reconstructions are essential for laminar inference. This requires high-resolution structural images:

* **0.8 mm T1-weighted MPRAGE**
* **0.8 mm T2-weighted SPACE (or equivalent)**

These are combined in FreeSurfer to improve pial surface accuracy.

We previously used 0.8 mm Multi-Parameter Maps (MPMs) (Bonaiuto et al., 2018), but now typically use 0.8 mm T1w + T2w as this improves pial surface quality and reduces motion artifacts.

***

### 3. Multi-Echo FLASH (MEF) for BEM and Scalp Surfaces
If you want to generate Boundary Element Models (BEMs), we recommend:
* **Multi-echo FLASH (MEF) scans**
  * 1.0 mm isotropic
  * Two flip angles (e.g., 5° and 30°)
  * 8 echo times (e.g., as in Fischl et al., 2004)
  * Acquisition time: ~9 minutes per flip angle

The MEF can be used to extract scalp/skull surfaces for BEMs and potentially for head-cast design as well.

***

## Recommended Protocol Summary
| Purpose | Sequence | Resolution | Duration |
|:------------------:|:----------------------:|:------:|:--------:|
| Head-cast design   | T1w MPRAGE             | 1.0 mm | ~3–4 min |
| Surface extraction | T1w MPRAGE + T2w SPACE | 0.8 mm | ~11 min  |
| BEM construction   | ME-FLASH (2 flips)     | 1.0 mm | ~18 min  |

You can also consider MEMPRAGE or MP2RAGE for improved T1 contrast, but scan times are typically prohibitive for 0.8 mm resolution.

***

## Resolution Comparison
Below is a comparison of surfaces extracted from 1.0 mm vs 0.8 mm data. Note the improved smoothness and cortical ribbon separation in the 0.8 mm surfaces.
### 1mm
![surfs_1 0mm](https://github.com/user-attachments/assets/0f9781dd-fde1-4803-83a5-583a75d0d212)
### 0.8mm:
![surfs_0 8mm](https://github.com/user-attachments/assets/7d1251b4-6d52-4b81-8f4a-32d9e3bc414f)

***

## Notes
* We recommend acquiring T1 and T2 with similar bandwidths to minimize geometric distortions.
* Use Fat Saturation or Fast Water Excitation to suppress lipid artifacts.
* For Siemens scanners, GRAPPA and CAIPIRINHA can be used to accelerate acquisitions while maintaining SNR.

***

## References
Bonaiuto et al., eLife (2018): Lamina-specific cortical dynamics in human visual and sensorimotor cortices https://doi.org/10.7554/eLife.33977​

Meyer et al., J Neurosci Methods (2017): Flexible head-casts for high spatial precision MEG https://doi.org/10.1016/j.jneumeth.2016.11.009​