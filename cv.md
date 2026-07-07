---
layout: default
title: CV
permalink: /cv/
author_profile: true
---

<div class="cv-page-header">
  <h1>CV</h1>
  {% if site.author.cv_pdf and site.author.cv_pdf != "" %}
  <a href="{{ site.author.cv_pdf | relative_url }}" class="btn-download">
    <i class="fas fa-file-pdf"></i> Download PDF
  </a>
  {% endif %}
</div>

<section class="cv-tl-section">
  <h2 class="section-label">Education</h2>
  <ul class="cv-tl-list">

    <li class="cv-tl-item">
      <div class="cv-tl-date">2026 –<br>present</div>
      <div class="cv-tl-content">
        <div class="cv-tl-title">Double PhD Degree in Neuroscience</div>
        <div class="cv-tl-place">University of Zurich (UZH) &amp; ETH Zurich (ETHZ)</div>
      </div>
    </li>

    <li class="cv-tl-item">
      <div class="cv-tl-date">2022 –<br>2025</div>
      <div class="cv-tl-content">
        <div class="cv-tl-title">Master's Degree in Artificial Intelligence</div>
        <div class="cv-tl-place">Alma Mater Studiorum, University of Bologna</div>
        <div class="cv-tl-detail">Final Grade: 110/110 with Honours · GPA: 28.96/30</div>
      </div>
    </li>

    <li class="cv-tl-item">
      <div class="cv-tl-date">2019 –<br>2022</div>
      <div class="cv-tl-content">
        <div class="cv-tl-title">Bachelor's Degree in Computer Engineering</div>
        <div class="cv-tl-place">Alma Mater Studiorum, University of Bologna</div>
        <div class="cv-tl-detail">Final Grade: 110/110 with Honours · GPA: 29.00/30</div>
      </div>
    </li>

  </ul>
</section>

<section class="cv-tl-section">
  <h2 class="section-label">Research Experience</h2>
  <ul class="cv-tl-list">

    <li class="cv-tl-item">
      <div class="cv-tl-date">Jan 2026 –<br>present</div>
      <div class="cv-tl-content">
        <div class="cv-tl-title">PhD Student in AI-based Neuromorphic Robotics</div>
        <div class="cv-tl-place">Nanorobotics Research Group, IDSIA, SUPSI, Lugano</div>
      </div>
    </li>

    <li class="cv-tl-item">
      <div class="cv-tl-date">May –<br>Dec 2025</div>
      <div class="cv-tl-content">
        <div class="cv-tl-title">Postgraduate AI Research Fellow</div>
        <div class="cv-tl-place">PULP group, Department of Electrical, Electronic and Information Engineering, UniBo</div>
        <div class="cv-tl-detail">Fellowship at the AlmaAI Institute for Human-Centered Artificial Intelligence</div>
      </div>
    </li>

    <li class="cv-tl-item">
      <div class="cv-tl-date">Oct 2024 –<br>Mar 2025</div>
      <div class="cv-tl-content">
        <div class="cv-tl-title">Master Thesis Research Intern</div>
        <div class="cv-tl-place">Dalle Molle Institute for Artificial Intelligence (IDSIA) &amp; University of Bologna</div>
        <div class="cv-tl-detail">Thesis: <em>"Federated Neural Radiance Fields on a Swarm of Miniaturized Drones"</em></div>
        <div class="cv-tl-detail">6-month internship including a 3-month research visit to the Nanorobotics Research Group in Lugano · Merit scholarship from the University of Bologna</div>
      </div>
    </li>

    <li class="cv-tl-item">
      <div class="cv-tl-date">Oct –<br>Dec 2023</div>
      <div class="cv-tl-content">
        <div class="cv-tl-title">Samsung Innovation Campus</div>
        <div class="cv-tl-place">Camplus College, Milan</div>
        <div class="cv-tl-detail">Intensive program on AI, IoT, and digital transformation · Team project: <em>Ashly</em>, an AI-powered pill dispenser for medication adherence</div>
        <div class="cv-tl-badge"><i class="fas fa-trophy"></i> First Prize, Best Team Project (2023 Edition)</div>
      </div>
    </li>

    <li class="cv-tl-item">
      <div class="cv-tl-date">Apr –<br>Jun 2022</div>
      <div class="cv-tl-content">
        <div class="cv-tl-title">Bachelor Thesis Intern</div>
        <div class="cv-tl-place">CVLab, Alma Mater Studiorum, University of Bologna</div>
        <div class="cv-tl-detail">Thesis: <em>"Creazione di un dataset tramite Smart Glasses per l'addestramento di Neural Radiance Fields"</em></div>
        <div class="cv-tl-detail">Set up Ray-Ban Stories smart glasses for dataset acquisition · Developed a neural pipeline for data pre-processing to train NeRF models</div>
      </div>
    </li>

  </ul>
</section>

<section class="cv-tl-section">
  <h2 class="section-label">Publications</h2>
  <p class="cv-tl-prose">
    See the <a href="/publications/">Publications</a> page for a full list, or my
    <a href="https://scholar.google.com/citations?hl=it&user=sab3-4IAAAAJ" target="_blank" rel="noopener">Google Scholar profile</a>.
  </p>
</section>

<section class="cv-tl-section">
  <h2 class="section-label">Skills</h2>
  <div class="cv-skills-grid">
    <div>
      <div class="skill-label">Languages</div>
      <div class="skill-items">Italian (native) · English (C2, Cambridge Proficiency) · French (basic)</div>
    </div>
    <div>
      <div class="skill-label">Programming</div>
      <div class="skill-items">Python, C (primary) · Java, JavaScript, SQL (academic)</div>
    </div>
    <div>
      <div class="skill-label">Python Libraries</div>
      <div class="skill-items">PyTorch, TensorFlow, Keras, NumPy, Pandas, Scikit-Learn</div>
    </div>
    <div>
      <div class="skill-label">HPC &amp; Tools</div>
      <div class="skill-items">CUDA, OpenMP, Git, LaTeX, Docker</div>
    </div>
    <div>
      <div class="skill-label">Simulation</div>
      <div class="skill-items">Isaac, Webots (basic)</div>
    </div>
  </div>
</section>
