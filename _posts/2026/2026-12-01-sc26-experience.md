---
layout: post
title: "Supercomputing 26 Experience: Presenting HPC Site Profiles in Chicago"
date: 2026-12-01T12:00:00-05:00
author: Cooperative Computing Lab
image: /assets/blog/2026/sc26-experience/sc26-banner.png
categories:
  - news
  - publications
tags:
  - news
  - sc26
  - hpc
  - workflow-portability
  - site-profiles
description: In November, Saiful attended Supercomputing 26 in Chicago to present his new research on evidence-backed HPC site profiles and agentic discovery.
toc: false
related_posts: false

---
<div class="row justify-content-sm-center">
  <div class="col-sm-8">
    {% include figure.liquid path="/assets/blog/2026/sc26-experience/IMG_5038.png" title="" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

One of the graduate students from our lab, **Md Saiful Islam**, recently traveled to Chicago to attend **Supercomputing 26 (SC26)**, where he presented his latest research on solving the missing half of scientific workflow portability in the paper: **[The Other Half of Workflow Portability: Evidence-Backed HPC Site Profiles with Agentic Discovery](https://arxiv.org/abs/2610.00971)**. Here is a look at the work he presented and the experience:

Even when workflows are packaged cleanly with containers, Conda environments, or Floability backpacks, moving them to a new HPC cluster still requires frustrating trial and error. That is because none of those tools describe how a specific HPC site *must be used*, such as its batch queue policies, storage layouts, or network permissions.

To bridge that gap, he introduced the **HPC site profile**: a structured, evidence-backed document built automatically through a three-step discovery pipeline:

* Measuring the login node to capture directly observable system configurations.
* Extracting typed fields from site documentation using a bounded language-model agent.
* Submitting lightweight pilot jobs to probe eligible unresolved fields on compute nodes.

Crucially, every discovered field is verified against concrete evidence, or discarded, ensuring that deterministic rules, rather than the language model, decide what enters the final profile. Using these profiles, deployment tools can automatically "preflight" a workflow into a valid execution plan or surface an early, explainable failure before wasting queue time. We demonstrated this pipeline across **Purdue Anvil**, **TACC Stampede3**, and **Notre Dame CRC**.

<div class="row justify-content-sm-center">
  <div class="col-sm-8">
    {% include figure.liquid path="/assets/blog/2026/sc26-experience/IMG_4950.png" title="" class="img-fluid rounded z-depth-1" zoomable=true %}
    {% include figure.liquid path="/assets/blog/2026/sc26-experience/IMG_4954.png" title="" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>

---

### Resources

* **Paper Preprint:** [The Other Half of Workflow Portability: Evidence-Backed HPC Site Profiles with Agentic Discovery (arXiv:2610.00971)](https://arxiv.org/abs/2610.00971)
