<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Jinyoung Jeong — Neural and numerical methods for fluid dynamics: learned solvers built on the principles of CFD. An animated wave steepens into a shock under a conservation law." src="assets/banner-light.svg" width="100%">
</picture>

<p>
  <a href="mailto:iamjeongjinyoung@gmail.com"><img alt="Email" src="assets/link-email.svg" height="32"></a>
  <a href="https://scholar.google.com/citations?user=HTjJ7FwAAAAJ"><img alt="Google Scholar" src="assets/link-scholar.svg" height="32"></a>
  <a href="https://www.linkedin.com/in/jino-jeong-199b0933b"><img alt="LinkedIn" src="assets/link-linkedin.svg" height="32"></a>
</p>

I'm a Ph.D. student in Mechanical Engineering at Kyungpook National University (KNU) and a
visiting scholar at the University of Virginia, with a B.S. in Physics from KNU.

I work on scientific machine learning for fluid flows, where computational fluid dynamics
(CFD), numerical analysis and deep learning meet. My goal is to build learned solvers for fluid
PDEs that are efficient and can still be trusted. Rather than treating the network as a black
box, I build in the principles that numerical methods rely on, such as conservation and the
finite speed at which information travels, using architectures like attention and graph neural
networks. I also study what these models actually learn, so that their behavior can be explained
in physical terms.

## Research

<table>
<tr>
<td width="50%" valign="top">

**Learned numerical methods**<br>
Neural components inside classical numerical schemes. In a conservative finite-volume
solver, for example, the face flux is learned with attention whose reach adapts to the
time step.

</td>
<td width="50%" valign="top">

**Graph neural simulators**<br>
Message-passing solvers on unstructured point clouds, and how their edges should encode
physical propagation: direction, spatial scale and the local CFL number.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Interpreting learned solvers**<br>
Explaining what a trained solver computes in the language of the flow: which information
it selects, and how that relates to wave transport and shock motion.

</td>
<td width="50%" valign="top">

**Open directions**<br>
Fully coupled multidimensional systems such as compressible Euler flows, together with
viscous shock interactions and graph updates that are conservative by construction.

</td>
</tr>
</table>

## Publications

**Under review**

- **J. Jeong**, J. B. Choi, X. Cheng, H. S. Udaykumar, S. Choi, S. S. Baek.
  *Linking State Transport to Shock Motion Using a Conservative Learned Flux.* Under review, 2026.
  [[research page](https://jinyoung-jeong.github.io/attention-shock-capturing/)] [[code](https://github.com/Jinyoung-Jeong/attention-shock-capturing)]<br>
  Asks how the surrounding states that reach a shock change its motion, in rarefaction–shock
  interactions of the Burgers equation. Characteristics and the Rankine–Hugoniot relation give
  the physical link from arriving states to the states beside the front and its speed; a
  conservative learned flux, whose aggregation of surrounding information can be observed and
  modified, is the instrument for tracing that link.

**Preprints**

- **J. Jeong**, J. B. Choi, X. Cheng, H. S. Udaykumar, S. Choi, S. S. Baek.
  *Courant–Friedrichs–Lewy-aware edge design for graph neural solvers of hyperbolic transport.*
  arXiv:2610.33769, 2026.
  [[arXiv](https://arxiv.org/abs/2610.33769)] [[code](https://github.com/Jinyoung-Jeong/hyperbolic-gnn)]<br>
  Asks when graph neural solvers can use the CFL number. Each directed edge carries a local CFL
  value, the transport over one time step in units of edge length, and it helps when the edge
  representation separates interaction direction from spatial scale, so that each value
  conditions the interaction it was computed for; organizing the same information matters more
  than adding features.
- **J. Jeong**, J. B. Choi, X. Cheng, H. S. Udaykumar, S. Choi, S. S. Baek.
  *Attention Is All You Need (to Avoid Spurious Oscillations).* arXiv:2609.13531, 2026.
  [[arXiv](https://arxiv.org/abs/2609.13531)] [[code](https://github.com/Jinyoung-Jeong/attention-shock-capturing)]<br>
  Asks whether a conservative, fixed-grid explicit update can move a shock across several cells
  in one step without breaking it. Conservation is fixed by the shared face flux, the CFL number
  supplies how far information must travel, and multi-head attention, acting as a learnable
  information stencil, selects which upstream information to use.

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
