---
title: 'ADVISOR: ADvanced VIsualization of Scattering ORientation'
tags:
  - X-ray scattering
  - Experimental physics
  - Structure factor
  - Data visualization
authors:
  - name: Xunyang Hong
    orcid: 0000-0001-6219-2851
    affiliation: "1, 2"
  - name: Sze Tung Li
    affiliation: 2
  - name: Julia Küspert
    affiliation: 4
  - name: Johan Chang
    affiliation: 1
  - name: Qisi Wang
    affiliation: "2, 3"
  - name: Leonardo Martinelli
    affiliation: 1
affiliations:
  - name: Physik Institut, Universität Zürich, Winterthurerstrasse 190, CH-8057 Zürich, Switzerland
    index: 1
  - name: Department of Physics, The Chinese University of Hong Kong, Shatin, Hong Kong, China
    index: 2
  - name: State Key Laboratory of Quantum Information Technologies and Materials, The Chinese University of Hong Kong, Shatin, Hong Kong, China
    index: 3
  - name: European Synchrotron Radiation Facility
    index: 4
date: 15 January 2026
bibliography: paper.bib
---

# Summary

ADVISOR is a Python-based graphical user interface for planning and visualizing X-ray scattering experiments. ADVISOR can convert instrument angles to momentum-space coordinates, evaluate accessible regions of reciprocal space, and calculate Bragg reflections for any crystal space group. With interactive visualization, ADVISOR helps users evaluate experimental scattering geometries before and during experiments. It is especially useful for experiments where scattering angles are constrained by X-ray kinematics or by sample environments such as uniaxial pressure cells or magnets with specific scattering windows.

# Statement of need

Scattering experiments are essential tools for probing the structure, phase transitions, and dynamics of matter. Many experiments target specific regions of reciprocal space, which needs to be accessible during the experiment.

The accessible region of momentum space is determined by experimental constraints and by the unavoidable offset with which samples are mounted on the experimental setup. Experimental constraints have multiple origins. Resonant experiments, for instance, are tied to the choice of the absorption edge, which in turn limits the accessible region of reciprocal space [@ament2011]. Further constraints from scattering geometry further complicate the calculation. For example, in usual soft X-ray scattering setups, only back-scattering geometry is possible. Similarly, experiments conducted in special sample environments can be constrained by the windows of pressure cells [@choi_unveiling_2022] or cryomagnets [@chang_direct_2012; @holmes_17_2012; @blackburn_exploring_2010]. Before conducting such experiments, it is valuable to evaluate the accessible regions of reciprocal space and compare them against known or anticipated structure factors. These considerations are critical when designing and planning demanding experiments.

The accessible region of reciprocal space is further rotated by the unavoidable offset between the sample's reference frame and the laboratory one. This offset effect can be minimized but not completely eliminated with proper sample preparation. Furthermore, the offsets are commonly unknown before the start of the experiment. As explained in the next section, several protocols exist to determine this offset at the start of a scattering experiment. However, its value influences the way a specific point in reciprocal space is accessed. Since synchrotron beamtime is usually limited to a few days, a reliable and user-friendly tool is needed to take fast decisions during experiments.

In practice, the task is to convert the real-space instrument configuration, determined by the angles of sample goniometer and detector, to reciprocal-space momentum in the sample's reference frame. These tasks are computationally cumbersome, especially for non-orthogonal crystal structures.

ADVISOR was developed to address these workflow bottlenecks through a unified and graphical platform. The target users are synchrotron X-ray experimentalists who need practical decision support before and during beamtimes.

# State of the field

The mathematical framework for this conversion is well-established. The UB-matrix formalism [@busing1967] and subsequent developments [@lumsden2005] provide a solid theoretical foundation for determining crystal orientations from measured Bragg reflections, and converting between instrument angles and reciprocal-space coordinates. A few software packages implement these calculations. `SPEC` [@spec], `libhkl` [@libhkl], and `diffcalc` [@diffcalc] provide various capabilities for calculating diffractometer angle and determining crystal orientation. The libhkl library is also integrated into the BLISS beamline control framework [@bliss]. However, these packages are either not freely available (SPEC) or do not provide a user-friendly interface (`libhkl`, `diffcalc`). Moreover, they do not offer the possibility to implement special experimental configuration that limit the scattering geometry, and they do not offer the possibility to easily calculate the structure factors. ADVISOR complements these existing applications by focusing on an interactive, easy-to-use, and visualization-oriented graphical interface. It brings together crystal orientation determination, real-and-reciprocal space conversion and visualization, and accessibility assessment under experimental constraints, within a single application.

# Software design

Advisor-Scattering is built on PyQt5 [@pyqt] for the graphical interface and Matplotlib [@matplotlib] for visualization. The architecture separates domain logic from user interface components, facilitating maintenance and extension. Figure \ref{fig:overview} illustrates the application's main functionalities. The documentation is available at readthedocs [@advisor_doc].

![**Overview of the main functionalities**: 1. Conversions between instrument angles and momentum transfer; 2. visualization of the scattering geometry; 3. 2D/3D visualization of the structure factor; 4. CIF file support. \label{fig:overview}](functions.png){width="80%"}

The ADVISOR application is tailored for synchrotron X-ray experiment workflow: An initial panel allows the user to enter the crystal information and Bragg reflections for determining crystal orientation. After initialization, the main panel consists of two modules. The first module *Scattering Geometry* enables the conversion between instrumental angles and momentum transfer in reciprocal space. The second module *Structure Factor*, which is based on the Dans_Diffraction library [@dans_diffraction], enables the calculation of structure factors and their visualization.

## Scattering Geometry module

![**Scattering Geometry module | angles to HKL sub-tab**. The left sidebar selects modules, while the top row provides multiple sub-tabs for different calculation modes (e.g., angles to HKL and HKL to angles). Users enter instrument angles $(2\theta,\theta,\phi,\chi)$ to compute momentum transfer $(H,K,L)$ (bottom-left), with interactive 3D views showing the corresponding experimental geometry (top-right) and the crystal structure (bottom-right). The right panel summarizes lattice parameters and X-ray settings (energy/wavelength) used in the calculation. \label{fig:geometry}](scattering_geometry.jpg){width="100%"}

This module implements the core angle-HKL transformation mathematics. Three types of calculation modes are available (see the documentation [@advisor_doc] for the definitions of the angles):

- **Angles $\rightarrow$ HKL**: Given instrumental angles ($2\theta$, $\theta$, $\chi$, $\phi$), compute the accessed momentum transfer in reciprocal lattice units.

- **HKL $\rightarrow$ Angles**: Given target momentum transfer, compute all angular solutions. Solutions are color-coded by feasibility (positive $\theta$ with $\theta < 2\theta$) for back scattering experiment.

- **Fixed-$2\theta$ trajectory**: For a fixed scattering angle, compute the angular path required to scan along specified HK directions.

All calculations are accompanied by interactive 3D visualizations showing the in-coming beam, out-going beam, and crystal orientation (Figure \ref{fig:geometry}).

## Structure Factor module

![**Structure Factor module.** The top controls choose the reciprocal-space slice to explore (predefined HK/HL/KL planes or a user-defined plane). The 3D view (left) visualizes calculated structure-factor magnitudes in reciprocal space, where marker size/color indicates the structure factor $|F(\mathbf{Q})|$. The 2D view (right) shows the corresponding planar cut (here the HK plane at fixed $L=0$), facilitating identification of strong reflections. User inputs such as X-ray energy and the plane index are set in the configuration panel below. \label{fig:structure}](structure_factor.jpg){width="100%"}

When a CIF file is provided, the Structure Factor module enables exploration of diffraction intensities (approximated by the square of structure factors) across reciprocal space. The module leverages the Dans_Diffraction library [@dans_diffraction] for atomic form factor and structure factor calculations.

Two visualization modes are provided:

- **HKL planes**: A 3D reciprocal space cube with translucent slicing planes (HK, HL, KL) that can be swept through integer L, K, or H values respectively. Synchronized 2D map shows structure factor magnitudes $|F(hkl)|$ on each plane.

- **Custom planes**: Users define arbitrary crystallographic planes by specifying two in-plane vectors (U, V) and a center point in HKL coordinates, enabling visualization of structure factors along any directions.

## UB matrix determination

The default orientation-finding (for UB matrix determination) algorithm is the Busing-Levy method [@busing1967], which is used in the BeamLine Instrumentation Support Software (BLISS) [@bliss]. This method prioritizes the first Bragg reflection and matches it exactly. Then it tries to fit the second Bragg reflection. Another algorithm supported in ADVISOR is Kabsch method [@kabsch]. This method determines the optimal orientation through least-squares fitting, treating both Bragg reflections equally. Users can switch between the two methods according to their needs. Due to the difference in the algorithm, the resulting UB matrices will not be exactly the same, but the difference is marginal.

## Architecture

ADVISOR follows a domain-controller-view (or Model-view-controller) architecture: This separation allows the calculation routines to be imported and used independently of the GUI for scripting and automation. ADVISOR also follows a feature-oriented code structure: this allows for adding more modular features and functionalities in the future.

# Research impact statement

ADVISOR is a suitable tool for experimental planning in X-ray diffraction and inelastic X-ray scattering experiments at synchrotrons and X-ray free-electron laser facilities. It is currently used in research workflows at the Laboratory for Quantum Matter Research at the University of Zurich and the Quantum Matter Laboratory at the Chinese University of Hong Kong. ADVISOR was benchmarked during several resonant and non-resonant scattering experiments at PETRA III, EuXFEL, and ESRF. The software was used to assess the accessibility of reciprocal-space regions and rapidly explore scattering geometries, facilitating experimental planning and decision-making during the beamtime. The results of one of such experiments, conducted at the beamline P21.1 of PETRA III under proposal 20251089 have been reported in Ref. [@baumgartner2026].

ADVISOR has also been validated against BLISS [@bliss]. The software is publicly available on PyPI, with documentation hosted on Read the Docs [@advisor_doc], supporting its reproducibility and adoption by other research groups.

# Conclusions and future work

Advisor-Scattering provides an accessible, visual approach to X-ray scattering experiment planning. By combining real-time angle-momentum transfer conversion with interactive 3D visualization and structure factor exploration, the software reduces the barrier to understanding reciprocal space geometry and accelerates experimental preparation and decision making.

Planned developments include:

- Customizable rotation conventions for different beamline geometries

- Export of calculated trajectories to beamline control formats

- Extension to neutron scattering.

# AI usage disclosure

- **Tool use**: Codex 5.2; Claude Sonnet 3.5, 4, 4.5; GPT 5; They were used in the code development and the documentation.

- **The nature and scope of assistance**: Claude Sonnet and GPT 5 assisted in writing code and debugging. Codex 5.2 were used in code restructuring. Claude Opus 4.5 and ChatGPT 5.2 assisted in drafting the documentation and the paper.

- **Confirmation of review**: The authors have reviewed, edited, and validated all AI-assisted outputs and made the core design decisions.

# Acknowledgements

The authors acknowledge helpful discussions with colleagues at University of Zurich and the Chinese University of Hong Kong regarding diffractometer conventions and user interface design.

# References
