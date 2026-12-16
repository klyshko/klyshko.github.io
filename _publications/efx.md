---
title: "Functional protein dynamics in a crystal"
collection: publications
permalink: /publication/efx
excerpt: "Establishing accurate millisecond-scale molecular dynamics methods for protein crystals and showing that crystalline motions recapitulate ligand-induced functional changes."
date: 2024-04-01
venue: "Nature Communications"
paperurl: "/files/efx.pdf"
doi_url: "https://doi.org/10.1038/s41467-024-47473-4"
data_url: "https://doi.org/10.5281/zenodo.7987473"
data_label: "Zenodo Data"
contribution_note: "Co-first author"
authors_html: "<strong>Eugene Klyshko</strong><sup>1,2,*</sup>, Justin Sung-Ho Kim<sup>1,2,*</sup>, Lauren McGough<sup>3</sup>, Victoria Valeeva<sup>2</sup>, Ethan Lee<sup>2,4</sup>, Rama Ranganathan<sup>5,6</sup>, Sarah Rauscher<sup>1,2,4</sup>"
affiliations: "<sup>1</sup>Dept. of Physics, U of T · <sup>2</sup>Dept. of Chemical &amp; Physical Sciences, U of T Mississauga · <sup>3</sup>Dept. of Ecology &amp; Evolution, UChicago · <sup>4</sup>Dept. of Chemistry, U of T · <sup>5</sup>Center for Physics of Evolving Systems &amp; Dept. of Biochemistry and Molecular Biology, UChicago · <sup>6</sup>Pritzker School of Molecular Engineering, UChicago · <sup>*</sup>Equal contribution"
tldr: "Time-resolved X-ray crystallography can now capture proteins moving inside crystals, but interpreting those snapshots requires matching atomistic simulations. Using over 7 milliseconds of crystal molecular dynamics, we establish how to simulate protein crystals accurately and show that equilibrium crystal motions mirror the functional movements proteins use to bind ligands in solution."
highlights:
  - value: "&gt;7 ms"
    label: "Single-chain MD sampling"
    detail: "108 protein chains in a 3×3×3 crystal supercell across force fields &amp; solution controls."
  - value: "r = 0.70"
    label: "Match to ligand-induced shifts"
    detail: "Crystal fluctuation profile correlates strongly with apo→holo changes across PDZ homologs (P &lt; 0.0001)."
  - value: "71 ± 1%"
    label: "Preserved crystal waters"
    detail: "Amber ff14SB reaches 1.28 Å average heavy-atom RMSD and faster microsecond equilibration."
teaser_image: "/images/papers/efx/fig1-supercell.png"
teaser_alt: "3x3x3 PDZ domain crystal supercell with 108 protein chains and RMSD equilibration curves across force fields"
teaser_caption: "<strong>Figure 1 — Modeling a protein crystal at equilibrium.</strong> A 3×3×3 supercell (108 copies of human LNX2<sup>PDZ2</sup>, PDB 5E11) enables microsecond-scale crystal dynamics. Amber ff14SB equilibrates cleanly after ~1.5 µs (1.68 Å RMSD), whereas CHARMM36m relaxes much more slowly and explicit crowders degrade agreement."
citation: 'Klyshko E, Kim JS-H, McGough L, Valeeva V, Lee E, Ranganathan R, Rauscher S (2024). "Functional protein dynamics in a crystal." <i>Nature Communications</i> 15(1):3244.'
bibtex: |-
  @article{klyshko2024functional,
    title   = {Functional protein dynamics in a crystal},
    author  = {Klyshko, Eugene and Kim, Justin Sung-Ho and McGough, Lauren and Valeeva, Victoria and Lee, Ethan and Ranganathan, Rama and Rauscher, Sarah},
    journal = {Nature Communications},
    volume  = {15},
    number  = {1},
    pages   = {3244},
    year    = {2024},
    doi     = {10.1038/s41467-024-47473-4}
  }
---

<section class="pub-section">
  <div class="pub-section__eyebrow">Overview &amp; Abstract</div>
  <h2>Why simulate a protein crystal, and what did we find?</h2>
  <p>Proteins perform biological work by shifting between conformations. New time-resolved X-ray techniques—such as electric-field-stimulated X-ray crystallography (EFX)—can trigger and film these motions inside crystals at sub-microsecond timescales, yet each diffraction snapshot averages over millions of molecules simultaneously.</p>
  <p>Atomistic molecular dynamics (MD) can unpack those ensemble averages into continuous trajectories, but simulating a tightly packed crystal lattice is notoriously sensitive to system size, equilibration time, buffer composition, and force field. Across more than <strong>7 milliseconds</strong> of cumulative single-chain sampling of a human PDZ domain (LNX2<sup>PDZ2</sup>), we establish a validated crystal-simulation protocol, explain why widely used force fields diverge, and demonstrate that equilibrium fluctuations inside the crystal recapitulate the same conformational changes triggered by ligand binding in solution.</p>
</section>

<section class="pub-section">
  <div class="pub-section__eyebrow">Method &amp; Force-Field Analysis</div>
  <h2>Dimensionality reduction &amp; Markov State Models separate force-field ensembles</h2>
  <p>Representing 726,912 sampled conformations by 612 normalized backbone (φ/ψ) and side-chain (χ<sub>1</sub>/χ<sub>2</sub>) dihedral features, PCA, LDA, and UMAP reveal that Amber ff14SB, CHARMM36m, and Amber ff94 occupy <strong>nearly non-overlapping regions</strong> of conformational space—both in the crystal and in solution.</p>
  <ul class="pub-takeaways">
    <li><strong>Root cause in side-chain rotamers:</strong> PCA and LDA pinpoint glutamine and glutamic acid χ<sub>1</sub>/χ<sub>2</sub> rotamer distributions as the main driver of force-field separation; ff14SB matches the experimental Top8000 PDB benchmark more closely than CHARMM36m.</li>
    <li><strong>Microsecond relaxation kinetics:</strong> Coarse-grained 10-state Markov State Models built on UMAP projections show fast (ns) side-chain reorientation followed by slow (µs–ms) backbone rearrangements, with ff14SB relaxing substantially faster than CHARMM36m.</li>
    <li><strong>Experimental crystal structures sit inside the ff14SB basin:</strong> Ground-state (5E11) and electric-field-perturbed (5E21) X-ray structures all project directly onto the ff14SB ensemble.</li>
  </ul>
  <figure class="pub-figure">
    <a href="/images/papers/efx/fig3-forcefields.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/efx/fig3-forcefields.png" alt="PCA and UMAP projections separating force-field ensembles, Gln/Glu rotamer distributions, and MSM transition timescales" />
    </a>
    <figcaption><strong>Figure 3 — Force-field divergence and relaxation timescales.</strong> (a, b) PCA and UMAP separate ff14SB, CHARMM36m, and ff94 into distinct basins, with experimental X-ray structures (black markers) lying inside ff14SB. (c) Gln/Glu rotamer populations vs. Top8000. (d, e) 10-state MSM timescales and dominant conformational transitions.</figcaption>
  </figure>
</section>

<section class="pub-section">
  <div class="pub-section__eyebrow">Main Results</div>
  <h2>Equilibrium crystal motions mirror ligand-induced functional dynamics</h2>
  <p>Analyzing nearly 2 ms of converged ff14SB crystal trajectories alongside ligand-bound and apo simulations in solution shows that the dominant slow motion in the crystal is a 10 Å opening/closing "clamping" motion of the functional β<sub>1</sub>–β<sub>2</sub> binding loop across three metastable states (closed, intermediate, and open).</p>
  <ul class="pub-takeaways">
    <li><strong>Crystal vs. ligand free-energy landscape:</strong> Ligand binding in solution doubles the closed-state population (lowering its free energy by ~1 k<sub>B</sub>T and barrier by ~2 k<sub>B</sub>T), while crystal packing acts as an orthogonal perturbation that further stabilizes the closed loop (89.4% closed).</li>
    <li><strong>Functional relevance across the PDZ family:</strong> Residue-level thermal deviations in the crystal correlate strongly (<strong>Pearson r = 0.70, P &lt; 0.0001</strong>) with apo→holo structural changes across 10 homologous PDZ crystal pairs, peaking at conserved allosteric loops (β<sub>1</sub>–β<sub>2</sub>, β<sub>2</sub>–β<sub>3</sub>, α<sub>1</sub>).</li>
    <li><strong>Excited states are pre-sampled at equilibrium:</strong> Electric-field-stimulated conformations from EFX experiments already reside within the unperturbed equilibrium simulation ensemble.</li>
  </ul>
  <figure class="pub-figure">
    <a href="/images/papers/efx/fig4-clamping.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/efx/fig4-clamping.png" alt="PCA of beta1-beta2 clamping loop, three conformational states, and free energy profiles in crystal vs solution" />
    </a>
    <figcaption><strong>Figure 4 — Environment &amp; ligand effects on β<sub>1</sub>–β<sub>2</sub> clamping.</strong> Three loop states (closed, intermediate, open) and their Ser14–Gly78 distance distributions and free energy profiles across crystal (bound), solution (bound), and solution (apo).</figcaption>
  </figure>
  <figure class="pub-figure pub-figure--compact">
    <a href="/images/papers/efx/fig5-functional.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/efx/fig5-functional.png" alt="Comparison of crystal MD deviation profile with ligand-induced deviations across PDZ homologs mapped onto 3D structure" />
    </a>
    <figcaption><strong>Figure 5 — Crystal fluctuations match PDZ function.</strong> Equilibrium Cα deviations in the crystal (purple) closely track ligand-induced changes across PDZ homologs (black; r = 0.70), concentrated at the β<sub>1</sub>–β<sub>2</sub> and β<sub>2</sub>–β<sub>3</sub> loops.</figcaption>
  </figure>
</section>
