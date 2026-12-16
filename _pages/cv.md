---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<div class="iso-hero iso-hero--cv">
  <div class="iso-hero__panel iso-hero__panel--contained">
    <div class="iso-hero__copy">
      <h2 class="iso-hero__title">Biotech R&amp;D - AI/ML - Comp Bio</h2>
      <p class="iso-hero__subtitle">With a PhD in Physics and over 4 years of industry experience in AI and biotech, I am committed to advancing science and technological innovation. I bring strong quantitative skills, paired with a solid track record in scientific communication, data visualization, and mentoring across disciplines. I'm passionate about contributing to projects that have a positive impact on society.</p>
    </div>
  </div>
</div>

## Skills
- **Programming:** Python, C/C++, NumPy, Pandas
- **Machine Learning:** PyTorch, scikit-learn, computer vision, active learning, diffusion models, large language models
- **Protein Modeling and Design:** protein language models (ESM2), structure prediction models (AlphaFold, OpenFold, Boltz), inverse folding models (ProteinMPNN), protein design workflows (RFdiffusion, BindCraft), BioEmu
- **Drug Discovery Applications:** antibody design, molecular property prediction, developability assessment, docking, in silico screening
- **Computational Biology and Biophysics:** molecular dynamics simulations, enhanced sampling, free energy calculations, GROMACS, ChimeraX, VMD, BioPython, MDAnalysis
- **Parallel and Scientific Computing:** CUDA, MPI, OpenMP, statistics, linear algebra, graph analysis, statistical physics
- **MLOps and Research Infrastructure:** AWS, Git, JIRA/Asana, experiment tracking (W&B), workflow automation, research tooling

## Education
* Ph.D. in Computational Biophysics, **University of Toronto**, 2024
* M.Sc. in Computational Chemistry, **University of Massachusetts Lowell**, 2017
* B.S. in Applied Mathematics and Physics, **Moscow Institute of Physics and Technology**, 2014

## Work Experience

* **ML Scientist II**, [Grove Biopharma](https://www.grovebiopharma.com/); Toronto, ON, Canada — May 2026 – Now
    - Apply machine learning and computational protein design to support discovery of protein-based therapeutics to treat cancer.
    - Work with experimental and cross-functional teams to connect model-driven design with discovery decisions.

* **ML Scientist II**, [Fable Therapeutics](https://www.fabletherapeutics.com/); Toronto, ON, Canada — Apr 2025 – May 2026
    - Develop and apply machine learning for antibody design and property optimization, including protein language models, structure-prediction and generative models, and active learning.
    - Lead computational work that supports candidate screening, developability assessment, and hypothesis generation in preclinical discovery.
    - Build and maintain discovery platform infrastructure—workflow automation, research tooling, and production pipeline improvements.
    - Partner with experimental scientists and cross-functional teams on library design, in vitro result interpretation, and data-driven decision-making.
    
* **ML Researcher**, [Neurooptic Dx](https://neuroopticdx.com/); Toronto, ON, Canada — Sep 2024 – Mar 2025
    - Contract-based consulting.
    - Developed computer-vision and time-series models on facial video and micro eye movement data to estimate intoxication and impairment (patent pending).
    - Managed three junior developers in building a machine learning pipeline for neurodiagnostic research.

* **Junior AI Researcher**, [Denti.AI](https://www.denti.ai/); Toronto, ON, Canada — Apr 2020 – Apr 2021
    - Building algorithms for projecting 3D computer tomography scans to 2D panoramic images.
    - Developing computer vision models for automated diagnostics from X-ray dental images and heuristic algorithms to improve AI predictions.

* **Research Intern**, [Menten.AI](https://www.menten.ai/); San Francisco, CA (Remote) — Dec 2019 – Dec 2020
    - Benchmarking of classical vs. quantum combinatorial optimization methods for strategic decisions on technology adoption.
    - Implementing GPU-accelerated combinatorial optimization algorithms.
    - Development of an automated pipeline for drug target identification based on protein database.

* **Graduate Research Assistant**, [University of Toronto](https://rauscher-group.physics.utoronto.ca/); Toronto, ON, Canada — Sept 2017 – Sept 2024
    - Delivering conference presentations and university lectures on advanced computational physics.
    - Developing computational and ML pipelines for analysis of protein structural data, resulting in peer-reviewed publications.
    - Running molecular simulations of complex protein systems (enzymes, cancer proteins) aimed to understand structure-dynamics-function paradigm.

* **Graduate Research and Teaching Assistant**, [University of Massachusetts Lowell](https://faculty.uml.edu//vbarsegov/); Lowell, MA, USA — Sept 2015 – May 2017
    - ML analysis of the simulated data to find the critical parameters of the dynamic process.
    - Developing a CUDA-accelerated scientific software package for simulating microtubule dynamics, a critical chemotherapeutic target (peer-reviewed publication).

* **Research Assistant**, [Moscow Institute of Physics and Technology](https://mipt.ru/english/research/labs/computer-and-mathematical-modelling-of-biological-systems-lab); Moscow, Russia — Sept 2014 – May 2015
    - Bioinformatics analysis of protein databases to extract clusters of protein contacts.
    - Developing multiscale computational models of fibrin oligomers.

## Publications

<div class="cv-list">
  {% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}
</div>

## Talks and Posters

<div class="cv-list">
  {% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html %}
  {% endfor %}
</div>

## Teaching

<div class="cv-list">
  {% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}
</div>
  
