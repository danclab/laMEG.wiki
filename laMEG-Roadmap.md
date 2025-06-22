## laMEG Roadmap

### Project Vision

laMEG is a software framework for performing depth-resolved source reconstruction of MEG data across all six cortical laminae. It enables laminar inference by integrating multilayer forward models, Bayesian source inversion, and CSD-like laminar spatial derivatives, with anatomical priors from high-resolution MRI and cytoarchitectonic atlases. laMEG is designed to bridge human non-invasive neuroimaging and mechanistic models of cortical microcircuits by providing tools for the analysis and validation of laminar activity patterns in MEG data. Its long-term goal is to support data-model integration, including forward modeling of biophysical dipoles (e.g. from HNN) and statistical comparison between simulated and empirical laminar profiles.

---

### Timeline Overview

The laMEG roadmap outlines near-term engineering goals, mid-term features for anatomy and modeling integration, and longer-term ambitions for multimodal workflows and community contributions. Initial efforts will focus on modularizing the codebase, supporting more accurate forward models, and streamlining HNN integration. Next, tools for anatomical warping, model fitting, and laminar statistics will be added. Finally, the framework will expand to support inter-regional laminar interactions, interoperability with MNE-Python, and GUI/web-based deployment.

---

## Short-Term Goals

### Modularize the laMEG codebase
- Refactor existing procedural code into object-oriented classes (e.g., `LayeredMesh`, `LaminarForwardModel`)
- Shift dependency from custom compiled SPM to `spm-python`
- Update unit tests and expand continuous integration to more Python versions and operating systems
- Add support for BEM and FEM forward models (e.g., OpenMEEG, MNE, Brainstorm)
- Document and clean up test data

### Integrate HNN laminar dipoles
- Convert HNN dipoles into multilayer laMEG input using BigBrain-aligned depth markers
- Simulate multiple laminar dipoles (e.g., beyond just L2/3 and L5) and project to MEG sensors
- Compare empirical and simulated laminar profiles using CSD-like analysis and RMSE or model evidence

### Improve visualization and documentation
- Create standardized multilayer CSD plots across conditions and subjects
- Publish end-to-end Jupyter workflows for empirical and simulated data, including both MEGIN and CTF data

---

## Mid-Term Goals

### Incorporate anatomical priors and warping tools
- Map BigBrain laminar boundaries to individual MRI surfaces via fsaverage
- Allow warping of fMRI, qMRI or volume priors to layered surfaces
- Compute cytoarchitectonic layer thickness and orientation for subject-specific alignment of dipole locations

### Expand analysis and model comparison tools
- Add support for cluster-based permutation statistics on laminar CSD maps
- Develop tools to score fits using empirical vs. simulated CSD or depth distributions

### Broaden anatomical and modeling interoperability
- Support laminar dipoles from NetPyNE or The Virtual Brain
- Support simulation and inversion with OPM data
- Add ability to simulate synthetic MEG from any multilayer dipole configuration
- Integrate MNE-Python object model (e.g., `Evoked`, `SourceEstimate`) into the laMEG pipeline

---

## Long-Term Goals

### Develop GUI and web-based tools
- Build a lightweight GUI (e.g., Streamlit, PyQt) for interactive laminar MEG reconstruction
- Enable cloud-based workflows for simulation, inversion, and visualization
- Support teaching and demonstration use-cases with preloaded data and models

### Enable community adoption and scalability
- Maintain compatibility with major MEG pipelines (MNE, SPM, FieldTrip via SPM)
- Establish contribution guidelines and project board for open-source development

### Extend to multi-area and multi-scale modeling
- Enable simulation and comparison of laminar dynamics across brain areas
- Integrate support for cortico-cortical interactions modeled in HNN or TVB