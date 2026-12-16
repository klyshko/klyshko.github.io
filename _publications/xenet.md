---
title: "XENet: Using a new graph convolution to accelerate the timeline for protein design on quantum computers"
collection: publications
permalink: /publication/xenet
excerpt: "An edge-updating graph neural network convolution (XENet) that prunes 40% of unproductive protein side-chain rotamers without quality loss, shrinking quantum qubit requirements by 40% and classical memory by 68%."
date: 2021-09-27
venue: "PLoS Computational Biology"
paperurl: "/files/xenet.pdf"
doi_url: "https://doi.org/10.1371/journal.pcbi.1009037"
code_url: "https://menten-gcn.readthedocs.io/en/latest/"
code_label: "MentenGCN Docs"
data_url: "https://menten-ai-public.s3.us-east-2.amazonaws.com/Maguire-XENet-2021/best_XENet.h5"
data_label: "Trained Weights"
authors_html: "Jack B. Maguire<sup>1</sup>, Daniele Grattarola<sup>2</sup>, Vikram Khipple Mulligan<sup>3</sup>, <strong>Eugene Klyshko</strong><sup>1,4</sup>, Hans Melo<sup>1</sup>"
affiliations: "<sup>1</sup>Menten AI, Inc. · <sup>2</sup>Università della Svizzera italiana · <sup>3</sup>Center for Computational Biology, Flatiron Institute · <sup>4</sup>Dept. of Physics, University of Toronto"
tldr: "Designing a protein sequence requires searching an exponentially large space of amino-acid side-chain conformations (&ldquo;rotamers&rdquo;). We developed <strong>XENet</strong>, an edge-updating graph neural network that identifies and prunes 40% of unproductive rotamers upfront—cutting classical memory by 68%, quantum qubit requirements by 40%, and shrinking the search space by orders of magnitude with zero loss in design quality."
highlights:
  - value: "-40%"
    label: "Rotamers &amp; logical qubits"
    detail: "Prunes 40% of candidate side-chain rotamers with zero degradation in Rosetta design energy."
  - value: "-68% RAM"
    label: "3× lower pre-computation memory"
    detail: "Quadratic scaling of pairwise rotamer energies cuts pre-computation RAM to 32% of baseline."
  - value: "165×–10<sup>183</sup>×"
    label: "Solution-space reduction"
    detail: "Shrinks the combinatorial search space by 0.6<sup>N</sup> from 10-residue quantum cores to 827-residue proteins."
teaser_image: "/images/papers/xenet/fig1-architecture.png"
teaser_alt: "FixbbGCN neural network architecture comparing XENet layers that update both node X and edge E tensors against ECC and CrystalConv"
teaser_caption: "<strong>Figure 1 — XENet &amp; FixbbGCN architecture.</strong> Unlike standard edge-aware GNNs (ECC, CrystalConv, panel B) that keep edge tensors static, XENet (panel A) jointly convolves and updates both node (<strong>X</strong>) and asymmetric directed edge (<strong>E</strong>) representations across message-passing layers."
citation: 'Maguire JB, Grattarola D, Mulligan VK, Klyshko E, Melo H (2021). "XENet: Using a new graph convolution to accelerate the timeline for protein design on quantum computers." <i>PLoS Computational Biology</i> 17(9):e1009037.'
bibtex: |-
  @article{maguire2021xenet,
    title   = {XENet: Using a new graph convolution to accelerate the timeline for protein design on quantum computers},
    author  = {Maguire, Jack B. and Grattarola, Daniele and Mulligan, Vikram Khipple and Klyshko, Eugene and Melo, Hans},
    journal = {PLoS Computational Biology},
    volume  = {17},
    number  = {9},
    pages   = {e1009037},
    year    = {2021},
    doi     = {10.1371/journal.pcbi.1009037}
  }
---

<section class="pub-section">
  <div class="pub-section__eyebrow">Overview &amp; Abstract</div>
  <h2>Using edge-updating GNNs to shrink protein design search spaces</h2>
  <p>In fixed-backbone protein design, each sequence position can adopt hundreds of candidate amino-acid identities and side-chain orientations (<strong>rotamers</strong>), creating a combinatorial search space of size <em>D<sup>N</sup></em> that quickly overwhelms both classical solvers and near-term quantum computers with limited qubit counts. Learning to eliminate unlikely rotamers before optimization makes far larger design problems tractable.</p>
  <p>Proteins naturally form 3D residue graphs, yet standard graph convolutions treat edge features as static inputs and degrade sharply past two layers. We introduce <strong>XENet</strong>, a message-passing layer that processes both incoming and outgoing asymmetric edge features with self-attention and updates both node (<strong>X</strong>) and edge (<strong>E</strong>) tensors. Integrated into Rosetta's packing protocol as <strong>FixbbGCN</strong>, XENet prunes <strong>40% of candidate rotamers</strong> without losing energy quality—cutting pre-computation RAM by &gt;3×, quantum annealing qubits by 40%, and search space size by 165× on a 10-residue quantum core and up to 2.9×10<sup>183</sup> on full-length proteins.</p>
</section>

<section class="pub-section">
  <div class="pub-section__eyebrow">Method</div>
  <h2>Joint node &amp; directed-edge message passing (XENet + FixbbGCN)</h2>
  <p>Geometric relationships between two protein residues are inherently directional: the relative orientation seen from residue <em>i</em> to <em>j</em> differs from <em>j</em> to <em>i</em>. Each XENet layer concatenates node embeddings with both directed edge vectors (<em>e<sub>i,j</sub></em> and <em>e<sub>j,i</sub></em>), aggregates incoming and outgoing flows via separate attention heads, and updates both node and edge representations via MLPs.</p>
  <ul class="pub-takeaways">
    <li><strong>Training data:</strong> 919,104 training and 230,336 validation residue environments generated from 1,206 Top8000 structures using Rosetta FastDesign (46 node features, 28 edge features, 54 rotamer χ<sub>1</sub>-bin multi-label targets).</li>
    <li><strong>Superior depth stability:</strong> While ECC and CrystalConv collapse at 3 layers (AUC dropping from ~0.986 to 0.62), 3-layer XENet reaches the best overall performance (<strong>0.9883 ROC-AUC</strong>, 0.134 BCE loss) and trains stably up to 5 layers.</li>
  </ul>
  <div class="pub-figure-grid">
    <figure class="pub-figure">
      <a href="/images/papers/xenet/fig2-depth.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
        <img src="/images/papers/xenet/fig2-depth.png" alt="Validation loss vs number of graph convolutional layers for ECC, CrystalConv, and XENet" />
      </a>
      <figcaption><strong>Figure 2 — Depth tolerance at fixed parameter count.</strong> ECC and CrystalConv fail to train at 3 layers, whereas XENet maintains low validation loss across 1–5 graph convolution layers.</figcaption>
    </figure>
    <figure class="pub-figure">
      <a href="/images/papers/xenet/fig3-quantum.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
        <img src="/images/papers/xenet/fig3-quantum.png" alt="Quantum FixbbGCN benchmark showing Rosetta energy vs fraction of rotamers kept and RAM usage on D-Wave Advantage" />
      </a>
      <figcaption><strong>Figure 3 — D-Wave Advantage quantum benchmark.</strong> On a 10-residue core design (PDB 1SFX), XENet preserves Rosetta score down to ~60% rotamers and 32% RAM (outperforming CrystalConv at 64% and ECC at 70%).</figcaption>
    </figure>
  </div>
</section>

<section class="pub-section">
  <div class="pub-section__eyebrow">Main Results</div>
  <h2>Consistent 40% rotamer pruning from 102- to 827-residue full proteins</h2>
  <p>Evaluating FixbbGCN-XENet on six full-length low-homology Top8000 proteins (from 102 positions / 63k rotamers up to 827 positions / 836k rotamers) confirms that the 40% pruning regime transfers smoothly to realistic full-protein design problems.</p>
  <ul class="pub-takeaways">
    <li><strong>No loss in Rosetta energy:</strong> Across all six benchmarks (1SFX, 1ECO, 1D4O, 1W2C, 1O4S, 1PJ5), Rosetta REU scores remain within baseline variance down to 55–60% of the original rotamer count.</li>
    <li><strong>Exponential classical &amp; linear quantum gains:</strong> Pruning 40% of rotamers reduces logical qubits linearly by 40% in QPacker while shrinking the total combinatorial space by <strong>4.3×10<sup>23</sup> to 2.9×10<sup>183</sup></strong> for classical exact and Monte Carlo solvers.</li>
  </ul>
  <figure class="pub-figure">
    <a href="/images/papers/xenet/fig4-classical.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/xenet/fig4-classical.png" alt="Classical Rosetta FixbbGCN benchmark across six protein backbones from 102 to 827 positions" />
    </a>
    <figcaption><strong>Figure 4 — Full-protein classical benchmark.</strong> Mean Rosetta scores (± SD over 10 runs) across six protein backbones (1SFX, 1ECO, 1D4O, 1W2C, 1O4S, 1PJ5) remain steady down to ~55–60% of candidate rotamers.</figcaption>
  </figure>
</section>
