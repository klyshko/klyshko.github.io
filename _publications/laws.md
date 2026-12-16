---
title: "LAWS: Local Alignment for Water Sites — tracking ordered water in simulations"
collection: publications
permalink: /publication/laws
excerpt: "A GPS-multilateration-inspired local alignment algorithm for tracking crystallographic water sites in flexible molecular dynamics simulations."
date: 2023-07-25
venue: "Biophysical Journal"
paperurl: "/files/laws.pdf"
doi_url: "https://doi.org/10.1016/j.bpj.2022.09.012"
code_url: "https://github.com/rauscher-lab/LAWS"
code_label: "GitHub Code"
data_url: "https://doi.org/10.5281/zenodo.6478270"
data_label: "Zenodo Data"
contribution_note: "Co-first author"
authors_html: "<strong>Eugene Klyshko</strong><sup>1,2,*</sup>, Justin Sung-Ho Kim<sup>1,2,*</sup>, Sarah Rauscher<sup>1,2,3</sup>"
affiliations: "<sup>1</sup>Dept. of Physics, U of T · <sup>2</sup>Dept. of Chemical &amp; Physical Sciences, U of T Mississauga · <sup>3</sup>Dept. of Chemistry, U of T · <sup>*</sup>Equal contribution"
tldr: "Ordered water molecules resolved in crystal structures are a key benchmark for molecular dynamics, but standard global-alignment methods break down whenever a protein flexes. <strong>LAWS</strong> borrows GPS multilateration to track each water site relative to its local coordinating atoms—recovering 100% of high-confidence crystal waters and staying accurate even in flexible solution simulations."
highlights:
  - value: "100%"
    label: "Low B-factor water recall"
    detail: "Every high-confidence crystal water site (&lt;20 Å²) is preserved when tracked with LAWS."
  - value: "63% vs 5%"
    label: "Solution recall vs. global align"
    detail: "Eliminates alignment drift when proteins flex in solution (76% vs 68% in the crystal)."
  - value: "~2.4×"
    label: "Sharper local water density"
    detail: "Water is ~17× denser than bulk within 0.2 Å of LAWS sites (vs. ~7× under global alignment)."
teaser_image: "/images/papers/laws/fig1-overview.png"
teaser_alt: "Schematic comparing density-based and coordinate-based global vs local alignment methods for crystallographic water analysis"
teaser_caption: "<strong>Figure 1 — Positioning LAWS among water-analysis methods.</strong> Global alignment (A, B) superimposes the whole protein onto the static crystal structure, causing false clashes when domains flex. LAWS (C, D) tracks each water site relative to its local coordinating atoms and yields both explicit coordinates and radial density profiles."
citation: 'Klyshko E, Kim JS-H, Rauscher S (2023). "LAWS: Local alignment for water sites—Tracking ordered water in simulations." <i>Biophysical Journal</i> 122(14):2871–2883.'
bibtex: |-
  @article{klyshko2023laws,
    title   = {LAWS: Local alignment for water sites---Tracking ordered water in simulations},
    author  = {Klyshko, Eugene and Kim, Justin Sung-Ho and Rauscher, Sarah},
    journal = {Biophysical Journal},
    volume  = {122},
    number  = {14},
    pages   = {2871--2883},
    year    = {2023},
    doi     = {10.1016/j.bpj.2022.09.012}
  }
---

<section class="pub-section">
  <div class="pub-section__eyebrow">Overview &amp; Abstract</div>
  <h2>How GPS multilateration solves water tracking on flexible proteins</h2>
  <p>High-resolution X-ray crystal structures resolve not only protein coordinates, but also ordered <strong>crystallographic water sites (CWS)</strong> held in place by hydrogen bonds. Checking whether simulations preserve these water sites is a direct test of protein–water force fields—yet conventional methods rigidly align the entire simulated protein onto the static crystal structure, creating artificial clashes whenever loops or domains move.</p>
  <p>We introduce <strong>LAWS (Local Alignment for Water Sites)</strong>, an algorithm inspired by <strong>multilateration in GPS navigation</strong>. Just as a GPS receiver locates itself from distances to overhead satellites, LAWS locates each water site in every simulation frame from its reference distances to nearby coordinating protein atoms. Comparing the resulting local radial water density against bulk water cleanly classifies each site as preserved, bulk-like, or obstructed while quantifying local structural distortion.</p>
</section>

<section class="pub-section">
  <div class="pub-section__eyebrow">Method</div>
  <h2>Weighted least-squares multilateration + bulk-water RDF classification</h2>
  <p>For each crystallographic water site, LAWS identifies 4–10 coordinating heavy protein atoms (including symmetry-related chains at crystal interfaces) within 4.5 Å, weights them inversely by crystal distance (<em>w<sub>i</sub></em> ∝ 1/<em>d̂<sub>i</sub></em>), and minimizes the weighted squared distance error per MD frame via Levenberg–Marquardt optimization.</p>
  <ul class="pub-takeaways">
    <li><strong>Parameter-free classification against bulk control:</strong> Measuring the nearest-water radial distribution function <em>g(r) = P(r)/r²</em> up to <em>d<sub>OO</sub>/2</em> cleanly separates every water site into <strong>preserved</strong>, <strong>bulk-like</strong>, or <strong>obstructed</strong> without data-driven clustering heuristics.</li>
    <li><strong>Built-in structural perturbation metric:</strong> The minimized LAWS objective directly measures how strongly the local coordinating pocket deformed relative to the crystal structure.</li>
  </ul>
  <figure class="pub-figure">
    <a href="/images/papers/laws/fig2-pipeline.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/laws/fig2-pipeline.png" alt="LAWS pipeline showing multilateration of water sites and P(r) and RDF g(r) distributions for preserved, bulk-like, and obstructed sites" />
    </a>
    <figcaption><strong>Figure 2 — The LAWS pipeline.</strong> (A) Water sites (yellow) are localized per frame from crystal reference distances to coordinating atoms across chains, with distant bulk sites (gray) as control. (B, C) Nearest-water distance distributions <em>P(r)</em> and radial densities <em>g(r)</em> classify preserved, bulk-like, and obstructed sites.</figcaption>
  </figure>
</section>

<section class="pub-section">
  <div class="pub-section__eyebrow">Main Results</div>
  <h2>Higher water localization &amp; disentangling intrinsic vs. crystal-packing waters</h2>
  <p>Applying LAWS to 1 µs unit-cell crystal simulations (376 CWS across 4 chains) and 10 × 1 µs solution simulations of the LNX2<sup>PDZ2</sup> domain reveals clear gains over global alignment and separates crystal-stabilized waters from intrinsic protein hydration sites.</p>
  <ul class="pub-takeaways">
    <li><strong>Sharper density peaks &amp; higher recall:</strong> LAWS recovers <strong>76%</strong> of crystal water sites vs. 68% for global alignment (and <strong>100%</strong> of low B-factor sites &lt;20 Å²), with a ~2.4× higher water density peak within 0.2 Å.</li>
    <li><strong>Resilient to conformational drift in solution:</strong> In solution (4.5 Å RMSD), global alignment collapses to <strong>5%</strong> recall, whereas LAWS maintains a steady <strong>63%</strong> recall over time.</li>
    <li><strong>Intrinsic pocket waters persist across environments:</strong> Intrachain waters show virtually identical retention in crystal (76%) and solution (74%, 25 shared sites), whereas interchain interface waters drop markedly without crystal packing (45% lost in solution vs. 25% in crystal).</li>
  </ul>
  <figure class="pub-figure pub-figure--compact">
    <a href="/images/papers/laws/fig5-density.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/laws/fig5-density.png" alt="Nearest-water distance distribution P(r) and RDF g(r) comparing LAWS vs global alignment" />
    </a>
    <figcaption><strong>Figure 5 — Sharper water localization.</strong> Preserved sites tracked by LAWS (red) show ~17× bulk water density within 0.2 Å vs. ~7× for global alignment (blue).</figcaption>
  </figure>
  <figure class="pub-figure">
    <a href="/images/papers/laws/fig9-solution-vs-crystal.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/laws/fig9-solution-vs-crystal.png" alt="CWS recall over time in solution and crystal comparing LAWS vs global alignment and interchain vs intrachain loss" />
    </a>
    <figcaption><strong>Figure 9 — Crystal vs. solution water preservation.</strong> (A, B) LAWS sustains 63% recall in solution where global alignment drops to 5%. (C, D) Intrachain waters remain preserved in solution while interchain waters depend on crystal contacts.</figcaption>
  </figure>
</section>
