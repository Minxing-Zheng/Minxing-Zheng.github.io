---
title: "Generative Conformal Prediction with Optimized Coverage Allocation"
short: "ORCA"
plain: "How much should you trust a generative model’s answer? *ORCA* provides uncertainty sets around its generated samples that contain the true answer with high probability."
collection: publications
category: conferences
cv_order: 1
permalink: /publication/generative-conformal-prediction
excerpt: "ORCA uses density-ranked generative samples and optimized coverage allocation to construct efficient prediction regions with finite-sample marginal coverage. <a href='/orca/'>Interactive demo</a>."
date: 2026-09-24
venue: "NeurIPS"
status: published
badge: "NeurIPS 2026"
venues:
  - name: "Advances in Neural Information Processing Systems (NeurIPS), 2026"
authors: "Minxing Zheng and Shixiang Zhu"
paperurl: "https://neurips.cc/virtual/2026/poster/149988"
posterurl: "/files/posters/orca_poster.pdf"
paper_label: "NeurIPS page"
preprinturl: "https://arxiv.org/abs/2410.13735"
projecturl: "/orca/"
codeurl: "https://github.com/Minxing-Zheng/ORCA"
thumb_link: "/orca/"
featured: true
featured_order: 1
feature_summary: "ORCA ranks samples from a generative model by local density, optimizes rank-specific radii, and calibrates the resulting prediction regions for finite-sample marginal coverage."
citation: 'Minxing Zheng and Shixiang Zhu. (2026). &quot;Generative Conformal Prediction with Optimized Coverage Allocation.&quot; In <i>Advances in Neural Information Processing Systems (NeurIPS)</i>.'
thumb: "/images/papers/orca.jpg"
thumb_fit: contain
thumb_alt: "Prediction sets from Standard CP, PCP and ORCA on the same generated samples"
---

ORCA ranks samples from a conditional generative model using a local density proxy, optimizes rank-specific radii on an exploration split, and calibrates the result on a separate split. This yields adaptive prediction regions with finite-sample marginal coverage.

See the [NeurIPS paper page](https://neurips.cc/virtual/2026/poster/149988), the [revised arXiv preprint](https://arxiv.org/abs/2410.13735), the [interactive demo](/orca/), and the [code](https://github.com/Minxing-Zheng/ORCA).
