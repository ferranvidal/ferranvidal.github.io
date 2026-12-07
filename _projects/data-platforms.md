---
layout: page
title: Collecting live skeletal tracking data for FIFA
description: Collecting live skeletal tracking data to assess latency.
period: 2021 – present
board_order: 40
img:
permalink: /projects/data-platforms/
importance: 5
featured: true
board: "Live data collection at FIFA events"
summary: "I built and still run the services that collect live skeletal tracking data used during FIFA technology certification events."
results:
  - "~10 MB/s peak load"
  - "99% of messages in <50 ms"
capability: "Data engineering"
role: "Built both services within TTY Analytics and run them during events"
---

<link rel="stylesheet" href="{{ '/assets/css/ferran.css' | relative_url }}?v={{ site.time | date: '%s' }}">

<div class="fv-page">
  <p class="fv-lede">I built and still run the services that collect live skeletal tracking data used during FIFA technology certification events.</p>
  <p class="fv-project-period">{{ page.period }}</p>
  <p class="fv-project-role"><span>Role</span> {{ page.role }}</p>

  <div class="fv-metric-row">
    <div><strong>~100 MB/s</strong><span>peak data rate</span></div>
    <div><strong>~50 ms</strong><span>or less for 99% of messages</span></div>
    <div><strong>10+ providers</strong><span>across 8 FIFA events and 6 years</span></div>
  </div>

  <h2>First service (2021–2023)</h2>
  <p>We used RabbitMQ on Google Cloud to collect feeds from various player tracking technologies and ball sensors and assess their latency. It was instrumental during <a href="{{ '/projects/saot-technology-validation/' | relative_url }}">FIFA's offside tests</a> to ensure the data providers were able to deliver high-quality data within a few seconds.</p>

  <h2>Current service (2024–present)</h2>
  <p>We switched to gRPC to future-proof the infrastructure. The service collects data and evaluates the end-to-end latency during FIFA certification events.</p>

{% include project_navigation.liquid %}

</div>
