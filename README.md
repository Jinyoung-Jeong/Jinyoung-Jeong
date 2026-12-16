<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Jinyoung Jeong — Neural and numerical methods for fluid PDEs, and quantitative imaging of the lung. An animated wave steepens into a shock under a conservation law." src="assets/banner-light.svg" width="100%">
</picture>

<p>
  <a href="mailto:iamjeongjinyoung@gmail.com"><img alt="Email" src="assets/link-email.svg" height="32"></a>
  <a href="https://scholar.google.com/citations?user=HTjJ7FwAAAAJ"><img alt="Google Scholar" src="assets/link-scholar.svg" height="32"></a>
  <a href="https://www.linkedin.com/in/jino-jeong-199b0933b"><img alt="LinkedIn" src="assets/link-linkedin.svg" height="32"></a>
</p>

I'm a Ph.D. student in Mechanical Engineering at Kyungpook National University (KNU),
currently a visiting scholar at the University of Virginia, with a B.S. in Physics from KNU.

My research asks how information moves through physical systems, and how to make machine
learning respect it. For learned PDE solvers, that means making the transport scale explicit:
a model should know how far information travels in one time step. I build that idea into
learned finite-volume fluxes and graph neural solvers, so that their updates can take
larger steps while keeping shocks sharp. I also work on quantitative lung imaging, linking
CT- and EIT-derived measures of airways, ventilation and vessels to clinical outcomes in asthma.

I keep claims tied to evidence: conservation, stability and accuracy are separate questions,
and I report which ones a result does and does not answer.

## Research

<table>
<tr>
<td width="50%" valign="top">

**Transport-aware learned solvers**<br>
Conservative finite-volume schemes whose face flux is learned with CFL-conditioned
attention, moving shocks across several cells in a single update.

</td>
<td width="50%" valign="top">

**Graph neural solvers**<br>
Edge design for GNN simulators of hyperbolic PDEs: when an edge-local CFL signal
helps, and why the edge representation decides it.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Mechanism and interpretability**<br>
What learned fluxes actually compute: how arriving states move a shock, and why
attention weights are not the same as physical influence.

</td>
<td width="50%" valign="top">

**Quantitative lung imaging**<br>
CT- and EIT-derived airway, parenchymal and vascular metrics as markers of asthma
severity, lung function decline and symptoms.

</td>
</tr>
</table>

**Next:** conservative graph updates, coupled hyperbolic systems and multidimensional flows,
toward learned surrogates that engineering and biomedical simulation can rely on.

## Publications

**Preprints**

- **J. Jeong**, J. B. Choi, X. Cheng, H. S. Udaykumar, S. Choi, S. S. Baek.
  *CFL-aware edge design for graph neural solvers of hyperbolic transport.* arXiv:2610.33769, 2026.
  [[arXiv](https://arxiv.org/abs/2610.33769)]<br>
  An edge-local CFL signal cuts final-step rollout error by 10–14% when edges already separate
  direction from spatial scale, and the gain grows with the time step.
- **J. Jeong**, J. B. Choi, X. Cheng, H. S. Udaykumar, S. Choi, S. S. Baek.
  *Attention Is All You Need (to Avoid Spurious Oscillations).* arXiv:2609.13531, 2026.
  [[arXiv](https://arxiv.org/abs/2609.13531)] [[code](https://github.com/Jinyoung-Jeong/attention-shock-capturing)]<br>
  At a 4× larger time step, single-stage learned updates keep shocks sharp where one-stage
  classical schemes fail, and the attention's reach tracks physical transport (r = 0.97).

**Journal articles** · quantitative lung imaging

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
How do arriving states change a shock's motion? A frozen conservative learned flux, used as an
observable calculation for rarefaction–shock interaction in 1D inviscid Burgers (manuscript in
preparation). Includes the earlier benchmark release with a reproduction guide.<br>
[Research page](https://jinyoung-jeong.github.io/attention-shock-capturing/) ·
[Code](https://github.com/Jinyoung-Jeong/attention-shock-capturing)

## Experience

- **Visiting Scholar**, University of Virginia · Jan 2026 – Jan 2027
- **Industrial field training**, Hyundai Robotics

## Honors and grants

- **Excellent Paper Award**, Korean Society of Mechanical Engineers (KSME)
- **Encouragement Award**, LG Future Home Tech
- **BK21 Outstanding Graduate Student** (×2)
- **BK21 International Joint Research Training Grant** for outstanding graduate students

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

**Methods:** finite-volume and shock-capturing schemes · CFD · PDE modeling · scientific ML · graph neural networks · PINNs · quantitative CT and EIT analysis<br>
**Tools:** Python · PyTorch · OpenFOAM · Linux

---

<sub>Contact: iamjeongjinyoung@gmail.com · jinyoung@knu.ac.kr</sub>
