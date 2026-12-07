---
layout: page
title: Pose estimation and LLM harnesses at EyeCues
description: Estimating 3D joint movement from phone video and testing AI feedback on exercises.
period: August 2026 – present
board_order: 10
permalink: /projects/eyecues/
importance: 0
featured: true
board: "Pose estimation and LLM harnesses at EyeCues"
summary: "I built human pose estimation pipelines and fitness exercise evaluation tools as parts of an AI tool that understands how an athlete moves."
results:
  - "AI fitness tool development"
role: "Data science, machine learning, and AI engineering for a TTY Analytics client"
---

<link rel="stylesheet" href="{{ '/assets/css/ferran.css' | relative_url }}?v={{ site.time | date: '%s' }}">

<div class="fv-page">
  <p class="fv-lede">I built human pose estimation pipelines and fitness exercise evaluation tools as parts of an AI tool that understands how an athlete moves. This consulting work is done as core development for the pre-seed startup EyeCues.</p>
  <p class="fv-project-period">{{ page.period }}</p>
  <p class="fv-project-role"><span>Role</span> {{ page.role }}</p>

  <h2>Cloud and phone</h2>
  <p>I built a human pose estimation pipeline that estimates 3D joint positions from a single phone camera. A high-fidelity version runs on Google Cloud and a smaller version  runs on the phone in real time.</p>

  <h2>Labeled training videos</h2>
  <p>I used the Wan video model to make clips from known 3D joint positions. These vidoes can be used to generate training data on experts assessing how well an athlete performs an exercise.</p>

  <h2>Testing exercise feedback</h2>
  <p>I built a framework that gives each Gemini model joint positions and angles during an fitness exercise. It scores how well the models spot common mistakes and faults.</p>

{% include project_navigation.liquid %}

</div>
