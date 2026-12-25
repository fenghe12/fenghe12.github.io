---
permalink: /
title: "He Feng"
excerpt: "Ph.D. Student at Harbin Institute of Technology"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# 👋 About me

- I am a direct Ph.D. student in Electronic Information at [Harbin Institute of Technology (HIT)](https://www.hit.edu.cn/), advised by Prof. [Tonghua Su](http://www.hit.edu.cn/). I expect to graduate in Jun. 2029.
- I received my Bachelor's Degree in Software Engineering at [Central South University](https://en.csu.edu.cn/) in Jun. 2024.
- My [research](#current-research) focuses on **agent memory** and **recursive self-improvement (RSI)** in **multi-agent systems (MAS)**. I also work on generating **digital human videos with physiologically plausible motion**.
- I am actively **seeking research discussion and collaboration opportunities**, so feel free to contact me!

<a href='https://scholar.google.com/citations?user=_Xik6HkAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>

# 🔥 News
- *2026.12*: &nbsp;🎉🎉 Our paper "[DH-OmniFace](https://fenghe12.github.io/DH-OmniFace/)" has been officially accepted by [IEEE Transactions on Multimedia](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=6046)! The [Hugging Face dataset repository](https://huggingface.co/datasets/jjuik2014/DH-OmniFace) is now online (will be publicly available soon). (<span style="color:red">CCF-A, First Author</span>)
- *2026.12*: &nbsp;🚀 Released a project preview for our ongoing counterfactual physical whole-body HOI video generation work ([PhysCF-HOI](https://fenghe12.github.io/PhysCF-HOI/), tentative title) with Unitree G1 motion retargeting.
- *2026.10*: &nbsp;🏅 Selected for the **National Scholarship for Doctoral Students** at Harbin Institute of Technology.
- *2026.07*: &nbsp;🎉🎉 Our paper "CogPortrait: Fine-Grained Eye-Region Control in Portrait Animation via Hierarchical Agent Planning" has been accepted by [ACM MM 2026](https://acmmm2026.org/). (<span style="color:red">CCF-A, First Author</span>)
- *2026.05*: &nbsp;🎉🎉 Our paper "DiTalker: A unified DiT-based framework for high-quality and style-controllable portrait animation" was accepted by [Computer Vision and Image Understanding](https://doi.org/10.1016/j.cviu.2026.104819). (<span style="color:red">CCF-B, First Author</span>)
- *2025.12*: &nbsp;🎉🎉 Served as an **organizer** for the ACM Multimedia Asia 2025 Grand Challenge on [Multimodal Multiethnic Talking-Head Video Generation](https://mmasia2025.org/multimodal_multiethnic).
- *2025.06*: &nbsp;🎉🎉 Our paper "DH-FaceVid-1K: A Large-Scale High-Quality Dataset for Face Video Generation" has been accepted by [ICCV 2025](https://iccv2025.thecvf.com/). (<span style="color:red">CCF-A, Second Author</span>)
- *2024.07*: &nbsp;💼 Started Algorithm Internship at **Digital Human Group, Li Auto**.
- *2024.06*: &nbsp;🎓 Received my **Bachelor of Engineering in Software Engineering** from [Central South University](https://en.csu.edu.cn/).

<span class='anchor' id='publications'></span>

# 📝 Publications

#### 2026

<div class="publication-list" markdown="0">
  <article class="publication-entry" id="cogportrait">
    <a class="publication-figure" href="{{ '/images/publications/cogportrait-framework.webp' | relative_url }}">
      <img src="{{ '/images/publications/cogportrait-framework.webp' | relative_url }}" width="2100" height="870" alt="CogPortrait framework for facial keypoint planning and keypoint-guided video generation" loading="lazy" decoding="async">
    </a>
    <div>
      <h3>CogPortrait: Fine-Grained Eye-Region Control in Portrait Animation via Hierarchical Agent Planning</h3>
      <p><strong>He Feng</strong>, Yongjia Ma, Donglin Di, Lei Fan, Tonghua Su</p>
      <p class="publication-venue">ACM Multimedia 2026 · CCF-A</p>
      <p class="publication-links"><a href="https://arxiv.org/abs/2605.28056">arXiv</a><a href="https://fenghe12.github.io/cogportrait-io/">Project</a></p>
    </div>
  </article>
  <article class="publication-entry" id="ditalker">
    <a class="publication-figure" href="{{ '/images/publications/ditalker-framework.webp' | relative_url }}">
      <img src="{{ '/images/publications/ditalker-framework.webp' | relative_url }}" width="2001" height="790" alt="DiTalker training and inference framework with style-expression encoding and audio-style fusion" loading="lazy" decoding="async">
    </a>
    <div>
      <h3>DiTalker: A unified DiT-based framework for high-quality and style-controllable portrait animation</h3>
      <p><strong>He Feng</strong>, Yongjia Ma, Lei Fan, Donglin Di, Tonghua Su</p>
      <p class="publication-venue">Computer Vision and Image Understanding, 2026 · CCF-B</p>
      <p class="publication-links"><a href="https://doi.org/10.1016/j.cviu.2026.104819">Paper</a><a href="https://arxiv.org/abs/2508.06511">arXiv</a><a href="https://github.com/fenghe12/DiTalker-CVIU">Code</a></p>
    </div>
  </article>
  <article class="publication-entry" id="dh-omniface">
    <a class="publication-figure" href="{{ '/images/publications/dh-omniface.webp' | relative_url }}">
      <img src="{{ '/images/publications/dh-omniface.webp' | relative_url }}" width="2000" height="1015" alt="DH-OmniFace dataset overview with face and full-body subsets and the FACET benchmark" loading="lazy" decoding="async">
    </a>
    <div>
      <h3>DH-OmniFace: A Large-Scale and Multi-Attribute Dataset Suite for Controllable Face Video Generation</h3>
      <p><strong>He Feng</strong>, Donglin Di, Tonghua Su, Xiu Su, Zhongjie Wang, Xiangqian Wu, Lei Fan</p>
      <p class="publication-venue">IEEE Transactions on Multimedia, 2026 · CCF-A</p>
      <p class="publication-links"><a href="https://fenghe12.github.io/DH-OmniFace/">Project</a><a href="https://huggingface.co/datasets/jjuik2014/DH-OmniFace">Data</a></p>
    </div>
  </article>
</div>

#### 2025

<div class="publication-list" markdown="0">
  <article class="publication-entry" id="dh-facevid-1k">
    <a class="publication-figure" href="{{ '/images/publications/dh-facevid-1k.webp' | relative_url }}">
      <img src="{{ '/images/publications/dh-facevid-1k.webp' | relative_url }}" width="1039" height="287" alt="DH-FaceVid-1K samples with accompanying audio and text annotations" loading="lazy" decoding="async">
    </a>
    <div>
      <h3>DH-FaceVid-1K: A Large-Scale High-Quality Dataset for Face Video Generation</h3>
      <p>Donglin Di, <strong>He Feng</strong>, Wenzhang Sun, Yongjia Ma, Hao Li, Wei Chen, Lei Fan, Tonghua Su, Xun Yang</p>
      <p class="publication-venue">ICCV 2025 · CCF-A</p>
      <p class="publication-links"><a href="https://openaccess.thecvf.com/content/ICCV2025/html/Di_DH-FaceVid-1K_A_Large-Scale_High-Quality_Dataset_for_Face_Video_Generation_ICCV_2025_paper.html">Paper</a><a href="https://luna-ai-lab.github.io/DH-FaceVid-1K/">Project</a><a href="https://github.com/luna-ai-lab/DH-FaceVid-1K">Code</a><a href="https://huggingface.co/datasets/jjuik2014/DH-FaceVid-1K">Data</a></p>
    </div>
  </article>
</div>

#### Current Research

<div class="publication-list" markdown="0">
  <article class="publication-entry publication-entry--overview" id="physcf-hoi">
    <div>
      <h3>PhysCF-HOI: Counterfactual Physical Whole-Body Human-Object Interaction Video Generation <small>(Tentative Title)</small></h3>
      <p><strong>He Feng</strong> (First Author)</p>
      <p class="publication-venue">Ongoing Research &middot; Project Preview (Tentative Title)</p>
      <p>We have built a counterfactual whole-body human-object interaction (HOI) video synthesis preview suite that generates high-resolution (1344&times;768, 24 fps, 124-frame), camera-locked RGB videos in which both object trajectories and human bracing postures respond consistently to physical property changes. Conditioned on four disentangled inputs (empty scene, subject and action goal, object/tool reference, and explicit physical parameters such as mass and contact friction), the framework supports orthogonal counterfactual synthesis across tabletop, floor, wheeled, articulated, and cross-height actions, 360&deg; fixed-camera viewpoints, and whole-body motion retargeting onto the Unitree G1 platform. Next, we plan to expand the counterfactual task coverage and multi-view benchmark suite, release the standardized dataset and evaluation protocol alongside the upcoming paper, and extend physically consistent HOI synthesis toward downstream embodied policy learning and humanoid validation.</p>
      <p class="publication-links"><a href="https://fenghe12.github.io/PhysCF-HOI/">Project Preview</a></p>
    </div>
    <div class="publication-video-grid">
      <figure class="publication-video-item">
        <video autoplay loop muted playsinline controls preload="metadata" poster="{{ '/assets/videos/physcf-hoi/cf_dim1_acrylic_low_mu.jpg' | relative_url }}">
          <source src="{{ '/assets/videos/physcf-hoi/cf_dim1_acrylic_low_mu.mp4' | relative_url }}" type="video/mp4">
        </video>
        <figcaption>Low-Friction Slide (0.35 kg, &mu;=0.028 &rarr; 0.49 m)</figcaption>
      </figure>
      <figure class="publication-video-item">
        <video autoplay loop muted playsinline controls preload="metadata" poster="{{ '/assets/videos/physcf-hoi/cf_dim1_concrete_high_mu.jpg' | relative_url }}">
          <source src="{{ '/assets/videos/physcf-hoi/cf_dim1_concrete_high_mu.mp4' | relative_url }}" type="video/mp4">
        </video>
        <figcaption>High-Friction Halt (3.20 kg, &mu;=0.720 &rarr; 0.15 m)</figcaption>
      </figure>
      <figure class="publication-video-item">
        <video autoplay loop muted playsinline controls preload="metadata" poster="{{ '/assets/videos/physcf-hoi/v5_lift_heavy_10kg.jpg' | relative_url }}">
          <source src="{{ '/assets/videos/physcf-hoi/v5_lift_heavy_10kg.mp4' | relative_url }}" type="video/mp4">
        </video>
        <figcaption>Load-Adaptive Lifting (10 kg Squat-to-Table)</figcaption>
      </figure>
      <figure class="publication-video-item">
        <video autoplay loop muted playsinline controls preload="metadata" poster="{{ '/assets/videos/physcf-hoi/cf_dim1_acrylic_low_mu_g1.jpg' | relative_url }}">
          <source src="{{ '/assets/videos/physcf-hoi/cf_dim1_acrylic_low_mu_g1.mp4' | relative_url }}" type="video/mp4">
        </video>
        <figcaption>Retargeted onto Unitree G1</figcaption>
      </figure>
    </div>
  </article>
  <article class="publication-entry publication-entry--overview" id="tooneval">
    <div>
      <h3>ToonEval: A Diagnostic Benchmark for Cartoon Talking Portraits</h3>
      <p><strong>He Feng</strong><sup>*</sup>, Xiangyang Shi<sup>*</sup>, Yongjia Ma, Kun Wang, Haoxuan Ge, Ran Li, Tonghua Su <small>(* Equal contribution)</small></p>
      <p>ToonEval evaluates character design, rendering style, part depiction, temporal stability, and motion fidelity in generated cartoon talking portraits.</p>
    </div>
    <a class="publication-figure" href="{{ '/images/publications/tooneval-overview.webp' | relative_url }}">
      <img src="{{ '/images/publications/tooneval-overview.webp' | relative_url }}" width="2400" height="788" alt="ToonEval benchmark overview with cartoon styles and structured ground-truth annotations" loading="lazy" decoding="async">
    </a>
  </article>
  <article class="publication-entry publication-entry--overview" id="phyhoi-bench">
    <div>
      <h3>PhyHOI-Bench: Diagnosing Physical Plausibility in Third-Person Human-Object Interaction Video Generation</h3>
      <p><strong>He Feng</strong> (First Author)</p>
      <p>PhyHOI-Bench uses causal annotations to identify where generated human-object interactions depart from physically plausible behavior.</p>
    </div>
    <a class="publication-figure" href="{{ '/images/publications/phyhoi-bench.webp' | relative_url }}">
      <img src="{{ '/images/publications/phyhoi-bench.webp' | relative_url }}" width="2400" height="717" alt="PhyHOI-Bench overview of causal annotations and physical plausibility evaluation" loading="lazy" decoding="async">
    </a>
  </article>
</div>

#### Under Review
- ``TPAMI`` [Talking Face Video Generation Survey](), et al. (Contributor)

### 📜 Patents
- Two accepted internal invention patents on talking-face generation and digital human foundation models.
- *Method and System for Automatic Generation of Multilingual Educational Videos Based on Multi-Agent Collaboration* — Accepted.
- *Multi-language MOOC Teaching Video Automatic Generation System Based on Multi-Agent Collaboration* — Software Copyright.

<span class='anchor' id='educations'></span>

# 🎓 Educations
- *Sep. 2024 – Jun. 2029*, **Harbin Institute of Technology**, Direct Ph.D. in Electronic Information, Advisor: Prof. Tonghua Su
- *Sep. 2020 – Jun. 2024*, **Central South University**, B.Eng. in Software Engineering

<span class='anchor' id='internships'></span>
<span class='anchor' id='experience'></span>

# 💼 Internships

### Algorithm Intern · Advanced Computing Research Group
**[Spring Research Institute, China Electronics Corporation](https://www.cec.com.cn/2106.html) · Sep. 2026 – Present · Shenzhen, China**

### Algorithm Intern · Digital Human Group, Li Auto
**Jul. 2024 – Jan. 2025 · Beijing, China**

- Reproduced and evaluated 20+ talking-face generation models (SadTalker, AniPortrait, EMO, MuseV, VASA-1, MODA).
- Developed and evaluated OpenSora-Plan-based talking-face foundation models at 1B/3B/5B scales.
- Built a 1,000+ hour talking-face video database with MLLM-generated captions and multimodal annotations.
- Supported DH-FaceVid-1K and DH-OmniFace dataset construction.

<span class='anchor' id='projects'></span>

# 🛠️ Projects

### Digital Human Generation Foundation Model R&D
**Li Auto – University Joint Program · Jun. 2024 – Jan. 2025**

Technical route design, dataset investigation, model reproduction, and experimental validation for a 2D digital human video generation foundation model.

### Agent-Based Multilingual MOOC Teaching Video Generation System
**Jan. 2026 – Mar. 2026**

Multi-agent course video generation pipeline supporting PPT upload or course-topic input, with automatic course structuring, translation verification, voice cloning, digital human generation, video composition, and subtitle export.

<span class='anchor' id='honors-and-awards'></span>

# 🏆 Honors and Awards
- **National Scholarship for Doctoral Students**, Harbin Institute of Technology, 2026.
- **Organizer**, ACM Multimedia Asia 2025 Grand Challenge: Multimodal Multiethnic Talking-Head Video Generation.

<span class='anchor' id='academic-services'></span>

# 📚 Academic Services
- **Journal reviewer:** IEEE Transactions on Multimedia (TMM), IEEE Transactions on Circuits and Systems for Video Technology (TCSVT), Neurocomputing, Pattern Recognition, Knowledge-Based Systems, Neural Networks, Engineering Applications of Artificial Intelligence (EAAI), Expert Systems with Applications (ESWA), and Chinese Journal of Computers (计算机学报).
- **Conference reviewer:** ACM Multimedia (ACM MM), AAAI, NeurIPS, CVPR, ICLR, ICML, ICASSP, ICME, WACV, AVSS, ICPRAI, and the International Conference on Multimedia Modeling (MMM).

# 🛠️ Skills
- **Programming:** Python, PyTorch, Linux, Git, Docker, LaTeX
- **Research methods:** diffusion transformers, vision-language models, and benchmark design for video generation
- **Languages:** Chinese, English

# ☕ Beyond Research
- **Reading:** History books, historical archives, and historical time-travel fiction (especially Ming–Qing era stories), alongside classic literature and fiction such as *A Sportsman's Sketches*, *Sherlock Holmes*, and *The Witcher*—a welcome change of perspective away from reading papers and writing code.
- **Gaming:** Immersive single-player and classic titles across sci-fi and survival horror (*Half-Life*, *Dead Space*, *Resident Evil*, *Zombie Army*, *The House of the Dead*, and *Alien Shooter*), story-driven open worlds (*Mafia* and *GTA* series), classic action-RPGs (*Diablo* and *Mount & Blade*), fast-paced tactical FPS games (*Counter-Strike*, etc.), as well as handheld and mobile classics including the *Metal Max*, *Dragon Quest*, and *Pokémon* series.
- **Outdoors:** Regular jogging and mountain hiking to clear the mind and recharge after long hours in front of the screen—strictly keeping to dry land, as I still cannot swim at all.
- **Food:** Hearty Chinese comfort food—especially malatang, hot pot, rice noodles, fried rice, spicy diced chicken (*Laziji*), and chicken dumplings.

# Visitor Statistics

<p><strong id="vercount_value_site_uv">—</strong> unique visitors · <strong id="vercount_value_site_pv">—</strong> page views</p>
<iframe title="Map of recent visitor locations" src="{{ '/assets/visitor-map.html' | relative_url }}" width="560" height="280" style="display: block; width: 100%; max-width: 560px; height: auto; aspect-ratio: 2 / 1; border: 0;" sandbox="allow-scripts allow-popups allow-popups-to-escape-sandbox" referrerpolicy="origin"></iframe>
<script defer src="https://events.vercount.one/js"></script>

<p><small>Last updated on <time datetime="2026-12-10">December 10, 2026</time>.</small></p>
