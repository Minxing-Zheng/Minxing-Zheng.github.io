---
title: "Beyond Prediction: Conformal Inference for Latent Distributional Parameters"
short: "LatentCP"
plain: "Some quantities can’t be measured directly, like the age of an ancient bone or wildfire risk. *LatentCP* still gives them valid uncertainty quantification, without a prior or estimating the latent parameters."
page_figure: false   # the thumbnail is the full poster, unreadable at page width
collection: publications
category: workshops
cv_order: 1
permalink: /publication/latent-conformal-inference
excerpt: "A prior-free conformal framework for constructing finite-sample valid uncertainty sets for latent distributional parameters using only observed context–response pairs and a specified forward model."
date: 2026-08-04
venue: "NeurIPS 2026 MLxOR Workshop"
status: accepted
badge: "NeurIPS 2026 Workshop"
venues:
  - label: "Short version"
    name: "NeurIPS 2026 Workshop on ML×OR"
acceptance_note: "Short version accepted at the NeurIPS 2026 Workshop on ML×OR"
publication_type: "Workshop paper"
authors: "Minxing Zheng, Wenbin Zhou, and Shixiang Zhu"
paperurl: "https://arxiv.org/abs/2608.03607"
posterurl: "/files/posters/latentcp_mlxor2026_poster.pdf"
paper_label: "Current arXiv preprint"
citation_label: "Full preprint"
featured: true
pinned: true
featured_order: 2
feature_summary: "LatentCP constructs uncertainty sets for unobserved distributional parameters from observed context–response pairs and a specified forward model, without latent calibration labels."
citation: 'Minxing Zheng, Wenbin Zhou, and Shixiang Zhu. (2026). &quot;Beyond Prediction: Conformal Inference for Latent Distributional Parameters.&quot; <i>arXiv:2608.03607</i>.'
thumb: "/images/papers/latentcp-poster.jpg"
thumb_alt: "LatentCP poster"
---

**Short version accepted at the NeurIPS 2026 Workshop on ML×OR.** The full preprint is available on [arXiv](https://arxiv.org/abs/2608.03607).

We develop LatentCP, a conformal framework that transfers calibrated uncertainty in observable response space back to an unobserved latent parameter through a known forward model. The method provides finite-sample marginal coverage without latent calibration labels, a unique inverse mapping, or knowledge of the latent mixing distribution.
