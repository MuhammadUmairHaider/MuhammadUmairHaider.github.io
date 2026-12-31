---
# GENERATED from ../profile.yaml via ../sync — edit profile.yaml instead of this file.
layout: about
title: About
permalink: /
selected_papers: false
social: false
---

<div class="masthead">
  <div class="masthead-main">
    <p class="masthead-kicker">Research Monograph · Computer Science</p>
    <h1 class="masthead-title">{{ site.title }}</h1>
    <p class="masthead-subtitle">Ph.D. Candidate in Computer Science · University of Kentucky</p>
    <div class="masthead-bio">
      <p>
        I am a Ph.D. candidate in Computer Science at the University of Kentucky, advised by Dr. Muhammad AbuBakr Siddique. My research focuses on mechanistic interpretability of large language models, particularly causal circuit discovery, neuronal attribution, and representation geometry.
      </p>
      <p>
        Previously, I was a Research Associate in the Computer Vision &amp; Graphics Lab at LUMS, where I worked on neural network compression, pruning, and knowledge distillation. I received my M.S. in Computer Science from LUMS.
      </p>
    </div>
  </div>

  <aside class="masthead-dossier" aria-label="Profile overview">
    <dl class="dossier-meta">
      <dt>Location</dt>
      <dd>Lexington, KY, USA</dd>
      <dt>Ph.D. Program</dt>
      <dd>2023–Present</dd>
      <dt>Advisor</dt>
      <dd>Dr. Muhammad AbuBakr Siddique</dd>
    </dl>
    <nav class="dossier-links" aria-label="Profile links">
      <a href="mailto:{{ site.data.socials.email }}">Email</a>
      <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}&amp;hl=en" target="_blank" rel="noopener">
        Google Scholar
      </a>
      <a href="https://github.com/{{ site.data.socials.github_username }}" target="_blank" rel="noopener">GitHub</a>
      <a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}" target="_blank" rel="noopener">LinkedIn</a>
    </nav>
    <a class="dossier-cv-btn" href="{{ site.data.socials.cv_pdf | relative_url }}" target="_blank" rel="noopener">Download CV (PDF)</a>

    <div class="dossier-interests">
      <h3 class="dossier-label" id="research-interests">Research Interests</h3>
      <ol aria-labelledby="research-interests">
        <li><span>01</span> Mechanistic interpretability</li>
        <li><span>02</span> Causal circuit discovery</li>
        <li><span>03</span> Representation geometry</li>
        <li><span>04</span> Model compression</li>
      </ol>
    </div>
  </aside>
</div>

<section class="editorial-section" id="publications" aria-labelledby="publications-heading">
  <div class="section-rail">
    <span class="section-index">01</span>
    <h2 id="publications-heading">Publications</h2>
    <p class="section-count">7 Reviewed · 3 Preprints</p>
  </div>
  <div class="section-body">
    <h3>Peer-Reviewed Publications</h3>

    <div class="publications">{% bibliography --group_by none --query @*[keywords=reviewed]* %}</div>

    <h3>Preprints</h3>

    <div class="publications">{% bibliography --group_by none --query @*[keywords=preprint]* %}</div>
  </div>
</section>

<section class="editorial-section" id="talks" aria-labelledby="talks-heading">
  <div class="section-rail">
    <span class="section-index">02</span>
    <h2 id="talks-heading">Invited Talks</h2>
    <p class="section-count">3 Invited Talks</p>
  </div>
  <div class="section-body">
    <ul class="record-list">
      <li class="record-item">
        <div class="record-date">2026</div>
        <div class="record-main">
          <div class="record-title">Beyond Discrete Neuronal Attribution: A Distributional Lens on Polysemanticity in LLMs</div>
          <div class="record-sub">Australasian Language Technology Association</div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">2025</div>
        <div class="record-main">
          <div class="record-title">Exploration of Neuronal Activations</div>
          <div class="record-sub">Computer Science Department, University of Kentucky</div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">2022</div>
        <div class="record-main">
          <div class="record-title">Neural Network Compression</div>
          <div class="record-sub">Computer Vision for Digital Forestry, National Agriculture Robotics Workshop – LUMS</div>
        </div>
      </li>
    </ul>
  </div>
</section>

<section class="editorial-section" id="teaching" aria-labelledby="teaching-heading">
  <div class="section-rail">
    <span class="section-index">03</span>
    <h2 id="teaching-heading">Teaching &amp; Service</h2>
    <p class="section-count">6 Terms · 3 Service Years</p>
  </div>
  <div class="section-body">
    <h3>Teaching</h3>

    <p class="teaching-note">All appointments below were Teaching Assistant roles.</p>

    <ul class="record-list">
      <li class="record-item">
        <div class="record-date">Fall 2026</div>
        <div class="record-main">
          <div class="record-title">CS301: Practical Programming for Artificial Intelligence</div>
          <div class="record-sub">University of Kentucky</div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">Spring 2025; Fall 2024</div>
        <div class="record-main">
          <div class="record-title">CS101: Intro to Computer Science</div>
          <div class="record-sub">University of Kentucky</div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">Spring 2024</div>
        <div class="record-main">
          <div class="record-title">CS215: Design &amp; Analysis of Algorithms</div>
          <div class="record-sub">University of Kentucky</div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">Spring 2020</div>
        <div class="record-main">
          <div class="record-title">CS437/5317: Deep Learning</div>
          <div class="record-sub">LUMS</div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">Fall 2015</div>
        <div class="record-main">
          <div class="record-title">MA210: Linear Algebra</div>
          <div class="record-sub">UMT</div>
        </div>
      </li>
    </ul>

    <h3>Professional Service</h3>

    <ul class="record-list">
      <li class="record-item">
        <div class="record-date">2026</div>
        <div class="record-main">
          <div class="record-title">Reviewer</div>
          <div class="record-sub">ICML, COLM, ACL ARR, ICIP</div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">2025</div>
        <div class="record-main">
          <div class="record-title">Reviewer</div>
          <div class="record-sub">NeurIPS, ICLR, ICIP</div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">2024</div>
        <div class="record-main">
          <div class="record-title">Reviewer</div>
          <div class="record-sub">CIKM</div>
        </div>
      </li>
    </ul>
  </div>
</section>

<section class="editorial-section" id="background" aria-labelledby="background-heading">
  <div class="section-rail">
    <span class="section-index">04</span>
    <h2 id="background-heading">Background</h2>
    <p class="section-count">Education · Experience</p>
  </div>
  <div class="section-body">
    <h3>Education</h3>

    <ul class="record-list">
      <li class="record-item">
        <div class="record-date">2023–Present</div>
        <div class="record-main">
          <div class="record-title">Ph.D. in Computer Science</div>
          <div class="record-sub">University of Kentucky</div>
          <div class="record-desc">Research focus: Mechanistic Interpretability of LLMs. Advisor: Dr. Muhammad AbuBakr Siddique.</div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">2018–2020</div>
        <div class="record-main">
          <div class="record-title">M.S. in Computer Science</div>
          <div class="record-sub">Lahore University of Management Sciences (LUMS)</div>
          <div class="record-desc">Thesis: Neural Network Compression. Advisor: Dr. Murtaza Taj.</div>
        </div>
      </li>
    </ul>

    <h3>Research &amp; Industry</h3>

    <ul class="record-list">
      <li class="record-item">
        <div class="record-date">Jan 2023–Present</div>
        <div class="record-main">
          <div class="record-title">Doctoral Researcher</div>
          <div class="record-sub">University of Kentucky</div>
          <div class="record-desc">
            Proposed Multi-Granular Node Pruning for causal circuit discovery, with post hoc edge pruning, extracting compact, interpretable causal circuits from LLMs (COLM 2026). Created NeuronLens for range-based neuronal attribution (TMLR 2026). Co-authored work on automatic role-aware circuit discovery (<a href="https://arxiv.org/abs/2612.03340">arXiv:2612.03340</a>), sparse autoencoder monosemanticity (EACL Findings 2026), dimension-level conditional activation steering via GAPS (<a href="https://arxiv.org/abs/2609.01878">arXiv:2609.01878</a>), LLM lexicality effects (<a href="https://arxiv.org/abs/2606.02750">arXiv:2606.02750</a>), and feed-forward semantics in code language models (ICSC 2026).
          </div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">Jan 2020–Dec 2022</div>
        <div class="record-main">
          <div class="record-title">Research Associate</div>
          <div class="record-sub">Computer Vision &amp; Graphics Lab, LUMS</div>
          <div class="record-desc">
            Led nine researchers on neural network compression, co-supervising two M.S. theses and seven undergraduate final-year projects. Developed online network pruning (ICIP 2021), Teacher-Class Network distillation (BMVC 2021), constrained RL pruning (ICPR 2022), and Raspberry Pi edge AI nodes for water quality monitoring.
          </div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">Mar–Aug 2018</div>
        <div class="record-main">
          <div class="record-title">Full Stack Developer</div>
          <div class="record-sub">Edraak Solutions, Lahore, Pakistan</div>
          <div class="record-desc">
            Designed and implemented a genetic algorithm for cloth roll cutting optimization, increasing material yield from 91% to 96%.
          </div>
        </div>
      </li>
    </ul>

    <h3>Awards</h3>

    <ul class="record-list">
      <li class="record-item">
        <div class="record-date">2023</div>
        <div class="record-main">
          <div class="record-title">Graduate Fellowship</div>
          <div class="record-sub">University of Kentucky</div>
        </div>
      </li>
      <li class="record-item">
        <div class="record-date">2016</div>
        <div class="record-main">
          <div class="record-title">Dean's Merit Award</div>
          <div class="record-sub">UMT</div>
        </div>
      </li>
    </ul>

    <p class="cv-callout">
      For full academic history, mentorship details, technical skills, and references,
      <a href="{{ site.data.socials.cv_pdf | relative_url }}" target="_blank" rel="noopener">download the complete CV (PDF)</a>.
    </p>
  </div>
</section>
