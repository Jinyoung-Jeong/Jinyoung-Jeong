<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Jinyoung Jeong — Neural and numerical methods for fluid PDEs, built around how far information travels. An animated wave steepens into a shock under a conservation law." src="assets/banner-light.svg" width="100%">
</picture>

<p>
  <a href="mailto:iamjeongjinyoung@gmail.com"><img alt="Email" src="assets/link-email.svg" height="32"></a>
  <a href="https://scholar.google.com/citations?user=HTjJ7FwAAAAJ"><img alt="Google Scholar" src="assets/link-scholar.svg" height="32"></a>
  <a href="https://www.linkedin.com/in/jino-jeong-199b0933b"><img alt="LinkedIn" src="assets/link-linkedin.svg" height="32"></a>
</p>

I'm a Ph.D. student in Mechanical Engineering at Kyungpook National University (KNU) and a
visiting scholar at the University of Virginia, with a B.S. in Physics from KNU.

I work where numerical methods meet machine learning for fluid PDEs. My research starts from
a simple question: does a learned solver know how far information travels in one time step?
Classical schemes build this in through the CFL condition; learned solvers usually leave it
implicit. I make that transport scale explicit, in conservative attention fluxes for
finite-volume schemes and in edge features for graph neural solvers, so that learned updates
can take larger time steps while keeping shocks sharp. I then test what these models actually
rely on, down to how the states they carry decide where a shock goes.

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
What a learned flux actually computes: whether its attention tracks physical transport,
and how arriving states change a shock's motion. Attention describes selection, not
physical influence.

</td>
<td width="50%" valign="top">

**Open directions**<br>
Conservative graph updates, coupled hyperbolic systems and fully multidimensional flows.

</td>
</tr>
</table>

## Publications

**Under review**

- **J. Jeong**, et al.
  *Linking State Transport to Shock Motion Using a Conservative Learned Flux.* Under review, 2026.
  [[research page](https://jinyoung-jeong.github.io/attention-shock-capturing/)] [[code](https://github.com/Jinyoung-Jeong/attention-shock-capturing)]<br>
  In rarefaction–shock interaction, shock travel computed from the transported adjacent states
  agrees with the learned solution to within 1.2% in a representative case.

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

## Experience

- **Visiting Scholar**, University of Virginia · Jan 2026 – Jan 2027, supported by the BK21 FOUR overseas training grant
- **Industrial field training**, Hyundai Robotics (now HD Hyundai Robotics)

## Honors and grants

- **BK21 FOUR overseas research training grant** for outstanding graduate students, National Research Foundation of Korea · 2026–2027
- **Encouragement Award**, 4th KSME–LG Future Home Tech Challenge (KSME and LG Electronics) · Nov 2025
- **Best Paper Award**, Korean Society of Mechanical Engineers (KSME) · 2024
- **BK21 FOUR Outstanding Graduate Student Award** (×2)

<details>
<summary><b>Conference presentations</b></summary>

- Korean Society of Artificial Intelligence in Medicine (KoSAIM) 2025
- American Thoracic Society (ATS) International Conference 2025
- KSME Annual Meeting 2024
- Korean Society of Imaging Informatics in Medicine (KSIIM) 2024
- KSME Spring Conference 2023

</details>

<details>
<summary><b>Training</b></summary>

- **Summer Short Course and Workshop**, KSME Fluids Engineering Division · Jul 2025
- **AI Summer School**, KSME Mechanical AI Research Group · Jul 2025, Ajou University
- **Advanced AI Short Course**, KSME Mechanical AI Research Group · Jul 2024, Sookmyung Women's University
- **Scientific Machine Learning Workshop** (Physics-Informed AI), KSME Mechanical AI Research Group · Jan 2024, KAIST
- **1st AI Short Course of 2023**, KSME · Jan 2023, Kongju National University
- **HuStar talent development program** (Daegu–Gyeongbuk), Kyungpook National University

</details>

## Toolbox

**Methods:** finite-volume and shock-capturing schemes · CFD · PDE modeling · scientific ML · graph neural networks · PINNs<br>
**Tools:** Python · PyTorch · OpenFOAM · Linux

---

<sub>Contact: iamjeongjinyoung@gmail.com · jinyoung@knu.ac.kr</sub>
