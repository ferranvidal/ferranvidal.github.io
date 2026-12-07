---
layout: page
title: Digitizing NFL playbooks
description: Training a computer vision model to extract routes from scanned NFL playbooks.
period: 2025 – 2026
board_order: 30
img:
permalink: /projects/playbook-digitization/
importance: 4
featured: true
board: "Digitizing NFL playbooks"
summary: "I turned scanned NFL playbooks into player route coordinates. I had no labeled scans to train on, so I generated my own examples."
results:
  - "Trained on synthetically-generated data"
  - "Over 80% route overlap on a small set of real scans"
capability: "Computer vision"
role: "Built the synthetic data pipeline, multi-GPU framework and ML model for a TTY Analytics client"
---

<link rel="stylesheet" href="{{ '/assets/css/ferran.css' | relative_url }}?v={{ site.time | date: '%s' }}">

<div class="fv-page">
  <p class="fv-lede">I turned scanned NFL playbooks into player route coordinates. I had no labeled scans to train on, so I generated my own examples.</p>
  <p class="fv-project-period">{{ page.period }}</p>
  <p class="fv-project-role"><span>Role</span> {{ page.role }}</p>

  <div class="fv-metric-row">
    <div><strong>0</strong><span>real training labels</span></div>
    <div><strong>&gt;80%</strong><span>route overlap on a small set of real scans</span></div>
    <div><strong>Multi-GPU</strong><span>TensorFlow training</span></div>
  </div>

  <h2>Training</h2>
  <p>I trained a U-Net to segment foreground (routes) from background, and then developed a tracing algorithm to discriminate among routes. I put careful attention to design a loss function that enabled the detection of thin isolated routes as single connected components. </p>

  <h2>End-to-end development</h2>
  <p>Starting without examples, I designed the training set with adversarial techniques ensure a broad range of examples was considered variety of examples. The trained models were deployed on GCP with both online and batch serving, which was used internally to help inform the performance of the model in absence of annotated data.</p>

  <h2>Checking real scans</h2>
  <p>Football experts labeled routes on a small set of real scans. The model scored over 80% on intersection over union, which measures overlap between the predicted routes and the labels.</p>

{% include project_navigation.liquid %}

</div>
