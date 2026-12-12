---
layout: page
permalink: /schedule/
title: Schedule
nav: true
nav_order: 5
---

# Workshop Schedule

**Saturday, December 12, 2026**<br>
Room C105–C106, Georgia World Congress Center<br>
All times are in Atlanta local time (EST).

<ol class="workshop-schedule" role="list">
  <li>
    <span class="schedule-time">09:15–09:30</span>
    <strong>Opening Remarks</strong>
  </li>
  <li>
    <span class="schedule-time">09:30–10:00</span>
    <div><strong>Invited Talk 1</strong><br>Ali Hatamizadeh, NVIDIA</div>
  </li>
  <li>
    <span class="schedule-time">10:00–10:30</span>
    <div><strong>Invited Talk 2</strong><br>Joungbin An, UT Austin</div>
  </li>
  <li>
    <span class="schedule-time">10:30–11:30</span>
    <div><strong>Poster Session 1</strong><br>Hall C1, on the poster boards A602–A613 and A702–A713.</div>
  </li>
  <li>
    <span class="schedule-time">11:30–12:00</span>
    <div><strong>Invited Talk 3</strong><br>Dan Fu, UCSD & Together AI</div>
  </li>
  <li class="schedule-break">
    <span class="schedule-time">12:00–13:30</span>
    <strong>Lunch Break and Poster Setup</strong>
  </li>
  <li>
    <span class="schedule-time">13:30–14:00</span>
    <div><strong>Invited Talk 4</strong><br>Xi Ye, University of Alberta</div>
  </li>
  <li>
    <span class="schedule-time">14:00–14:30</span>
    <div>
      <strong>Panel Discussion</strong>
      <div><strong><em>What are the open challenges of long-context foundation models in agentic tasks?</em></strong></div>
      <p>Panelists</p>
      <ul class="schedule-details">
        <li>Jiayuan Mao (UPenn &amp; Amazon FAR)</li>
        <li>Ali Hatamizadeh (NVIDIA)</li>
        <li>Bhuwan Dhingra (Duke University)</li>
        <li>Zhijian Liu (UCSD &amp; Inco AI)</li>
      </ul>
    </div>
  </li>
  <li>
    <span class="schedule-time">14:30–15:30</span>
    <div><strong>Poster Session 2</strong><br>Hall C1, on the poster boards A602–A613 and A702–A713.</div>
  </li>
  <li class="schedule-break">
    <span class="schedule-time">15:30–15:35</span>
    <strong>Coffee Break and Oral Presentation Setup</strong>
  </li>
  <li>
    <span class="schedule-time">15:35–16:50</span>
    <div>
      <strong>Oral Session of Contributed Talks</strong>
      <p>Five talks highlighting interdisciplinary applications (10 + 5 minutes each).</p>
      <ul class="schedule-details">
        <li><em>LensVLM: Selective Context Expansion for Compressed Visual Representation of Text</em></li>
        <li><em>Can We Answer More with Less Context? Harness Engineering for Agentic RAG with Recursive Language Models</em></li>
        <li><em>SketchSSM: Write to the Full State, Read from a Compact Sketch</em></li>
        <li><em>Agent Online Learning Beyond Memory</em></li>
        <li><em>LDIS: Efficient Long-Context Training Data Synthesis via Interleaved Study</em></li>
      </ul>
    </div>
  </li>
  <li>
    <span class="schedule-time">16:50–17:00</span>
    <strong>Best Paper Award &amp; Closing Remarks</strong>
  </li>
</ol>

<style>
.workshop-schedule {
  max-width: 52rem;
  margin: 1.5rem 0 2rem;
  padding: 0;
  list-style: none;
  border: 1px solid var(--global-divider-color);
  border-radius: 0.75rem;
  overflow: hidden;
  background: var(--global-card-bg-color);
}

.workshop-schedule > li {
  display: grid;
  grid-template-columns: 7.5rem minmax(0, 1fr);
  gap: 0.75rem;
  padding: 0.85rem 1rem;
}

.workshop-schedule > li + li {
  border-top: 1px solid var(--global-divider-color);
}

.workshop-schedule > .schedule-break {
  background: var(--global-code-bg-color);
}

.schedule-time {
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.workshop-schedule p {
  margin: 0.25rem 0 0.5rem;
}

.schedule-details {
  padding-left: 1.25rem;
  margin: 0;
}

.schedule-details li + li {
  margin-top: 0.35rem;
}

@media (max-width: 575px) {
  .workshop-schedule > li {
    grid-template-columns: minmax(0, 1fr);
    gap: 0.25rem;
  }
}
</style>
