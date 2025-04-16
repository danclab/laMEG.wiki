# Obtaining Fiducial Coordinates
This page describes how to obtain the coordinates of fiducial coils (HPI coils) in **native MRI space** using a 3D scan of the subject's head and the scalp surface extracted from their MRI. This is necessary for accurate MEG–MRI coregistration when fiducials are taped directly to the subject, rather than embedded in a headcast.

***

## Overview
The workflow consists of:
1. Identifying fiducial locations in **3D scan-space** from the 3D scan
2. Aligning the 3D scan with the MRI-derived scalp surface
3. Transforming the fiducial coordinates into **MRI space**

This can be done with a combination of manual and automated tools, including [MeshLab](https://www.meshlab.net/), MNE-Python, and custom scripts.

***

## Step-by-Step Instructions
### 1. Get Fiducial Coordinates in 3D Scan Space
Open the 3D scan file (for our scanner, this is an stl file) in MeshLab

![step1](https://github.com/user-attachments/assets/d96d79d6-15c3-4e42-9422-4b4d3e3b97cf)

Identify the center of each HPI coil by double-clicking it

Record the (x, y, z) coordinates shown in the bottom-right panel. These are coordinates of the fiducial coils in 3D scan space.

![step2](https://github.com/user-attachments/assets/86738f70-0186-434f-b519-ebf9ae403a42)

***

### 2. Align 3D Scan to MRI
In MeshLab, isolate only the facial region of the 3D scan:

Use Select Faces in a Rectangular Region to crop the scan to just the face

![step3](https://github.com/user-attachments/assets/27b9dc65-9340-4271-915f-35e185565601)

Delete all other points

![step4](https://github.com/user-attachments/assets/c8bfc1d7-fc57-4dd7-946c-3790432f9507)

Save the cropped mesh. We use a filename like "<subj_id>_dig_face.stl"


***

### 3. Run Alignment Script
Use the function [lameg.util.coregister_3d_scan_mri](https://danclab.github.io/laMEG/_source/lameg.html#lameg.util.coregister_3d_scan_mri), passing it the coordinates of LPA, RPA, and NAS in 3D scan space, and the cropped mesh of the subject's face. The function will return LPA, RPA, and NAS coordinates in native MRI space.

***

### Optional: Manual Refinement (MNE GUI)
You can refine the alignment using MNE’s coregistration GUI:

`mne.gui.coregistration(
    subjects_dir='derivatives/fs',
    subject='sub-112',
    inst='derivatives/processed/sub-112/ses-02/sub-112-ses-02-dig.fif'
)`
* Click **Lock fiducials**
![step5](https://github.com/user-attachments/assets/3f220cec-711b-4a0d-8799-22b3b4ecaccd)
* Under __MRI Scaling__, set scaling mode to **uniform** and click **Fit fiducials with scaling**
![step6](https://github.com/user-attachments/assets/da194512-6c9c-41e9-807c-06a5c9209ec5)
* Set LPA, NAS, RPA weights to `0`, set iterations to `50–100`, and click **Fit with ICP scaling**
![step7](https://github.com/user-attachments/assets/9c4e9b95-a8a6-4630-8db0-3b5c5cacdeee)
* Save the final transform and use it to get the MRI-space fiducials by inverting and applying it to the original 3D scan-space coordinates. If needed, add the RSA offset from FreeSurfer space manually.