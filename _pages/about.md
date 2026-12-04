---
permalink: /
title: ""
layout: academic-home
excerpt: "Yuer Gao — robotics, perception and autonomy, with a focus on underwater robotics."
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

{% assign media_paths = site.static_files | map: "path" %}
<main class="academic-home" id="main-content">
<header class="intro" id="about">
  <div>
    <h1>Yuer Gao</h1>
    <p class="subtitle">Underwater Robotics, Perception and Autonomy</p>
    <p class="affiliation">Ph.D. Candidate, HKUST (Guangzhou)<br>Visiting HKUST, Hong Kong</p>
    <p class="tagline">I study how underwater robots can move, sense and inspect while preserving the quality of what they observe.</p>
    <p class="intro-practice">My work spans robotic system integration, sensing and control, and physical experiments.</p>
    <div class="links"><a href="mailto:yuergao299@gmail.com">Email</a> <a href="https://scholar.google.com/citations?user=PwHsHYgAAAAJ">Google Scholar</a> <a href="https://github.com/Insomnia813">GitHub</a> <a href="{{ '/CV.pdf' | relative_url }}">CV</a> <a href="https://orcid.org/0000-0001-8004-123X">ORCID</a> <a href="https://www.linkedin.com/in/yuer-gao-a91938431">LinkedIn</a> <a href="https://www.researchgate.net/profile/Yuer-Gao">ResearchGate</a></div>
    <p class="availability">Open to postdoctoral and industry research positions from 2027.</p>
  </div>
  <img class="portrait" src="{{ '/images/home-profile.jpg' | relative_url }}" alt="Portrait of Yuer Gao">
</header>

<section id="research">
  <h2>Research Vision</h2>
  <div class="research-copy">
    <p class="question">Perceiving through action.</p>
    <p>I build and study robots that perceive and act in challenging physical environments, with underwater robotics as my primary domain.</p>
    <p>A central premise of my research is that a robot's actions shape the conditions under which it observes the world. Underwater, a robot's own thrusters can induce flow, resuspend sediment, and disturb the scene, compromising the very information it seeks to capture. I therefore investigate how robots can preserve scene integrity and improve information quality at the point of acquisition, rather than relying solely on post-hoc correction.</p>
    <p>Building on this perspective, my current research examines how robots can tell not only whether they have observed something accurately, but whether they have observed the right thing.</p>
    <p>My long-term goal is to understand how robots can perceive through action, preserve reliable physical information, and feed it back into embodied intelligence.</p>
  </div>
</section>

<section id="selected-work">
  <h2>Selected Publications</h2>
  <article class="work-row">
    <img src="{{ '/images/home-coral.jpg' | relative_url }}" alt="Poster preview for the coral inspection research" loading="lazy">
    <div>
      <p class="pub-meta">Ocean Engineering · 2026</p>
      <h3>Operator-guided ROV inspection via multi-view 3D anchoring</h3>
      <p>Turns operator-referred coral targets into executable close-range inspection tasks using multi-view spatial anchoring.</p>
      <a href="https://doi.org/10.1016/j.oceaneng.2026.127297">Paper / DOI</a> <a href="#oe">Citation</a>
    </div>
  </article>
  <article class="work-row">
    <img src="{{ '/images/home-perception.jpg' | relative_url }}" alt="Diagram of the underwater perception pipeline" loading="lazy">
    <div>
      <p class="pub-meta">IEEE Robotics and Automation Letters · 2026</p>
      <h3>Real-time underwater pose estimation</h3>
      <p>Tightly couples vision and optical tracking, achieving 5.65 mm position RMSE at 62 FPS in a controlled underwater testbed.</p>
      <a href="https://doi.org/10.1109/LRA.2025.3641116">Paper / DOI</a> <a href="#ral">Citation</a>
    </div>
  </article>
  <article class="work-row">
    <img src="{{ '/images/home-disturbance.jpg' | relative_url }}" alt="Visualization from the disturbance-aware underwater inspection study" loading="lazy">
    <div>
      <p class="pub-meta">2026 preprint · Manuscript in revision</p>
      <h3>Acquisition-aware control allocation for close-range visual inspection</h3>
      <p>Accounts for thruster-induced disturbance during image acquisition to support underwater reconstruction.</p>
      <a href="https://arxiv.org/abs/2607.07139">Earlier preprint</a> <a href="#tase">Manuscript details</a>
    </div>
    <details class="research-demo">
      <summary>Play underwater reconstruction demo</summary>
      <img src="{{ '/images/11.gif' | relative_url }}" alt="Disturbance-aware underwater reconstruction experiment" width="568" height="320" loading="lazy">
      <a href="{{ '/images/11.gif' | relative_url }}">Open original GIF</a>
    </details>
  </article>
  <p class="section-link"><a href="#publications">Full publication list</a></p>
</section>

<section id="systems">
  <h2>Research Projects</h2>
  <p>My research is grounded in physical robotic systems. I work across hardware integration, sensor interfacing, control software, experimental design, and underwater testing, connecting algorithm development with real measurements.</p>
  <div class="platform-list">
    <article class="platform-entry platform-feature">
      <h3>Eight-thruster underwater ROV</h3>
      <p>Integration of an over-actuated remotely operated vehicle with inertial sensing, depth sensing, and onboard imaging; control allocation, depth control, and controlled underwater experiments.</p>
      <p class="system-note">Related research: <a href="#tase">Acquisition-aware control allocation</a>.</p>
      <div class="evidence-grid">
      {% if media_paths contains "/images/rov-mechanical-architecture.png" %}
      <figure class="evidence-figure"><a href="{{ '/images/rov-mechanical-architecture.png' | relative_url }}"><img src="{{ '/images/rov-mechanical-architecture.png' | relative_url }}" alt="Exploded view showing thrusters, sealed housing, battery and control board" loading="lazy"></a><figcaption>Mechanical architecture and thruster arrangement.</figcaption></figure>
      {% endif %}
      {% if media_paths contains "/images/rov-electronic-architecture.png" %}
      <figure class="evidence-figure"><a href="{{ '/images/rov-electronic-architecture.png' | relative_url }}"><img src="{{ '/images/rov-electronic-architecture.png' | relative_url }}" alt="Electronic architecture showing power distribution, MCU, sensors and communications" loading="lazy"></a><figcaption>Electronics, sensing, actuation and communication architecture.</figcaption></figure>
      {% endif %}
      {% if media_paths contains "/images/aquatic-platform-testing.png" %}
      <figure class="evidence-figure"><a href="{{ '/images/aquatic-platform-testing.png' | relative_url }}"><img src="{{ '/images/aquatic-platform-testing.png' | relative_url }}" alt="Hands-on operation of a robotic platform in a water tank" loading="lazy"></a><figcaption>Hands-on aquatic platform testing.</figcaption></figure>
      {% endif %}
      </div>
    </article>
    <article class="platform-entry">
      {% if media_paths contains "/images/isaac-sim-workspace.png" %}
      <a href="{{ '/images/isaac-sim-workspace.png' | relative_url }}"><img class="project-image" src="{{ '/images/isaac-sim-workspace.png' | relative_url }}" alt="Isaac Sim workspace with underwater robot and coral scene" loading="lazy"></a>
      {% else %}
      <img class="project-image" src="{{ '/images/home-sim.jpg' | relative_url }}" alt="Ocean Isaac Sim underwater simulation environment" loading="lazy">
      {% endif %}
      <div><h3>Ocean Isaac Sim and real-to-sim experiments</h3><p>Simulation environments for underwater perception and autonomy, with real-to-sim evaluation of visual conditions and robotic behavior.</p><p class="system-note">Connecting physical experiments with repeatable simulation.</p></div>
    </article>
    <article class="platform-entry">
      <img class="project-image" src="{{ '/images/home-coralvlm.jpg' | relative_url }}" alt="CoralVLM benchmark pipeline" loading="lazy">
      <h3>Task-oriented visual reasoning</h3>
      <p>Investigating how visual understanding can support actionable underwater inspection.</p>
    </article>
    <article class="platform-entry">
      <h3>Underwater vision and optical-tracking testbed</h3>
      <p>Experimental integration of camera observations and external optical tracking for real-time pose estimation, with quantitative evaluation in a controlled underwater testbed.</p>
      <p class="system-note">Related research: <a href="#ral">IEEE RA-L</a> and <a href="#muloc">CASE</a>.</p>
      <details class="research-demo">
        <summary>Play underwater localization demo</summary>
        <img src="{{ '/images/33.gif' | relative_url }}" alt="Underwater visual localization experiment" width="426" height="240" loading="lazy">
        <a href="{{ '/images/33.gif' | relative_url }}">Open original GIF</a>
      </details>
    </article>
    <article class="platform-entry">
      <h3>ROV ground station and shared autonomy</h3>
      <p>Integration of operator interaction, visual perception, spatial target anchoring, and closed-loop robotic inspection in a physical experimental workflow.</p>
      <p class="system-note">Related research: <a href="#oe">Ocean Engineering</a>.</p>
      {% if media_paths contains "/images/rov-ground-station-public.png" %}
      <figure class="evidence-figure"><a href="{{ '/images/rov-ground-station-public.png' | relative_url }}"><img src="{{ '/images/rov-ground-station-public.png' | relative_url }}" alt="Ground station interface displaying depth, attitude, yaw rate and live video" loading="lazy"></a><figcaption>Real-time telemetry, live imaging and experiment logging.</figcaption></figure>
      {% endif %}
    </article>
  </div>
</section>

<section id="news">
  <h2>News</h2>
  <ul class="news">
    <li><time datetime="2026-11">Nov 2026</time><span>Revised manuscript submitted to IEEE Journal of Oceanic Engineering.</span></li>
    <li><time datetime="2026-09">Sep 2026</time><span>Our work on multi-view 3D anchoring appeared in the September issue of <a href="https://doi.org/10.1016/j.oceaneng.2026.127297">Ocean Engineering</a>.</span></li>
    <li><time datetime="2026-08">Aug 2026</time><span>Began a visiting research period at HKUST, Hong Kong.</span></li>
    <li><time datetime="2026-06">Jun 2026</time><span>Presented our underwater pose estimation work at ICRA in Vienna.</span></li>
  </ul>
</section>

<section id="publications">
  <h2>Full Publication List</h2>
  <h3 class="group">First-author publications</h3>
  <article class="publication" id="oe">
  <h4>A Vision-Based Operator-Guided Framework for Close-Range ROV Inspection of Coral Colonies via Multi-View 3D Anchoring</h4>
  <p class="pub-meta"><strong>Yuer Gao</strong>, J. Luo, Y. Cai</p>
  <p class="pub-meta">Ocean Engineering, 365 (Part 3), 127297, 2026 · <a href="https://doi.org/10.1016/j.oceaneng.2026.127297">Paper / DOI</a></p>
</article>
  <article class="publication" id="ral">
  <h4>Real-Time Millimeter-Accurate Underwater Pose Estimation via Tightly-Coupled Fusion of Vision and Optical Tracking</h4>
  <p class="pub-meta"><strong>Yuer Gao</strong>, T. Xu, Y. Cai</p>
  <p class="pub-meta">IEEE Robotics and Automation Letters, 11(2), 1218–1225, 2026 · <a href="https://doi.org/10.1109/LRA.2025.3641116">Paper / DOI</a></p>
  <p class="result">In a controlled underwater testbed: 5.65 mm position RMSE at 62 FPS.</p>
</article>
  <article class="publication" id="muloc">
  <h4>MULoc: Robust Monocular Visual Localization for Underwater Robots via Multi-modal Feature Fusion</h4>
  <p class="pub-meta"><strong>Yuer Gao</strong>, Y. Cai</p>
  <p class="pub-meta">IEEE International Conference on Automation Science and Engineering (CASE), 2025, 2782–2789 · <a href="https://doi.org/10.1109/CASE58245.2025.11163891">Paper / DOI</a></p>
</article>
  <article class="publication" id="icarm">
  <h4>Minimum-Snap Trajectory Optimization for Underwater Manipulator</h4>
  <p class="pub-meta"><strong>Yuer Gao</strong>, T. Xu, Y. Cai</p>
  <p class="pub-meta">IEEE International Conference on Advanced Robotics and Mechatronics (ICARM), 2024 · <a href="https://doi.org/10.1109/ICARM62033.2024.10715837">Paper / DOI</a></p>
</article>
  <article class="publication" id="uvms">
  <h4>UVMS Task-Priority Planning Framework for Underwater Task Goal Classification Optimization</h4>
  <p class="pub-meta"><strong>Yu-er Gao</strong>, X. Zhang, Y. Su, J. Wang, Q. Yang, W. Bai, S. Yang</p>
  <p class="pub-meta">Frontiers in Neurorobotics, 2022 · <a href="https://doi.org/10.3389/fnbot.2022.982505">Paper / DOI</a></p>
</article>
  <h3 class="group">Submitted manuscripts and manuscripts under review</h3>
  <article class="publication" id="tase">
  <h4>Acquisition-Aware Control Allocation for Close-Range ROV Visual Inspection</h4>
  <p class="pub-meta"><strong>Yuer Gao</strong>, T. Xu, Q. Liu, Y. Cai</p>
  <p class="pub-meta">IEEE Transactions on Automation Science and Engineering · In revision · <a href="https://arxiv.org/abs/2607.07139">Earlier preprint (arXiv)</a></p>
  <p class="result">The July 2026 preprint reports a 67% reduction in target-region particle velocity compared with disturbance-unaware allocation, and a 98.5% reconstruction success rate across the evaluated trials (440 trials overall).</p>
</article>
  <article class="publication" id="joe">
  <h4>Bidirectionally Coupled Global–Local Path Planning for 3D Underwater Navigation in Ocean Currents</h4>
  <p class="pub-meta"><strong>Yuer Gao</strong>, Y. Cai</p>
  <p class="pub-meta">IEEE Journal of Oceanic Engineering · Revised manuscript under review</p>
</article>
  <article class="publication" id="coralplan">
  <h4>CoralPlan: Observation Skill Selection and Execution for Underwater Robotic Inspection</h4>
  <p class="pub-meta"><strong>Yuer Gao</strong>, Y. Zhao, Y. Cai</p>
  <p class="pub-meta">IEEE Robotics and Automation Letters · Under review</p>
</article>
  <article class="publication" id="tmech">
  <h4>A Building-Block Heterogeneous Continuum Robot with Task-Oriented Reconfiguration for Daily Assistance</h4>
  <p class="pub-meta"><strong>Yuer Gao</strong> (second author)</p>
  <p class="pub-meta">IEEE/ASME Transactions on Mechatronics (TMECH) · Regular paper · Submitted, 2026</p>
</article>
  <h3 class="group">Co-authored publications</h3>
  <article class="publication" id="gripper">
  <h4>Autonomous Magnetically Reconfigurable Soft Gripping System for Adaptive Manipulation in Smart Manufacturing</h4>
  <p class="pub-meta">Q. Liu, T. Xu, F. Zhan, <strong>Y. Gao</strong>, J. Wang, Z. Liao, Y. Cai</p>
  <p class="pub-meta">Computers &amp; Industrial Engineering, 2026 · <a href="https://doi.org/10.1016/j.cie.2026.112083">Paper / DOI</a></p>
</article>
  <article class="publication" id="dt">
  <h4>An Augmented Reality-Enabled Digital Twin System for Reconfigurable Soft Robots: Visualization, Simulation and Interaction</h4>
  <p class="pub-meta">Z. Liao, W. Wei, L. Zhang, <strong>Y. Gao</strong>, Y. Cai</p>
  <p class="pub-meta">Computers in Industry, 2025 · <a href="https://doi.org/10.1016/j.compind.2025.104285">Paper / DOI</a></p>
</article>
  <article class="publication" id="faim">
  <h4>AI-Based Structural Feature Recognition for Robotic Grasping of Additive Manufacturing Parts</h4>
  <p class="pub-meta">T. Xu, <strong>Y. Gao</strong>, Y. Cai</p>
  <p class="pub-meta">International Conference on Flexible Automation and Intelligent Manufacturing (FAIM), 2024 · <a href="https://doi.org/10.1007/978-3-031-74485-3_32">Paper / DOI</a></p>
</article>
  <p class="section-link"><a href="https://scholar.google.com/citations?user=PwHsHYgAAAAJ">All publications on Google Scholar</a></p>
</section>

<section id="mentoring">
  <h2>Student Mentoring</h2>
  <p>I mentor postgraduate students and support student teams in robotics research and technical competitions.</p>
  <div class="two-col mentoring-grid">
    {% if media_paths contains "/images/student-team.jpg" %}
    <figure class="evidence-figure"><a href="{{ '/images/student-team.jpg' | relative_url }}"><img src="{{ '/images/student-team.jpg' | relative_url }}" alt="Student team group photograph" loading="lazy"></a><figcaption>Student team activities and competition mentoring.</figcaption></figure>
    {% endif %}
    <div class="mentoring-topics">
      <div>
        <h3>Research mentoring</h3>
        <ul class="service-list">
          <li>One MPhil student</li>
          <li>Two MSc students</li>
        </ul>
      </div>
      <div>
        <h3>Competition mentoring</h3>
        <ul class="service-list">
          <li>Maker competition</li>
          <li>MPhil selection competition</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<section id="academic-service">
  <h2>Academic Service</h2>
  <div class="two-col">
    <div><h3>Journal Reviewer</h3><ul class="service-list">
      <li>International Journal of Computer Vision (IJCV)</li>
      <li>IEEE Transactions on Automation Science and Engineering (T-ASE)</li>
      <li>IEEE Robotics and Automation Letters (RA-L)</li>
      <li>Ocean Engineering (OE)</li>
    </ul></div>
    <div><h3>Conference Reviewer</h3><ul class="service-list">
      <li>Robotics: Science and Systems (RSS 2027) — Invited Reviewer</li>
      <li>IEEE International Conference on Robotics and Automation (ICRA)</li>
      <li>IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)</li>
    </ul></div>
  </div>
</section>

<section id="experience">
  <h2>Education &amp; Recognition</h2>
  <div class="two-col">
    <div><h3>Education</h3>
      <p><strong>Ph.D. in Smart Manufacturing</strong><br>HKUST (Guangzhou), 2023–2027 (expected)<br><span class="meta">Research: underwater robotic perception and autonomy.</span></p>
      <div class="degree-path">
        <h4>Xi'an University of Technology · 2017–2023</h4>
        <p class="system-note">Integrated bachelor's-to-master's pathway</p>
        <p><strong>Master's Degree in Control Science and Engineering</strong><br>2021–2023<br><span class="meta">Research-based program (academic degree).</span></p>
        <p><strong>Bachelor of Engineering in Automation</strong><br>2017–2021</p>
      </div>
    </div>
    <div><h3>Selected Recognition</h3>
      <p>National Scholarship · 2022</p>
      <p>China Robotics &amp; AI Competition · First Prize, 2022</p>
      <p>Model Mark Competition · Third Prize, Team Leader, 2024</p>
    </div>
  </div>
</section>

<section id="beyond-research">
  <h2>Beyond Research</h2>
  <p>I enjoy photography, tennis, travel, museums, and exploring the ocean. I am interested in how intelligent systems can help us understand and protect the natural world.</p>
</section>

<section id="contact">
  <h2>Contact</h2>
  <p>I welcome conversations about research collaborations, postdoctoral opportunities, and industry research positions.</p>
  <p><a href="mailto:yuergao299@gmail.com">yuergao299@gmail.com</a></p>
  <p class="links"><a href="{{ '/CV.pdf' | relative_url }}">CV</a> <a href="https://scholar.google.com/citations?user=PwHsHYgAAAAJ">Google Scholar</a> <a href="https://github.com/Insomnia813">GitHub</a> <a href="https://www.linkedin.com/in/yuer-gao-a91938431">LinkedIn</a></p>
</section>
<footer class="foot">© {{ site.time | date: '%Y' }} Yuer Gao</footer>
</main>
