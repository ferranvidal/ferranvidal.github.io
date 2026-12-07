---
layout: page
title: Validating FIFA’s offside technology
description: I diagnosed systematic issues in the skeletal tracking data and the sensor data from the connected ball, and validated how the technology held up during matches.
period: January 2021 – June 2022
board_order: 50
img:
permalink: /projects/saot-technology-validation/
importance: 2
featured: true
board: "FIFA offside tests"
summary: "I diagnosed fundamental issues in the skeletal tracking data and the sensor data from the connected ball, and validated how the technology held up during matches."
results:
  - "80+ matches and test sessions"
  - "Unveiled at the 2022 World Cup"
capability: "Data validation"
role: "External data validator as a research scientist at the MIT Sports Lab"
---

<link rel="stylesheet" href="{{ '/assets/css/ferran.css' | relative_url }}?v={{ site.time | date: '%s' }}">

<div class="fv-page">
  <p class="fv-lede">I diagnosed systematic issues in the skeletal tracking data and the sensor data from the connected ball. I validated that both technologies were properly synced and that the instant where the ball was kicked was identified as such during matches.</p>
  <p class="fv-project-period">{{ page.period }}</p>
  <p class="fv-project-role"><span>Role</span> {{ page.role }}</p>

  <div class="fv-metric-row">
    <div><strong>80+</strong><span>matches and test sessions over 18 months.</span></div>
    <div><strong>2022</strong><span>unveiled at the FIFA World Cup</span></div>
  </div>

  <h2>What I checked</h2>
  <p>I used our <a href="{{ '/projects/data-platforms/' | relative_url }}">live tracking service</a> to collect both feeds. I identified the systematic issues present on both feeds for different latencies, and communicated the findings back to the technology providers to assist their internal development. The results helped FIFA decide that the technology was ready to be introduced to the footballing world at the 2022 World Cup in Qatar.</p>

  <div class="fv-video-embed">
    <iframe src="https://www.youtube.com/embed/rPCovGdxsVM" title="Semi-Automated Offside Technology" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
  </div>

  <p>Read the <a href="https://www.fifa.com/technical/media-releases/semi-automated-offside-technology-to-be-used-at-fifa-world-cup-2022-tm">FIFA announcement</a> and the <a href="https://www.technologyreview.com/2026/06/23/1138214/heads-in-the-game/">MIT Technology Review interview</a> covering the Sports Lab's work with FIFA.</p>

{% include project_navigation.liquid %}

</div>
