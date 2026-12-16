---
title: "petiteFinder: an automated computer vision tool to compute Petite colony frequencies in baker's yeast"
collection: publications
permalink: /publication/petitefinder
excerpt: "A deep-learning object detection pipeline (Faster R-CNN + ResNet-50-FPN + SAHI) that automates Grande/Petite yeast colony counting at up to 100× the speed of manual annotation."
date: 2023-02-02
venue: "BMC Bioinformatics"
paperurl: "/files/pf.pdf"
doi_url: "https://doi.org/10.1186/s12859-023-05168-5"
code_url: "https://github.com/javathejhut/petiteFinder"
code_label: "GitHub &amp; Dataset"
authors_html: "Christopher J. Nunn<sup>1</sup>, <strong>Eugene Klyshko</strong><sup>1,2</sup>, Sidhartha Goyal<sup>1,3</sup>"
affiliations: "<sup>1</sup>Dept. of Physics, U of T · <sup>2</sup>Dept. of Chemical &amp; Physical Sciences, U of T Mississauga · <sup>3</sup>IBBME, University of Toronto"
tldr: "Measuring the fraction of tiny &ldquo;Petite&rdquo; yeast colonies on agar plates is a classic assay for mitochondrial health, but manual counting is slow and hard to reproduce. <strong>petiteFinder</strong> pairs sliced-image inference (SAHI) with Faster R-CNN to detect and classify Grande and Petite colonies automatically—matching human accuracy at up to 100× the speed."
highlights:
  - value: "0.96 mAP"
    label: "Detection accuracy (IoU 0.5)"
    detail: "0.96 / 0.99 Grande and 0.96 / 0.98 Petite precision / recall across 1,327 test colonies."
  - value: "1.7% MAE"
    label: "Petite frequency error"
    detail: "Falls inside the theoretical binomial sampling error envelope with zero manual tuning."
  - value: "10–100×"
    label: "Throughput speedup"
    detail: "~2 seconds per scanned Petri dish on a consumer GPU (GTX 1070), plus an interactive GUI."
teaser_image: "/images/papers/petitefinder/fig2-architecture.png"
teaser_alt: "petiteFinder object detection pipeline combining SAHI sliding-window slicing, ResNet-50-FPN backbone, Faster R-CNN, and Non-Maximum Merging"
teaser_caption: "<strong>Figure 2 — petiteFinder detection architecture.</strong> High-resolution Petri dish scans are sliced via SAHI into overlapping windows, scaled to 1024×1024, passed through a COCO-pretrained ResNet-50-FPN + Faster R-CNN detector, and reassembled with greedy Non-Maximum Merging (NMM) to preserve tiny Petite colonies."
citation: 'Nunn CJ, Klyshko E, Goyal S (2023). "petiteFinder: an automated computer vision tool to compute Petite colony frequencies in baker&#39;s yeast." <i>BMC Bioinformatics</i> 24:50.'
bibtex: |-
  @article{nunn2023petitefinder,
    title   = {petiteFinder: an automated computer vision tool to compute Petite colony frequencies in baker's yeast},
    author  = {Nunn, Christopher J. and Klyshko, Eugene and Goyal, Sidhartha},
    journal = {BMC Bioinformatics},
    volume  = {24},
    number  = {1},
    pages   = {50},
    year    = {2023},
    doi     = {10.1186/s12859-023-05168-5}
  }
---

<section class="pub-section">
  <div class="pub-section__eyebrow">Overview &amp; Abstract</div>
  <h2>Why automating the Petite colony assay requires small-object detection</h2>
  <p>In baker's yeast (<em>Saccharomyces cerevisiae</em>), cells that lose mitochondrial respiration can still grow on fermentable media, forming visibly smaller, more translucent <strong>Petite</strong> colonies alongside larger wild-type <strong>Grande</strong> colonies. The fraction of Petite colonies on a Petri dish provides a simple readout of mitochondrial DNA integrity, but counting hundreds of tiny colonies by eye bottlenecks large-scale studies and hurts reproducibility across labs.</p>
  <p>We developed <strong>petiteFinder</strong>, an open-source computer vision pipeline that segments and classifies Grande and Petite colonies in a single pass directly from scanned Petri dish images. Without requiring manual per-plate thresholds, it achieves accuracy on par with expert human annotation at <strong>10–100× higher throughput</strong> and dramatically outperforms classical semi-supervised colony counters.</p>
</section>

<section class="pub-section">
  <div class="pub-section__eyebrow">Dataset &amp; Small-Object Challenge</div>
  <h2>Standardized 6-plate scanning and sliced inference (SAHI)</h2>
  <p>A key failure mode of standard object detectors on full Petri dish scans (2376×2288 px) is downsampling: shrinking an entire dish to 1024×1024 erases tiny Petite colonies. Pairing a standardized imaging setup with Slicing Aided Hyper Inference (SAHI) solved this bottleneck.</p>
  <ul class="pub-takeaways">
    <li><strong>Annotated dataset:</strong> 83 Petri dish scans across synthetic (ideal &amp; diffuse non-ideal) and complete media totaling <strong>5,799 labeled colonies</strong> (2,716 Petite, 3,083 Grande), imaged 6 plates at a time using an open-source 3D-printed scanner insert.</li>
    <li><strong>Scale-matched training:</strong> 512×512 crops upsampled to 1024×1024 match COCO object scales for transfer learning on ResNet-50-FPN + Faster R-CNN with photometric and geometric augmentations.</li>
    <li><strong>Human-in-the-loop GUI &amp; CLI:</strong> Exports Petite frequency CSVs, COCO JSON annotations, and includes an interactive <em>amend</em> GUI to inspect low-confidence predictions and edit bounding boxes.</li>
  </ul>
  <figure class="pub-figure">
    <a href="/images/papers/petitefinder/fig1-dataset.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/petitefinder/fig1-dataset.png" alt="Scanned 6-plate Petri dish setup with 3D-printed insert and cropped labeled Grande and Petite colony plates" />
    </a>
    <figcaption><strong>Figure 1 — Labeled yeast colony dataset.</strong> (a) Six Petri dishes scanned simultaneously in a 3D-printed alignment insert. (b) Individual plate crops spanning non-ideal synthetic, ideal synthetic, and complete media with Grande (blue) and Petite (orange) ground-truth annotations.</figcaption>
  </figure>
</section>

<section class="pub-section">
  <div class="pub-section__eyebrow">Main Results</div>
  <h2>Human-level accuracy, resolution robustness &amp; gains over semi-supervised baselines</h2>
  <p>Evaluated on a held-out test set of 17 plates (1,327 colonies), petiteFinder matches manual annotation accuracy without per-image threshold tuning and stays robust down to ~1 MP plate resolution (~950×915 px).</p>
  <ul class="pub-takeaways">
    <li><strong>Below experimental sampling noise:</strong> Mean absolute error in Petite frequency is <strong>1.7% ± 1.2%</strong>—smaller than the theoretical binomial sampling standard deviation across most frequency regimes.</li>
    <li><strong>Large gains on small Petite colonies:</strong> Compared to finely tuned semi-supervised baselines (OpenCFU, CellProfiler, and Otsu/watershed + clustering), petiteFinder improves <strong>Petite precision by +59%</strong> and <strong>Petite recall by +18%</strong> at IoU 0.25 (0.97 / 0.98 vs. 0.61 / 0.83) and reaches <strong>0.96 / 0.98</strong> at IoU 0.50.</li>
    <li><strong>Class-agnostic segmentation:</strong> Achieves 0.97 precision and 1.00 recall at IoU 0.50 (vs. 0.54 / 0.65 for OpenCFU and 0.32 / 0.75 for CellProfiler).</li>
  </ul>
  <figure class="pub-figure">
    <a href="/images/papers/petitefinder/fig4-performance.png" target="_blank" rel="noopener noreferrer" class="pub-figure__link" title="Open full-resolution figure">
      <img src="/images/papers/petitefinder/fig4-performance.png" alt="Predicted vs manually counted Petite frequencies within binomial sampling error and precision/recall vs image resolution" />
    </a>
    <figcaption><strong>Figure 4 — Benchmark accuracy and resolution robustness.</strong> (a) Plate-wise predicted vs. manual Petite frequencies across all 17 test plates (1.7% MAE), closely tracking the binomial sampling envelope (gray). (b) Precision, recall, and frequency error remain stable down to ~0.4× training resolution (~950×915 px).</figcaption>
  </figure>
</section>
