# Headcast Construction
Individualized headcasts substantially reduce head motion and coregistration error in MEG, enabling sub-millimeter within-session stability and high between-session reproducibility​ ([Meyer et al., 2017](https://doi.org/10.1016/j.jneumeth.2016.11.009​)). This page describes current best practices for designing and using headcasts in laminar MEG studies.


![20230208_151804_cropped](https://github.com/user-attachments/assets/c3661b13-d3a3-45dd-a1b8-c815b15fa905)

***

## Purpose of Headcasts
Headcasts serve two critical roles:
1. **Motion stabilization** – Minimizing head movement during MEG improves source localization accuracy.
2. **Coregistration accuracy** – Fiducial coil locations must be known with high precision to align MEG with MRI. The headcast helps stabilize these.

***

## Historical Approach
In early implementations​ ([Meyer et al., 2017](https://doi.org/10.1016/j.jneumeth.2016.11.009​)):
* A **T1-weighted MRI** was acquired with no padding or headphones to avoid scalp distortion.
* The scalp surface was extracted from the MRI using SPM12.
* Fiducial coil positions were **digitally modeled and incorporated into the headcast design**.
* The resulting polyurethane headcast included **indents** for nasion and peri-auricular fiducial coils.

![summary_ cropped](https://github.com/user-attachments/assets/82c184d9-0de3-4856-abb1-e439bd7718aa)

This approach achieved <2 mm between-session repositioning error and <0.75 mm within-session motion​ ([Meyer et al., 2017](https://doi.org/10.1016/j.jneumeth.2016.11.009​)). However, it assumes the head and coils never shift relative to the cast.

***

## Current Approach: Fiducials on the Subject
We now recommend **attaching HPI coils directly to the subject's head** and digitizing their positions independently. This avoids inaccuracies due to slippage or skin movement between sessions. The workflow is:
1. Tape **fiducial coils (HPI coils)** to the subject's head.
2. Perform a 3D scan of the subject’s face and head with coils in place. We use an [Artec Eva 3D scanner](https://www.javelin-tech.com/3d/3d-scanners/artec-eva/) for this. We're currently experimenting with an [Einscan H2](https://www.einscan.com/handheld-3d-scanner/einscan-h/).
3. Align this scan to the MRI-derived scalp surface.
4. Extract fiducial coordinates in MRI space and use them for source reconstruction.

See the [[Obtaining Fiducial Coordinates]] for full instructions.

***

## Types of Headcasts
Several types of headcasts are available:

**1. Flexible Foam Headcasts**

Constructed using a 3D-printed positive of the head and poured polyurethane foam​. These are labor-intensive and messy if you make them yourself. If you are a glutton for punishment, check out the [Donder's guide to head-cast design and construction](https://github.com/Donders-Institute/meg_headcast). These types of head-casts can also be purchased from [Chalk studios](https://www.chalkstudios.co.uk/3d-printed-helmets-for-meg)
Cost: ~900 EUR from Chalk, nearly free if you make them yourself.

![20230131_104040(0)](https://github.com/user-attachments/assets/e91cfb68-580f-4c5a-834b-2a2155ce211b)
![20230417_144319](https://github.com/user-attachments/assets/de3c5e10-286d-48a7-bcea-7e8dcf0aa511)

**2. 3D-Printed Lattice Headcasts**

Printed directly from a solid 3D design using TPU-based lattice designs​. These headcasts are more breathable and comfortable. We start with a solid 3d design following procedures similar to those in the [Donders guide to head-cast design and construction](https://github.com/Donders-Institute/meg_headcast), and use [Sculpteo's](https://info.sculpteo.com/hubfs/Case%20studies/EN%20-%20Customer%20Story%20-%20Adaptable%20helmet%20for%20neuroscience.pdf) services to convert this to a lattice design and print it using Thermoplastic Polyurethane (TPU) powder.
Cost: ~1000 EUR from Sculpteo

![20230331_144521](https://github.com/user-attachments/assets/d27fed8b-a858-4433-b401-fff606f39cc0)
![20230331_154805](https://github.com/user-attachments/assets/519dd56d-ad0d-4ca8-b601-ebfe8488e373)


**3. Generic Headcasts + Motion Compensation**

It may also be possible to use generic headcasts in conjunction with movement compensation using MaxFilter or other motion regression techniques ([Stolk et al., 2013](https://doi.org/10.1016/j.neuroimage.2012.11.047); [Messaritaki et al., 2017](https://doi.org/10.1016/j.neuroimage.2017.07.038)), however laminar analysis of such data has never been tested.

***

## Recommended Protocol
* Acquire a **1.0 mm isotropic T1 MRI** for headcast design (or use scalp surfaces derived from multi-Echo FLASH scans; see [[MRI sequences]])
* Perform a **3D scan of the subject’s face** with fiducials taped in place
* Use alignment scripts to **coregister the 3D scan to the MRI**
* Convert fiducial coordinates from 3D scan space to MRI space and use these for all MEG analyses (see [[Obtaining Fiducial Coordinates]])
* Consider pilot testing with repeated "sessions" involving exiting and re-rentering the scanner to verify within- and between-session stability

***

## Notes
Foam headcasts may be hot or cause pressure points; lattice alternatives improve comfort​, but can cause a waffle-like pattern on the forehead (this is temporary)! Most head-casts need to be adjusted, especially when the subject has thick hair as this is not picked up by the MRI. It may be possible to thread some of their hair through the holes in the lattice design, or it may be better to design the headcast from a 3D scan of the subject's entire head rather than an MRI. In any case, it is important to have the subject's try on the headcast before installation in the scanner to ensure that it is comfortable. See a video of the the [procedure](https://www.youtube.com/watch?v=tVozndvAgyw).

Do not use headcasts in the supine position unless you have mechanism in place to ensure that the chair cannot move relative to the dewar in order not to risk spinal injury.

***

## References
Messaritaki et al., NeuroImage (2017): Assessment and elimination of the effects of head movement on MEG resting-state measures of oscillatory brain activity https://doi.org/10.1016/j.neuroimage.2017.07.038

Meyer et al., J Neurosci Methods (2017): Flexible head-casts for high spatial precision MEG https://doi.org/10.1016/j.jneumeth.2016.11.009​

Stolk et al., NeuroImage (2013): Online and offline tools for head movement compensation in MEG https://doi.org/10.1016/j.neuroimage.2012.11.047

Sculpteo Case Study (2023), [Adaptable helmet for neuroscience.](https://info.sculpteo.com/hubfs/Case%20studies/EN%20-%20Customer%20Story%20-%20Adaptable%20helmet%20for%20neuroscience.pdf)

***

*With thanks to [Denis Schwartz](mailto:denis.schwartz@inserm.fr) and [Sebastien Daligault](mailto:sebastien.daligault@inserm.fr) (CERMEP Lyon) for developing the current workflow.*