<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Jinyoung Jeong — Scientific machine learning for fluid dynamics. An animated wave steepens into a shock under a conservation law." src="assets/banner-light.svg" width="100%">
</picture>

<p>
  <a href="mailto:iamjeongjinyoung@gmail.com"><img alt="Email" src="assets/link-email.svg" height="32"></a>
  <a href="https://scholar.google.com/citations?user=HTjJ7FwAAAAJ"><img alt="Google Scholar" src="assets/link-scholar.svg" height="32"></a>
  <a href="https://www.linkedin.com/in/jino-jeong-199b0933b"><img alt="LinkedIn" src="assets/link-linkedin.svg" height="32"></a>
</p>

I work on **scientific machine learning for fluid dynamics**: models built on the physics
and numerics of simulation, not around them. I combine computational fluid dynamics, numerical
analysis and deep learning to make simulation faster, and to make learned models reliable
enough for engineering decisions.

I'm a Ph.D. student in Mechanical Engineering at Kyungpook National University (KNU),
currently a visiting scholar at the University of Virginia, and hold a B.S. in Physics from KNU.

## Research scope

<table>
<tr>
<td width="50%" valign="top">

**Neural numerical methods**<br>
Learned fluxes, closures and discretizations that run inside conservative solvers:
hybrid CFD–ML schemes that keep the guarantees of the numerics.

</td>
<td width="50%" valign="top">

**Surrogates and operator learning**<br>
Fast emulators of expensive simulations, such as graph neural solvers on meshes
and neural operators, for design loops, digital twins and many-query studies.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Physics-informed, structure-preserving ML**<br>
PINNs and architectures that build in conservation, stability and symmetry,
rather than only adding them as penalties in the loss.

</td>
<td width="50%" valign="top">

**Trustworthy scientific ML**<br>
Interpretability, uncertainty quantification and verification against reference
solvers: knowing when a learned model can be relied on.

</td>
</tr>
</table>

Applications range from shock-dominated compressible flow to the respiratory system,
where I have worked with quantitative CT and electrical impedance tomography of the lung.

## Publications

**Preprints**

- **J. Jeong**, J. B. Choi, X. Cheng, H. S. Udaykumar, S. Choi, S. S. Baek.
  *CFL-aware edge design for graph neural solvers of hyperbolic transport.* arXiv:2610.33769, 2026.
  [[arXiv](https://arxiv.org/abs/2610.33769)]
- **J. Jeong**, J. B. Choi, X. Cheng, H. S. Udaykumar, S. Choi, S. S. Baek.
  *Attention Is All You Need (to Avoid Spurious Oscillations).* arXiv:2609.13531, 2026.
  [[arXiv](https://arxiv.org/abs/2609.13531)] [[code](https://github.com/Jinyoung-Jeong/attention-shock-capturing)]

**Journal articles**

- H. Kim, S. Kim, S. R. Kim, K. J. Chae, J.-S. Yoo, **J. Jeong**, et al.
  *Expiratory pulmonary vascular retention on computed tomography as a marker of asthma severity.*
  Journal of Allergy and Clinical Immunology, 2026. [[doi](https://doi.org/10.1016/j.jaci.2026.05.030)]
- **J. Jeong**, Y. Kim, S. E. Lee, H. J. Yeo, S. Huh, S. Choi.
  *Electrical impedance tomography-based temporal signals correlate with quantitative computed
  tomography-based spatial variables in asthma subjects: a pilot study.*
  Frontiers in Physiology, 2025. [[doi](https://doi.org/10.3389/fphys.2025.1660948)]
- D. W. Sim, S. Choi, **J. Jeong**, et al.
  *Computed tomography-based measurements associated with rapid lung function decline in severe asthma.*
  Annals of Allergy, Asthma & Immunology, 2025. [[doi](https://doi.org/10.1016/j.anai.2024.08.957)]
- **J. Jeong**, Y.-H. Nam, D. W. Sim, et al.
  *Relationship of computed tomography-based measurements with symptom perception and quality
  of life in patients with severe asthma.*
  Respiratory Medicine, 2024. [[doi](https://doi.org/10.1016/j.rmed.2024.107598)]

<sub>Full list on [Google Scholar](https://scholar.google.com/citations?user=HTjJ7FwAAAAJ).</sub>

## Research code

**[Linking State Transport to Shock Motion](https://github.com/Jinyoung-Jeong/attention-shock-capturing)**<br>
How do surrounding states reach a shock and change its motion? Rarefaction–shock
interaction in the 1D inviscid Burgers equation, studied through a conservative learned flux
(manuscript in preparation).<br>
[Research page](https://jinyoung-jeong.github.io/attention-shock-capturing/) ·
[Code](https://github.com/Jinyoung-Jeong/attention-shock-capturing)

## Experience and honors

- **Visiting Scholar**, University of Virginia · Jan 2026 – Jan 2027, supported by a BK21 international joint training grant
- **Industrial field training**, Hyundai Robotics
- **Excellent Paper Award**, Korean Society of Mechanical Engineers (KSME)
- **Encouragement Award**, LG Future Home Tech
- **BK21 Outstanding Graduate Student** (×2)

<details>
<summary><b>Conference presentations</b></summary>

- KSME Spring Conference 2023
- KSME Conference 2024
- Korean Society of Imaging Informatics in Medicine (KSIIM) 2024
- American Thoracic Society (ATS) International Conference 2025
- Korean Society of Artificial Intelligence in Medicine (KoSAIM) 2025

</details>

<details>
<summary><b>Training</b></summary>

- KSME 1st AI Short Course, 2023
- KSME Advanced AI Short Course, 2024
- KSME Physics-Informed AI Short Course, 2024
- KSME Fluids Engineering Division Summer Short Course and Workshop, 2025
- AI Summer School, Mechanical AI Research Group (기계인공지능연구회), 2025
- HuStar program, Kyungpook National University

</details>

## Toolbox

**Methods:** CFD · numerical simulation · PDE modeling · scientific ML · PINNs · graph neural networks<br>
**Tools:** Python · PyTorch · OpenFOAM · Linux

---

<sub>Contact: iamjeongjinyoung@gmail.com · jinyoung@knu.ac.kr</sub>
