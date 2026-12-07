---
layout: page
title: Sports Analytics Assistants
description: Chatbots that query NBA, MLB, and NCAA basketball data and chart the results.
period: 2025 – present
board_order: 20
img:
permalink: /projects/sports-analytics-assistants/
importance: 1
featured: true
board: "Sports chatbots"
summary: "I built chatbots that answer basketball and baseball questions from publicly available game records."
results:
  - "NBA, MLB, and NCAA basketball"
  - "100M+ records"
capability: "AI systems"
role: "Built the ETL pipeline and chat interface with one colleague"
---

<link rel="stylesheet" href="{{ '/assets/css/ferran.css' | relative_url }}?v={{ site.time | date: '%s' }}">
<script src="{{ '/assets/js/nba-shot-chart.js' | relative_url | bust_file_cache }}" defer></script>
<script src="{{ '/assets/js/mlb-charts.js' | relative_url | bust_file_cache }}" defer></script>

<div class="fv-page">
  <p class="fv-lede">I built chatbots that answer basketball and baseball questions from publicly available game records. For example, ask where an NBA player shoots from when trailing by at least 5 points in the 4th quarter. The chatbot looks up the shots and plots them on a court.</p>
  <p class="fv-project-period">{{ page.period }}</p>
  <p class="fv-project-role"><span>Role</span> {{ page.role }}</p>

  <div class="fv-metric-row">
    <div><strong>3</strong><span>chatbots</span></div>
    <div><strong>530K+</strong><span>games covered</span></div>
    <div><strong>100M+</strong><span>records</span></div>
  </div>

  <h2>From game data to answers</h2>
  <ol class="fv-flow" aria-label="Assistant architecture, from data ingestion to monitoring">
    <li><span class="fv-flow-step">Extract</span><strong>Prefect</strong><small>Fetches data from public sports APIs</small></li>
    <li><span class="fv-flow-step">Transform</span><strong>BigQuery</strong><small>Organizes raw data into tables</small></li>
    <li><span class="fv-flow-step">Load</span><strong>DuckDB</strong><small>Holds a read-only copy for queries</small></li>
    <li><span class="fv-flow-step">Query</span><strong>LangChain</strong><small>Turns questions into SQL queries, checks results and responds using natural language</small></li>
    <li><span class="fv-flow-step">Review</span><strong>Dashboard</strong><small>Shows query logs and user feedback</small></li>
  </ol>

  <h3>How the system works</h3>
  <p>Prefect flows pull open-source data daily, build cleaned tables in BigQuery, and sync a read-only DuckDB database for fast queries on a VM. The chat service runs in FastAPI on GCP.</p>

  <p>A LangGraph ReAct agent uses tools to generate SQL, validates its own query and answer, and generates deterministic charts from the retrieved data.</p>

  <p>Firebase Authentication protects the applications and Firestore stores durable conversation history. The structured request logs feed an analytics dashboard for full traceability on the prompt, model, query path and latency that produced it.
  </p>

  <h3>How we checked the answers</h3>
  <p>We collected a golden set of questions and answers and tested whether the chatbots applied the right filters and came to the correct conclusions.</p>

  <h2>Examples and data</h2>

  <details class="fv-collapsible">
  <summary><h3>NBA chatbot <span class="fv-summary-hint">shot chart</span></h3></summary>
  <p>About 70,000 games and 18 million play-by-play records from NBA data.</p>

  <section class="fv-chart-example" data-shot-chart data-source="{{ '/assets/data/jalen-brunson-2026-finals-shot-chart.csv' | relative_url }}">
    <div class="fv-chart-example__head">
      <div>
        <p class="fv-chart-kicker">Saved chart</p>
        <h3>Jalen Brunson · 2026 NBA Finals</h3>
        <p>Filter the shots by result, distance, or quarter.</p>
      </div>
      <div class="fv-chart-summary" aria-live="polite"></div>
    </div>
    <div class="fv-chart-controls" aria-label="Shot chart controls">
      <div class="fv-outcome-toggle" aria-label="Shot outcome">
        <button type="button" data-outcome="all" aria-pressed="true">All shots</button>
        <button type="button" data-outcome="made" aria-pressed="false">Made</button>
        <button type="button" data-outcome="missed" aria-pressed="false">Missed</button>
      </div>
      <div class="fv-zoom-controls" aria-label="Chart zoom">
        <button type="button" data-zoom-out aria-label="Zoom out">−</button>
        <button type="button" data-zoom-in aria-label="Zoom in">+</button>
        <button type="button" data-reset aria-label="Reset zoom and pan">↺</button>
      </div>
      <button type="button" class="fv-select-area" data-region aria-pressed="false">Select area</button>
    </div>
    <div class="fv-chart-workbench">
      <div class="fv-chart-court">
        <div class="fv-shot-chart-wrap"><svg class="fv-shot-chart" viewBox="-258 -70 516 400" role="img" aria-label="Jalen Brunson shot chart from the 2026 NBA Finals"></svg><div class="fv-shot-tooltip" data-shot-tooltip role="status" aria-live="polite" hidden></div></div>
        <p class="fv-chart-note">Hover or focus a mark for shot details. Drag to pan after zooming.</p>
      </div>
      <aside class="fv-filter-drawer" data-filter-drawer aria-label="Shot chart filters">
        <div class="fv-filter-drawer__head"><strong>Filters</strong><button type="button" data-filter-reset>Reset filters</button></div>
        <div class="fv-filter-grid">
          <label>Shot type <select data-shot-type><option value="">All types</option></select></label>
          <label>Quarter <select data-period><option value="">All quarters</option></select></label>
        </div>
        <fieldset class="fv-filter-group"><legend>Time remaining</legend><div class="fv-filter-pills" data-clock-presets></div><button type="button" class="fv-custom-range" data-clock-custom>Custom range…</button><div class="fv-range-group" data-clock-range hidden><div><span data-clock-min-label></span><span data-clock-max-label></span></div><div class="fv-double-range"><input type="range" data-clock-min min="0" max="12" step="0.25"><input type="range" data-clock-max min="0" max="12" step="0.25"></div></div></fieldset>
        <fieldset class="fv-filter-group"><legend>Shot distance</legend><div class="fv-range-group"><div><span data-distance-min-label></span><span data-distance-max-label></span></div><div class="fv-double-range"><input type="range" data-distance-min min="0" step="0.1"><input type="range" data-distance-max min="0" step="0.1"></div></div></fieldset>
      </aside>
    </div>
  </section>
  </details>

  <details class="fv-collapsible">
  <summary><h3>MLB chatbot <span class="fv-summary-hint">spray and pitch charts</span></h3></summary>
  <p>About 220,000 games since 1901. Data comes from MLB Stats and Baseball Savant.</p>

  <section class="fv-mlb-examples" aria-label="MLB assistant interactive examples">
    <div class="fv-mlb-example" data-mlb-chart="spray" data-source="{{ '/assets/data/shohei-ohtani-2026-through-august-spray-chart.csv' | relative_url }}">
      <div class="fv-chart-example__head"><div><p class="fv-chart-kicker">Saved chart</p><h3>Shohei Ohtani · 2026 spray chart</h3><p>Every mapped batted ball from the regular season through August 31.</p></div><div class="fv-chart-summary" data-mlb-summary aria-live="polite"></div></div>
      <div class="fv-mlb-metrics" data-mlb-metrics aria-live="polite"></div>
      <div class="fv-chart-controls" aria-label="Spray chart controls"><div class="fv-zoom-controls"><button type="button" data-zoom-out aria-label="Zoom out">−</button><button type="button" data-zoom-in aria-label="Zoom in">+</button><button type="button" data-reset aria-label="Reset zoom and pan">↺</button></div><button type="button" class="fv-select-area" data-region aria-pressed="false">Select area</button></div>
      <div class="fv-chart-workbench"><div class="fv-chart-court"><div class="fv-mlb-legend" data-mlb-legend aria-label="Spray chart legend"></div><div class="fv-mlb-chart-wrap"><svg class="fv-mlb-chart" viewBox="-20 -20 290 270" role="img" aria-label="Shohei Ohtani 2026 spray chart through August 31"></svg><div class="fv-shot-tooltip" data-mlb-tooltip role="status" aria-live="polite" hidden></div></div><p class="fv-chart-note">Hover or focus a mark for batted-ball details. Drag to pan after zooming.</p></div><aside class="fv-filter-drawer fv-mlb-filter-panel" aria-label="Spray chart filters"><div class="fv-filter-drawer__head"><strong>Filters</strong><button type="button" data-filter-reset>Reset filters</button></div><fieldset class="fv-filter-group"><legend>Exit velocity</legend><div class="fv-range-group"><div><span data-speed-min-label></span><span data-speed-max-label></span></div><div class="fv-double-range"><input type="range" data-speed-min step="0.1"><input type="range" data-speed-max step="0.1"></div></div></fieldset><fieldset class="fv-filter-group"><legend>Launch angle</legend><div class="fv-range-group"><div><span data-angle-min-label></span><span data-angle-max-label></span></div><div class="fv-double-range"><input type="range" data-angle-min step="1"><input type="range" data-angle-max step="1"></div></div></fieldset><fieldset class="fv-filter-group"><legend>Inning</legend><div class="fv-range-group"><div><span data-inning-min-label></span><span data-inning-max-label></span></div><div class="fv-double-range"><input type="range" data-inning-min step="1"><input type="range" data-inning-max step="1"></div></div></fieldset><div class="fv-filter-pills" data-pill-group="outs"></div><div class="fv-filter-pills" data-pill-group="balls"></div><div class="fv-filter-pills" data-pill-group="strikes"></div><div class="fv-filter-pills" data-pill-group="pitchHand"></div><fieldset class="fv-filter-group fv-base-filter"><legend>Runners on base</legend><div class="fv-base-selector" data-base-selector aria-label="Runners on base"><button type="button" data-base-filter="2nd" aria-label="Runner on second base" aria-pressed="false"></button><button type="button" data-base-filter="3rd" aria-label="Runner on third base" aria-pressed="false"></button><span class="fv-base-selector__home" aria-hidden="true"></span><button type="button" data-base-filter="1st" aria-label="Runner on first base" aria-pressed="false"></button></div></fieldset></aside></div>
    </div>

    <div class="fv-mlb-example" data-mlb-chart="pitch" data-source="{{ '/assets/data/shohei-ohtani-2026-through-august-pitch-chart.csv' | relative_url }}">
      <div class="fv-chart-example__head"><div><p class="fv-chart-kicker">Saved chart</p><h3>Shohei Ohtani · 2026 pitcher chart</h3><p>Every tracked pitch from the regular season through August 31.</p></div><div class="fv-chart-summary" data-mlb-summary aria-live="polite"></div></div>
      <div class="fv-mlb-metrics" data-mlb-metrics aria-live="polite"></div>
      <div class="fv-chart-controls" aria-label="Pitcher chart controls"><div class="fv-zoom-controls"><button type="button" data-zoom-out aria-label="Zoom out">−</button><button type="button" data-zoom-in aria-label="Zoom in">+</button><button type="button" data-reset aria-label="Reset zoom and pan">↺</button></div><button type="button" class="fv-select-area" data-region aria-pressed="false">Select area</button></div>
      <div class="fv-chart-workbench"><div class="fv-chart-court"><div class="fv-mlb-legend" data-mlb-legend aria-label="Pitch type legend"></div><div class="fv-mlb-chart-wrap fv-mlb-chart-wrap--pitch"><svg class="fv-mlb-chart" viewBox="-3.5 -0.5 7 6.7" role="img" aria-label="Shohei Ohtani 2026 pitch location chart through August 31"></svg><div class="fv-shot-tooltip" data-mlb-tooltip role="status" aria-live="polite" hidden></div></div><p class="fv-chart-note">Hover or focus a mark for pitch details. Drag to pan after zooming.</p></div><aside class="fv-filter-drawer fv-mlb-filter-panel" aria-label="Pitcher chart filters"><div class="fv-filter-drawer__head"><strong>Filters</strong><button type="button" data-filter-reset>Reset filters</button></div><div class="fv-filter-grid"><label>Result <select data-result-filter></select></label></div><fieldset class="fv-filter-group"><legend>Velocity</legend><div class="fv-range-group"><div><span data-speed-min-label></span><span data-speed-max-label></span></div><div class="fv-double-range"><input type="range" data-speed-min step="0.1"><input type="range" data-speed-max step="0.1"></div></div></fieldset><fieldset class="fv-filter-group"><legend>Spin rate</legend><div class="fv-range-group"><div><span data-spin-min-label></span><span data-spin-max-label></span></div><div class="fv-double-range"><input type="range" data-spin-min step="1"><input type="range" data-spin-max step="1"></div></div></fieldset><fieldset class="fv-filter-group"><legend>Inning</legend><div class="fv-range-group"><div><span data-inning-min-label></span><span data-inning-max-label></span></div><div class="fv-double-range"><input type="range" data-inning-min step="1"><input type="range" data-inning-max step="1"></div></div></fieldset><div class="fv-filter-pills" data-pill-group="outs"></div><div class="fv-filter-pills" data-pill-group="balls"></div><div class="fv-filter-pills" data-pill-group="strikes"></div><div class="fv-filter-pills" data-pill-group="batSide"></div><fieldset class="fv-filter-group fv-base-filter"><legend>Runners on base</legend><div class="fv-base-selector" data-base-selector aria-label="Runners on base"><button type="button" data-base-filter="2nd" aria-label="Runner on second base" aria-pressed="false"></button><button type="button" data-base-filter="3rd" aria-label="Runner on third base" aria-pressed="false"></button><span class="fv-base-selector__home" aria-hidden="true"></span><button type="button" data-base-filter="1st" aria-label="Runner on first base" aria-pressed="false"></button></div></fieldset></aside></div>
    </div>

  </section>
  </details>

  <details class="fv-collapsible">
  <summary><h3>NCAA basketball chatbot</h3></summary>
  <p>About 240,000 Division I games and 30 million play-by-play records from the College Basketball Data API.</p>
  </details>

{% include project_navigation.liquid %}

</div>
