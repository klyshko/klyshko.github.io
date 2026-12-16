---
title: "MADDY model: Exploring dynamic instability and identifying features of Microtubules' Growth, Catastrophe, Shortening, and Rescue"
collection: publications
permalink: /publication/maddy
excerpt: "A GPU-accelerated 3D coarse-grained microtubule simulation model (MADDY) paired with explainable ML (XGBoost + SHAP) to uncover the molecular drivers of all four states of dynamic instability."
date: 2022-05-19
venue: "Computational and Structural Biotechnology Journal"
paperurl: "/files/maddy.pdf"
doi_url: "https://doi.org/10.1016/j.csbj.2022.01.028"
code_url: "https://github.com/DimaUClab/MADDY"
code_label: "ML Analysis Code"
authors_html: "Evgenii Kliuchnikov<sup>a</sup>, <strong>Eugene Klyshko</strong><sup>a,1</sup>, Maria S. Kelly<sup>b</sup>, Artem Zhmurov<sup>c</sup>, Ruxandra I. Dima<sup>b</sup>, Kenneth A. Marx<sup>a</sup>, Valeri Barsegov<sup>a</sup>"
affiliations: "<sup>a</sup>Dept. of Chemistry, UMass Lowell · <sup>b</sup>Dept. of Chemistry, Univ. of Cincinnati · <sup>c</sup>KTH Royal Institute of Technology · <sup>1</sup>Dept. of Physics, Univ. of Toronto"
tldr: "Microtubules—the cellular filaments that segregate chromosomes during mitosis—switch abruptly between growth (&ldquo;catastrophe&rdquo;) and recovery (&ldquo;rescue&rdquo;), yet the molecular triggers are hard to observe experimentally. We built <strong>MADDY</strong>, a GPU-accelerated 3D microtubule simulator reaching biological seconds timescales, and applied XGBoost + SHAP to pinpoint the structural and energetic features that separate all four kinetic states."
highlights:
  - value: "~50×"
    label: "CUDA GPU speedup"
    detail: "Reaches biological seconds timescales for 13-protofilament 3D Langevin + Monte Carlo dynamics."
  - value: "87.3%"
    label: "4-state ML classification"
    detail: "XGBoost / RF / Bagging separate Growth, Catastrophe, Shortening, and Rescue (PR-AUC up to 0.96)."
  - value: "14 features"
    label: "SHAP mechanistic drivers"
    detail: "Reveals concentration-dependent structural &amp; energetic signatures separating catastrophe and rescue."
teaser_image: "/images/papers/maddy/fig1-model.png"
teaser_alt: "3D MADDY coarse-grained 13-protofilament microtubule model and lateral, longitudinal, repulsive, and bending potential energy curves"
teaser_caption: "<strong>Figure 1 — The 3D MADDY force field.</strong> (A) Canonical 13-protofilament microtubule with splayed &ldquo;ram's horns&rdquo; tips and 6-DOF rigid α/β-tubulin monomers (4 interaction sites each). (B–D) Parameterized longitudinal/lateral Morse bonds, excluded-volume repulsion, and GTP- vs. GDP-dependent outward bending potentials."
citation: 'Kliuchnikov E, Klyshko E, Kelly MS, Zhmurov A, Dima RI, Marx KA, Barsegov V (2022). "Microtubule assembly and disassembly dynamics model: Exploring dynamic instability and identifying features of Microtubules&#39; Growth, Catastrophe, Shortening, and Rescue." <i>Computational and Structural Biotechnology Journal</i> 20:953–974.'
bibtex: |-
  @article{kliuchnikov2022maddy,
    title   = {Microtubule assembly and disassembly dynamics model: Exploring dynamic instability and identifying features of Microtubules' Growth, Catastrophe, Shortening, and Rescue},
    author  = {Kliuchnikov, Evgenii and Klyshko, Eugene and Kelly, Maria S. and Zhmurov, Artem and Dima, Ruxandra I. and Marx, Kenneth A. and Barsegov, Valeri},
    journal = {Computational and Structural Biotechnology Journal},
    volume  = {20},
    pages   = {953--974},
    year    = {2022},
    doi     = {10.1016/j.csbj.2022.01.028}
  }
---

<section class="pub-section">
  <div class="pub-section__eyebrow">Overview &amp; Abstract</div>
  <h2>Simulating seconds of 3D microtubule dynamics to explain catastrophe &amp; rescue</h2>
  <p>Microtubules (MTs) are hollow 13-protofilament cylinders that organize the cytoskeleton and pull chromosomes apart during cell division. Remarkably, they exhibit <em>dynamic instability</em>—switching stochastically from steady growth to rapid disassembly (<strong>catastrophe</strong>) and back to regrowth (<strong>rescue</strong>). Because these transitions span seconds and involve over a thousand tubulin subunits, resolving their microscopic triggers experimentally or with all-atom MD has remained out of reach.</p>
  <p>We developed the 3D <strong>Microtubule Assembly and Disassembly DYnamics (MADDY)</strong> model: a CUDA GPU-accelerated coarse-grained Langevin dynamics + Monte Carlo GTP-hydrolysis simulator parameterized against experimental assembly/disassembly rates, curled tip shapes, and Dam1-ring stalling forces. Combining long trajectories with supervised machine learning and <strong>SHAP</strong> feature attribution uncovers the exact structural and energetic signatures that distinguish all four kinetic states.</p>
</section>

<section class="pub-section">
  <div class="pub-section__eyebrow">Simulation Engine &amp; Validation</div>
  <h2>Capturing all four states of dynamic instability on biological seconds timescales</h2>
  <p>Implementing data-parallel overdamped Langevin dynamics and stochastic GTP-to-GDP hydrolysis on GPUs achieves a ~50× speedup over CPUs, enabling multi-second trajectories that capture repeated spontaneous catastrophe and rescue transitions across 6 concentration/hydrolysis regimes.</p>
  <ul class="pub-takeaways">
    <li><strong>Experimental validation:</strong> Reproduces in vitro disassembly (~410 vs. 417 nm/s), concentration-dependent assembly (20–40 nm/s across 15–30 µM), curled protofilament lengths (39 ± 17 nm vs. 40 ± 15 nm), and Dam1-ring stalling forces (8.0 ± 0.6 pN, up to 10 pN).</li>
    <li><strong>Self-correcting lattice defects:</strong> Dynamic simulations reveal transient tubulin vacancies and misattachments that temporarily stall growth until repaired thermodynamically.</li>
  </ul>
  <figure class="pub-figure">
    <a href="/images/papers/maddy/fig6-dynamics.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/maddy/fig6-dynamics.png" alt="Microtubule length vs time trajectories colored by growth, catastrophe, shortening, and rescue with 3D structural snapshots" />
    </a>
    <figcaption><strong>Figure 6 — Full dynamic instability cycles in silico.</strong> Multi-second MT length trajectories at physiological (25 µM) and centrosomal (250 µM) tubulin concentrations colored by kinetic state—growth (blue), catastrophe (red), shortening (yellow), and rescue (cyan)—with 3D tip snapshots (1–5).</figcaption>
  </figure>
</section>

<section class="pub-section">
  <div class="pub-section__eyebrow">Main ML &amp; SHAP Results</div>
  <h2>Explainable tree ensembles uncover concentration-dependent state drivers</h2>
  <p>Benchmarking LDA, SVM, KNN, Logistic Regression, Bagging, Random Forest, Extra Trees, and XGBoost (with SMOTE and repeated 5-fold CV) across 14 structural and energetic trajectory features reveals that ensemble tree models robustly separate all four states (74.0–87.3% accuracy; Growth/Catastrophe PR-AUC 0.95–0.96, Rescue PR-AUC 0.91).</p>
  <ul class="pub-takeaways">
    <li><strong>Physiological tubulin (25 µM):</strong> SHAP identifies MT length (<em>L</em>), average longitudinal curvature (κ<sub>long</sub>), MT tip width (<em>w</em>), longitudinal lattice energy (<em>U</em><sub>long</sub>), and the lateral/longitudinal energies required to complete the cylinder as top predictors—cleanly separating catastrophe (long, highly curved) from rescue (narrow tip, high longitudinal energy).</li>
    <li><strong>High tubulin (250 µM):</strong> The number of hydrolyzed dimers <em>n</em><sub>hyd</sub>, MT length <em>L</em>, lateral bonds per pitch <em>n</em><sub>lat</sub>, κ<sub>long</sub>, lateral lattice energy <em>U</em><sub>lat</sub>, and tip longitudinal energy <em>u</em><sub>long</sub> dominate—demonstrating that kinetic state determinants shift with soluble tubulin availability.</li>
  </ul>
  <figure class="pub-figure">
    <a href="/images/papers/maddy/fig8-ml-shap.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/maddy/fig8-ml-shap.png" alt="Classifier accuracy boxplots and XGBoost mean absolute SHAP feature importance across all four microtubule states" />
    </a>
    <figcaption><strong>Figure 8 — Model benchmark &amp; SHAP rankings (25 µM).</strong> (A) Ensemble models (BAG, RF, ET, XGB) reach ~87% 4-class accuracy. (B) Mean |SHAP| values rank the top physical predictors for each kinetic state.</figcaption>
  </figure>
  <figure class="pub-figure">
    <a href="/images/papers/maddy/fig11-states.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/maddy/fig11-states.png" alt="Relative average profiles of top SHAP features across growth, catastrophe, shortening, and rescue at 25 uM and 250 uM" />
    </a>
    <figcaption><strong>Figure 11 — Mechanistic state signatures.</strong> Relative averages of positive-SHAP top features cleanly differentiate catastrophe, growth, rescue, and shortening at (A) 25 µM and (B) 250 µM tubulin.</figcaption>
  </figure>
</section>
