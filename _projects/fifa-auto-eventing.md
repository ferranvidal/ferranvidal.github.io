---
layout: page
title: Detecting passes and shots
description: An algorithm FIFA used to find detect events from player and ball positions.
period: July 2019 – June 2023
board_order: 60
img:
permalink: /projects/fifa-auto-eventing/
importance: 3
featured: true
board: "Detecting passes and shots"
summary: "I wrote a decision-tree algorithm to find passes, shots, and set pieces from player and ball positions."
results:
  - ">90% detection for basic events"
  - "Used at 2022 World Cup"
capability: "Data science & modeling"
role: "Designed the algorithm solo and deployed it with one colleague"
---

<link rel="stylesheet" href="{{ '/assets/css/ferran.css' | relative_url }}?v={{ site.time | date: '%s' }}">

<div class="fv-page">
  <p class="fv-lede">I wrote a decision-tree algorithm to find passes, shots, and set pieces from player and ball positions. </p>
  <p class="fv-project-period">{{ page.period }}</p>
  <p class="fv-project-role"><span>Role</span> {{ page.role }}</p>

  <div class="fv-metric-row">
    <div><strong>450+</strong><span>professional matches</span></div>
    <div><strong>&gt;90%</strong><span>detection for most event types</span></div>
    <div><strong>&gt;95%</strong><span>set-piece detection</span></div>
  </div>

  <h2>How it works</h2>
  <p>The algorithm uses player and ball positions to estimate who has the ball. It combines changes in possession with football rules to identify events.</p>

  <h2>How I tested it</h2>
  <p>I tuned thresholds for distance, speed, and direction. I checked detection rates separately by data provider, event type, and phase of play. I tested the algorithm on over 450 professional matches across different leagues and seasons. We deployed the algorithm for after-match auto-eventing at the 2022 World Cup, running inside FIFA's Data Hub.</p>

  <h2>What was the impact</h2>
  <p>This work sparked collaborations with data providers, league organizers and particular clubs. The ultimate consequence was that the top three tracking data providers launched their own internal auto-eventing verticals after we showed them it was not only feasible but preferrable. The published article earned the 2022 Paper of the Year award by ISEA.</p>

  <figure class="fv-figure">
    <img src="{{ '/assets/img/isea_infographic.jpg' | relative_url }}" alt="ISEA infographic summarizing the automatic event detection research">
    <figcaption>ISEA infographic summarizing the Paper of the Year research.</figcaption>
  </figure>

  <p><a class="fv-button" href="https://doi.org/10.1007/s12283-022-00381-6">Read the open-access paper</a></p>

{% include project_navigation.liquid %}

</div>
