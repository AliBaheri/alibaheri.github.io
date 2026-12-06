---
layout: page
permalink: /research/
title: research
description: Physical AI that can be trusted &mdash; learned dynamics, safe decision-making, and calibrated uncertainty for aircraft, robots, and autonomous vehicles.
nav: true
nav_order: 1
---

<!-- Plain HTML on purpose: no Jekyll plugins required, so this builds on
     GitHub Pages with no extra setup.
     To add a paper to a theme, copy one list item inside that theme's
     papers list and edit the venue, title, link, and year.
     To reorder themes, move the whole block and renumber. -->

<style>
/* ---------- intro ---------- */
.rintro {
  font-size: 1.02rem; line-height: 1.68; margin-bottom: 1.8rem;
  padding-left: 1.1rem; border-left: 3px solid var(--global-theme-color);
}

/* ---------- overview cards ---------- */
.tgrid {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: .85rem; margin: 0 0 3.4rem;
}
a.tcard {
  display: block; padding: 1.1rem 1rem 1rem; border-radius: 10px;
  text-decoration: none !important; color: var(--global-text-color) !important;
  border: 1px solid color-mix(in srgb, var(--global-text-color) 14%, transparent);
  background: color-mix(in srgb, var(--global-theme-color) 3%, transparent);
  transition: transform .2s ease, box-shadow .2s ease, border-color .2s ease;
}
a.tcard:hover {
  transform: translateY(-3px);
  border-color: var(--global-theme-color);
  box-shadow: 0 8px 22px color-mix(in srgb, var(--global-theme-color) 22%, transparent);
}
a.tcard .ci { font-size: 1.45rem; color: var(--global-theme-color); line-height: 1; }
a.tcard .cn {
  font-size: .66rem; letter-spacing: .14em; font-weight: 700; margin-top: .7rem;
  color: color-mix(in srgb, var(--global-theme-color) 75%, var(--global-text-color));
}
a.tcard .ct { font-size: .94rem; font-weight: 600; line-height: 1.32; margin-top: .12rem; }
a.tcard .cc { font-size: .72rem; color: var(--global-text-color-light); margin-top: .5rem; }

/* ---------- theme sections ---------- */
.theme { position: relative; margin-bottom: 3.6rem; scroll-margin-top: 5rem; }
.theme .watermark {
  position: absolute; right: 0; top: -1.2rem;
  font-size: 5rem; font-weight: 800; line-height: 1;
  color: color-mix(in srgb, var(--global-theme-color) 10%, transparent);
  pointer-events: none; user-select: none; z-index: 0;
}
.theme .thead {
  display: flex; align-items: center; gap: .8rem;
  margin-bottom: .9rem; position: relative; z-index: 1;
}
.theme .ticon {
  flex: 0 0 auto; width: 2.7rem; height: 2.7rem; border-radius: 12px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.1rem; color: #fff;
  background: var(--global-theme-color);
  background: linear-gradient(135deg, var(--global-theme-color),
    color-mix(in srgb, var(--global-theme-color) 58%, #000));
  box-shadow: 0 3px 10px color-mix(in srgb, var(--global-theme-color) 34%, transparent);
}
.theme .ttitle { margin: 0; font-size: 1.28rem; line-height: 1.28; }
.theme .tsub {
  font-size: .75rem; text-transform: uppercase; letter-spacing: .07em;
  color: var(--global-theme-color); margin-top: .18rem;
}
.theme .tbody { font-size: .95rem; line-height: 1.68; margin-bottom: 1.15rem; position: relative; z-index: 1; }

/* ---------- paper lists ---------- */
.theme .papers { list-style: none; padding: 0; margin: 0; }
.theme .papers li {
  display: flex; align-items: baseline; gap: .7rem;
  padding: .44rem .5rem .44rem .55rem; border-radius: 4px;
  border-top: 1px solid color-mix(in srgb, var(--global-text-color) 11%, transparent);
  font-size: .88rem; transition: background .18s ease;
}
.theme .papers li:last-child {
  border-bottom: 1px solid color-mix(in srgb, var(--global-text-color) 11%, transparent);
}
.theme .papers li:hover { background: color-mix(in srgb, var(--global-theme-color) 8%, transparent); }
.theme .papers .pv {
  flex: 0 0 4.7rem; font-size: .71rem; font-weight: 700;
  color: var(--global-theme-color); text-transform: uppercase; letter-spacing: .03em;
}
.theme .papers .pt { flex: 1; }
.theme .papers .py { flex: 0 0 auto; font-size: .78rem; color: var(--global-text-color-light); }

/* ---------- funding ---------- */
.rfund { margin-top: 3.4rem; }
.rfund ul { list-style: none; padding: 0; }
.rfund li {
  padding: .52rem 0 .52rem .95rem; font-size: .9rem; margin-bottom: .45rem;
  border-left: 2px solid color-mix(in srgb, var(--global-theme-color) 42%, transparent);
}
.rfund .agency { font-weight: 600; color: var(--global-theme-color); }
.rfund .role { font-size: .78rem; color: var(--global-text-color-light); }

@media (max-width: 576px) {
  .theme .watermark { font-size: 3.4rem; top: -.7rem; }
  .theme .papers li { flex-wrap: wrap; gap: .3rem .6rem; }
  .theme .papers .pv { flex: 0 0 auto; }
}
@media (prefers-reduced-motion: reduce) {
  a.tcard, a.tcard:hover, .theme .papers li { transition: none; transform: none; }
}

/* ---------- live demos ---------- */
/* the site colours every div and span; inside a panel they follow the panel instead */
.demo :where(div, span, p, em, strong) { color: inherit; }
.demo {
  --dm-bg: #180d1b;
  --dm-acc: color-mix(in srgb, var(--global-theme-color) 70%, #fff);
  --dm-t1: #f3eef4;
  --dm-t2: color-mix(in srgb, var(--dm-t1) 70%, var(--dm-bg));
  --dm-line: rgba(255, 255, 255, .08);
  position: relative; margin: 1.6rem auto 1.7rem; max-width: 700px;
  border-radius: 16px; overflow: hidden;
  background: var(--dm-bg); color: var(--dm-t1);
  box-shadow: 0 0 0 1px color-mix(in srgb, var(--global-theme-color) 34%, transparent),
    0 18px 40px -18px color-mix(in srgb, var(--global-theme-color) 60%, transparent);
}
html[data-theme='dark'] .demo {
  --dm-bg: #0d1a1f;
  --dm-acc: var(--global-theme-color);
  --dm-t1: #e8eef0;
  box-shadow: 0 0 0 1px color-mix(in srgb, var(--global-theme-color) 40%, transparent),
    0 18px 40px -18px rgba(0, 0, 0, .7);
}
.demo-head {
  display: flex; align-items: center; justify-content: space-between; gap: .3rem .8rem; flex-wrap: wrap;
  padding: .6rem 1rem; border-bottom: 1px solid var(--dm-line);
  background: rgba(255, 255, 255, .03);
  font-size: .76rem; color: var(--dm-t2);
}
.demo-title { display: inline-flex; align-items: center; gap: .6rem; font-weight: 600; font-size: .84rem; color: var(--dm-t1); }
.demo-live {
  display: inline-flex; align-items: center; gap: .38rem; padding: .12rem .5rem .12rem .42rem; border-radius: 999px;
  font-size: .6rem; font-weight: 700; letter-spacing: .14em; text-transform: uppercase; color: var(--dm-acc);
  background: color-mix(in srgb, var(--dm-acc) 14%, transparent);
}
.demo-live i {
  width: 7px; height: 7px; border-radius: 50%; background: var(--dm-acc);
  box-shadow: 0 0 8px var(--dm-acc); animation: demo-pulse 1.8s ease-in-out infinite;
}
@keyframes demo-pulse { 0%, 100% { opacity: 1; transform: scale(1); } 50% { opacity: .3; transform: scale(.65); } }
.demo-hud { font-variant-numeric: tabular-nums; }
.demo-hud b { color: var(--dm-t1); font-weight: 600; }
.demo-hud .dm-ring {
  display: inline-block; width: 10px; height: 10px; margin-right: .35rem; vertical-align: -1px;
  border: 1.5px solid var(--dm-t1); border-radius: 50%;
}
.demo canvas { display: block; width: 100%; height: 280px; }
.demo-drag canvas { touch-action: pan-y; cursor: grab; }
.demo-foot {
  display: flex; align-items: center; justify-content: space-between; gap: .5rem .8rem; flex-wrap: wrap;
  padding: .6rem 1rem .7rem; border-top: 1px solid var(--dm-line);
  background: rgba(255, 255, 255, .03);
  font-size: .8rem; line-height: 1.45; color: var(--dm-t2);
}
.demo-btn {
  font: inherit; font-size: .75rem; font-weight: 600; padding: .32rem 1rem; border-radius: 999px; cursor: pointer;
  color: var(--dm-t1); background: color-mix(in srgb, var(--dm-acc) 22%, transparent);
  border: 1px solid color-mix(in srgb, var(--dm-acc) 70%, transparent);
  transition: background .15s ease, box-shadow .15s ease;
}
.demo-btn:hover, .demo-btn:focus-visible {
  background: color-mix(in srgb, var(--dm-acc) 38%, transparent);
  box-shadow: 0 0 14px color-mix(in srgb, var(--dm-acc) 55%, transparent); outline: none;
}
@media (max-width: 576px) { .demo canvas { height: 250px; } .demo-head, .demo-foot { padding-left: .8rem; padding-right: .8rem; } }
@media (prefers-reduced-motion: reduce) { .demo-live i { animation: none; } .demo-btn { transition: none; } }
/* ---------- concept figure (safe RL) ---------- */
.demo-tag {
  display: inline-flex; align-items: center; padding: .12rem .55rem; border-radius: 999px;
  font-size: .6rem; font-weight: 700; letter-spacing: .14em; text-transform: uppercase; color: var(--dm-acc);
  background: color-mix(in srgb, var(--dm-acc) 14%, transparent);
}
.demo-cite { font-variant-numeric: normal; }
.demo-fig .fig {
  --dm-warn: #e0911f;
  padding: .7rem .5rem .4rem;
  background: radial-gradient(ellipse 70% 60% at 50% 42%, color-mix(in srgb, var(--dm-acc) 13%, transparent), transparent 72%),
  radial-gradient(rgba(255, 255, 255, .075) 1px, transparent 1.3px) 11px 11px / 22px 22px;
}
.demo-fig svg { display: block; width: 100%; height: auto; font-family: inherit; overflow: visible; }
.demo-fig svg.ft2 { display: none; max-width: 370px; margin: 0 auto; }
@media (max-width: 620px) { .demo-fig svg.fw { display: none; } .demo-fig svg.ft2 { display: block; } }
.demo-fig .gc { stroke-width: 1.4; }
.demo-fig .gc.acc { fill: color-mix(in srgb, var(--dm-acc) 14%, var(--dm-bg)); stroke: var(--dm-acc); }
.demo-fig .gc.hum { fill: color-mix(in srgb, var(--dm-warn) 14%, var(--dm-bg)); stroke: var(--dm-warn); }
.demo-fig .gi { fill: none; stroke-width: 1.7; stroke-linecap: round; stroke-linejoin: round; }
.demo-fig .gi.acc { stroke: var(--dm-acc); }
.demo-fig .gi.hum { stroke: var(--dm-warn); }
.demo-fig .gi .gl { stroke-width: 1; opacity: .55; }
.demo-fig .gi.acc .gn { fill: var(--dm-acc); stroke: none; }
.demo-fig .gt { fill: var(--dm-t1); font-size: 15px; font-weight: 600; }
.demo-fig .gs { fill: var(--dm-t2); font-size: 12px; }
.demo-fig .gal { fill: var(--dm-t1); font-size: 12.5px; font-weight: 500; }
.demo-fig .gnote { fill: var(--dm-t2); font-size: 11.5px; font-style: italic; }
.demo-fig .gcap { fill: var(--dm-acc); font-size: 10px; font-weight: 700; letter-spacing: .14em; }
.demo-fig .gbr { fill: none; stroke: color-mix(in srgb, var(--dm-acc) 65%, transparent); stroke-width: 1.3; }
.demo-fig .ga { fill: none; stroke: color-mix(in srgb, var(--dm-t1) 72%, transparent); stroke-width: 1.6; stroke-linejoin: round; }
.demo-fig .gah { fill: color-mix(in srgb, var(--dm-t1) 72%, transparent); }
.demo .demo-foot a.demo-btn, .demo .demo-foot a.demo-btn:hover, .demo .demo-foot a.demo-btn:focus-visible { color: var(--dm-t1); text-decoration: none; display: inline-block; }
/* ---------- spotlight: Amazon Research Award explainer ---------- */
.spot :where(div, span, p, em, strong) { color: inherit; }
.spot {
  position: relative; margin: .6rem 0 2.6rem; padding: 1.55rem 1.55rem 1.35rem; border-radius: 18px;
  color: #e6f1f3; scroll-margin-top: 5rem; overflow: hidden;
  background: radial-gradient(ellipse 85% 55% at 50% 0%, #0d1d21, #05090c 72%);
  box-shadow: 0 0 0 1px rgba(141, 210, 215, .26), 0 24px 50px -24px rgba(4, 30, 38, .95);
}
.spot-top { display: flex; flex-wrap: wrap; align-items: center; gap: .45rem .8rem; }
.spot-tag {
  display: inline-flex; align-items: center; gap: .4rem; padding: .2rem .65rem; border-radius: 999px;
  font-size: .62rem; font-weight: 700; letter-spacing: .16em; text-transform: uppercase; color: #eda751;
  background: rgba(237, 167, 81, .12); border: 1px solid rgba(237, 167, 81, .45);
}
.spot-meta { font-size: .76rem; letter-spacing: .02em; color: #8fa9ae; }
.spot .spot-title {
  margin: .75rem 0 .5rem; padding: 0; border: 0; font-size: 1.6rem; font-weight: 700; line-height: 1.22;
  letter-spacing: -.005em; color: #f2f7f8;
}
.spot-lede { margin: 0 0 1.15rem; max-width: 46rem; font-size: .95rem; line-height: 1.58; color: #b4c6c9; }
.spot-media {
  position: relative; aspect-ratio: 16 / 9; border-radius: 12px; overflow: hidden; background: #05090c;
  box-shadow: 0 0 0 1px rgba(255, 255, 255, .07);
}
.spot-media video { display: block; width: 100%; height: 100%; background: #05090c; }
.spot-play {
  position: absolute; inset: 0; width: 100%; padding: 0; border: 0; cursor: pointer;
  background: linear-gradient(180deg, transparent 58%, rgba(2, 7, 9, .55));
}
.spot-cta {
  position: absolute; left: 7%; bottom: 9%; display: inline-flex; align-items: center; gap: .7rem;
  padding: .45rem 1.05rem .45rem .45rem; border-radius: 999px; font-size: .9rem; font-weight: 600; color: #fff;
  background: rgba(8, 20, 23, .72); box-shadow: 0 0 0 1px rgba(141, 210, 215, .55);
  transition: box-shadow .18s ease, background .18s ease;
}
.spot-cta i {
  display: inline-flex; align-items: center; justify-content: center; width: 2.3rem; height: 2.3rem; border-radius: 50%;
  font-size: .85rem; padding-left: .15rem; color: #05090c; background: #8dd2d7;
}
.spot-play:hover .spot-cta, .spot-play:focus-visible .spot-cta {
  background: rgba(12, 32, 36, .9); box-shadow: 0 0 0 1px #8dd2d7, 0 0 22px rgba(141, 210, 215, .55);
}
.spot-play:focus-visible { outline: none; }
.spot-short { display: none; }
.spot-media.playing .spot-play { display: none; }
.spot-ideas { display: grid; grid-template-columns: repeat(3, 1fr); gap: .8rem; margin-top: 1.15rem; }
.spot-idea {
  padding: .8rem .9rem .85rem; border-radius: 11px; background: rgba(255, 255, 255, .035);
  border: 1px solid rgba(141, 210, 215, .16);
}
.spot-idea i { font-size: .95rem; color: #8dd2d7; }
.spot-idea b { display: block; margin: .45rem 0 .28rem; font-size: .86rem; color: #eef6f7; }
.spot-idea span { display: block; font-size: .78rem; line-height: 1.48; color: #9fb4b8; }
.spot-foot { margin: 1.05rem 0 0; font-size: .84rem; color: #9fb4b8; }
.spot-foot b { color: #eef6f7; }
.rfund .fvid-link { font-size: .78rem; font-weight: 600; white-space: nowrap; }
@media (max-width: 640px) {
  .spot { padding: 1.1rem .85rem 1rem; border-radius: 14px; }
  .spot .spot-title { font-size: 1.28rem; }
  .spot-lede { font-size: .9rem; }
  .spot-ideas { grid-template-columns: 1fr; gap: .55rem; }
  .spot-idea { display: grid; grid-template-columns: 1.4rem 1fr; column-gap: .45rem; padding: .65rem .8rem .7rem; }
  .spot-idea i { grid-row: 1; align-self: center; }
  .spot-idea b { grid-row: 1; grid-column: 2; margin: 0; }
  .spot-idea span { grid-column: 1 / -1; margin-top: .3rem; }
  .spot-cta { left: 5%; bottom: 7%; font-size: .8rem; padding: .35rem .85rem .35rem .35rem; gap: .5rem; }
  .spot-cta i { width: 1.9rem; height: 1.9rem; font-size: .72rem; }
  .spot-long { display: none; }
  .spot-short { display: inline; }
}
@media (prefers-reduced-motion: reduce) { .spot-cta { transition: none; } }
/* ---------- spotlight: two explainers, one stage ---------- */
.spot-tabs { display: none; }
.spot-pane { scroll-margin-top: 5.6rem; }
.spot-pane + .spot-pane { margin-top: 1.7rem; padding-top: 1.6rem; border-top: 1px solid rgba(141, 210, 215, .2); }
.spot.js { display: grid; grid-template-columns: minmax(0, 1fr); }
.spot.js .spot-tabs { grid-row: 1; display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); grid-auto-rows: 1fr; gap: .7rem; margin-bottom: 1.2rem; }
.spot.js .spot-pane { grid-row: 2; grid-column: 1; min-width: 0; visibility: hidden; margin: 0; padding: 0; border: 0; }
.spot.js .spot-pane.on { visibility: visible; }
.spot.js .spot-tag { display: none; }
.spot.js .spot-ideas { grid-auto-rows: 1fr; }
.spot-tab {
  display: flex; align-items: center; gap: .75rem; min-width: 0; margin: 0; padding: .6rem .85rem .62rem .65rem; border-radius: 13px;
  -webkit-appearance: none; appearance: none; cursor: pointer; text-align: left; font: inherit; font-weight: 400; line-height: 1.25; color: #c3d2d5;
  background: rgba(255, 255, 255, .03); border: 1px solid rgba(141, 210, 215, .2);
  transition: background .18s ease, border-color .18s ease, box-shadow .18s ease;
}
.spot-tab:hover { background: rgba(255, 255, 255, .065); border-color: rgba(141, 210, 215, .5); }
.spot-tab.on {
  color: #f2f7f8; cursor: default; background: rgba(141, 210, 215, .09); border-color: rgba(141, 210, 215, .8);
  box-shadow: 0 0 0 1px rgba(141, 210, 215, .3), 0 0 24px -8px rgba(141, 210, 215, .55);
}
.spot-tab:focus:not(:focus-visible) { outline: none; }
.spot-tab:focus-visible { outline: 2px solid #8dd2d7; outline-offset: 2px; }
.spot-tab-ic {
  flex: 0 0 auto; display: inline-flex; align-items: center; justify-content: center; width: 2.15rem; height: 2.15rem; border-radius: 50%;
  font-size: .85rem; color: #8dd2d7; background: rgba(141, 210, 215, .11); transition: background .18s ease, color .18s ease;
}
.spot-tab.on .spot-tab-ic { color: #1d1409; background: radial-gradient(circle at 35% 30%, #f7c682, #e0911f); }
.spot-tab-tx { flex: 1 1 auto; min-width: 0; display: block; }
.spot-tab-h { display: flex; align-items: center; justify-content: space-between; gap: .7rem; }
.spot-tab-k { min-width: 0; font-size: .6rem; font-weight: 700; letter-spacing: .15em; text-transform: uppercase; color: #8fa9ae; }
.spot-tab.on .spot-tab-k { color: #eda751; }
.spot-tab-t { display: block; margin-top: .14rem; font-size: .9rem; font-weight: 600; text-wrap: balance; }
.spot-tab-d {
  flex: 0 0 auto; display: inline-flex; align-items: center; gap: .38rem;
  font-size: .74rem; font-weight: 500; line-height: 1; font-variant-numeric: tabular-nums; color: #a9bec2;
}
.spot-tab-d i { font-size: .52rem; color: #8dd2d7; }
.spot-more { margin: .5rem 0 0; font-size: .84rem; line-height: 1.4; }
.spot a.spot-next { display: inline-flex; align-items: center; gap: .5rem; font-weight: 600; color: #8dd2d7; text-decoration: none; }
.spot a.spot-next:hover, .spot a.spot-next:focus-visible { color: #c9f0f3; text-decoration: none; outline: none; }
.spot a.spot-next:hover span, .spot a.spot-next:focus-visible span { text-decoration: underline; }
.spot a.spot-next i { font-size: .68rem; transition: transform .18s ease; }
.spot a.spot-next:hover i { transform: translateX(3px); }
@media (max-width: 640px) {
  .spot.js .spot-tabs { grid-template-columns: minmax(0, 1fr); gap: .5rem; margin-bottom: 1rem; }
  .spot-tab { padding: .5rem .7rem .55rem .55rem; gap: .65rem; }
  .spot-tab-ic { width: 1.95rem; height: 1.95rem; font-size: .78rem; }
  .spot-tab-t { font-size: .86rem; }
  .spot-tab-d { font-size: .7rem; }
}
@media (prefers-reduced-motion: reduce) { .spot-tab, .spot-tab-ic, .spot a.spot-next i { transition: none; } .spot a.spot-next:hover i { transform: none; } }
</style>

<div class="spot" id="explainers" role="region" aria-label="Funded projects, explained on video">
<div class="spot-tabs" role="tablist" aria-label="Choose a project explainer">
<button type="button" class="spot-tab on" role="tab" id="spot-tab-amazon" aria-controls="amazon-award" aria-selected="true"><span class="spot-tab-ic"><i class="fas fa-award" aria-hidden="true"></i></span><span class="spot-tab-tx"><span class="spot-tab-h"><span class="spot-tab-k">Amazon Research Award</span><span class="spot-tab-d"><i class="fas fa-play" aria-hidden="true"></i>1:05</span></span><span class="spot-tab-t">Engineering trust into AI agent teams</span></span></button>
<button type="button" class="spot-tab" role="tab" id="spot-tab-nsa" aria-controls="nsa-project" aria-selected="false" tabindex="-1"><span class="spot-tab-ic"><i class="fas fa-shield-alt" aria-hidden="true"></i></span><span class="spot-tab-tx"><span class="spot-tab-h"><span class="spot-tab-k">National Security Agency</span><span class="spot-tab-d"><i class="fas fa-play" aria-hidden="true"></i>1:23</span></span><span class="spot-tab-t">Secure the symmetry of physical AI</span></span></button>
</div>
<div class="spot-pane on" id="amazon-award" role="tabpanel" aria-labelledby="spot-tab-amazon">
<div class="spot-top"><span class="spot-tag"><i class="fas fa-award" aria-hidden="true"></i>Amazon Research Award</span><span class="spot-meta">AWS Agentic AI program &middot; 2026</span></div>
<h2 class="spot-title" id="spot-title">Can a team of AI agents prove that an attacker did not choose its answer?</h2>
<p class="spot-lede">When AI agents decide together, one poisoned document or two hijacked agents can flip the team&rsquo;s answer on a close call, and a standard fault detector can miss them. This project engineers trust into agent teams, so that every answer ships with a certificate or the system fails safe.</p>
<div class="spot-media">
<video preload="none" playsinline poster="/assets/img/amazon-award-explainer.jpg" src="/assets/img/amazon-award-explainer.mp4" aria-label="One-minute explainer video: engineering trust into AI agent teams" onended="this.parentNode.classList.remove('playing')"></video>
<button type="button" class="spot-play" aria-label="Play the one-minute explainer video" onclick="var m=this.parentNode,v=m.querySelector('video');m.classList.add('playing');v.controls=true;v.play();v.focus()"><span class="spot-cta"><i class="fas fa-play" aria-hidden="true"></i><span class="spot-long">Watch the 1-minute explainer</span><span class="spot-short">Watch &middot; 1 min</span></span></button>
</div>
<div class="spot-ideas">
<div class="spot-idea"><i class="fas fa-check-double" aria-hidden="true"></i><b>Certify with a margin</b><span>Every answer comes with the number of hijacked agents it would take to change it. If that margin is too thin, the team abstains.</span></div>
<div class="spot-idea"><i class="fas fa-balance-scale" aria-hidden="true"></i><b>No single point of failure</b><span>Stronger agents earn more trust, but no two hold half of it, and no retrieved passage reaches half the team.</span></div>
<div class="spot-idea"><i class="fas fa-wave-square" aria-hidden="true"></i><b>Keep the team stable</b><span>A coupling-to-anchoring ratio, measured before deployment, predicts when the agents&rsquo; debate oscillates; damping restores stability.</span></div>
</div>
<p class="spot-foot">What we build: <b>SimplexCoord</b>, an open-source trust layer for agent teams on Amazon Bedrock.</p>
<p class="spot-more"><a class="spot-next" href="#nsa-project"><span>Next explainer: Secure the symmetry of physical AI</span><i class="fas fa-arrow-right" aria-hidden="true"></i></a></p>
</div>
<div class="spot-pane" id="nsa-project" role="tabpanel" aria-labelledby="spot-tab-nsa">
<div class="spot-top"><span class="spot-tag"><i class="fas fa-shield-alt" aria-hidden="true"></i>National Security Agency</span><span class="spot-meta">NCAE-C program &middot; 2026&ndash;2028</span></div>
<h2 class="spot-title" id="spot-title-nsa">Can we prove that physical AI can&rsquo;t be fooled by an edit hidden inside a turn?</h2>
<p class="spot-lede">Symmetry-aware networks give the same answer however an object is turned, so a turn is invisible to them. An&nbsp;attacker can hide a tiny edit in a big turn: a standard monitor has to allow the turn, the AI sees only the edit, and a car goes unseen or a grasp misses. We find that blind spot and close it.</p>
<div class="spot-media">
<video preload="none" playsinline poster="data:image/jpeg;base64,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AM8svvvvvvvvvvuss/8A/wD/AP8A/wD/AP8A/wDPPDDDDDBBDDDDAc88889vPHd9xjDHLDBDDDDPDf8A/wDv/wD/AP8AvL64733333333333333333330577Lf8A/wD/AP8A/wD7zwwwwwwQw/PPPPIPhzddZyg/4/Awyw1l/r3897g9omssf8blffffffffffffffffffffffffb3ut/wD/AP8A/wD+8sMMMMHzzzgIO7W6JYooN4P55rItZLar74Jpb7pbaobZ5X33333333333333333333333333307r/wD/AP8A/wDvLDDD884CCLo5+W+eCB2Dqq6+rWqWqqqSOW9y+a6OS2S1999999999999999999999999999999e3/wD/AP8A/vLD84CCdtZDjDjFyDzT/Pf/AP7snjvr7znbXnonznr3sccQQQQQQQQQQQQcccfffffffffffffffXt//wD/AP8A7+AgnfeQwwwwQwwx3/8A/wD/AP5vfffffffffbf/AHnEEEEEEEEEEEEEEEEEEEEEEHHH3333333333331r//AP8A/wAIJf3kMMs8EMMMf/8A/wD9+3vffffffffffeYQQQQQQQQTzzzz/wC+88888EEEEEEEHHX333333333327f/wD/AAh/fYx1pwgwww+/vx/sn/fffffffffeYQQQQQQT3/8A/wD/AP8A/wD/AP8A/wD/AP8A/wD/ADzwQQQQQUdffffffffffb9//wAJ32kNcMUZqrNfpZ/6Yb3333333333kEEEEEU//wD/AP8A/wD/AP8APPPPPP8A/wD/AP8A/wD/AM8kEEEEHX3333333332/f8AH99DDDSmCqWHaWO3+S+K99999999pBBBBBP/AP8A/wD/AP8AOMMMMMMMMMMNPP8A/wD/AP8A/PBBBBB19999999999a/X95DDDhBTTjPP/P/AKnTbfffffffeQQQQQX/AP8A/wD/APMMMMEEEEEEEEEEMMPP/wD/AP8A+8EEEEHX3333333331d32kMMY00001333330wz33333332EEEEEX/wD/AP8A+MMMMEEMMMMMMMMEEMMNP/8A/wD/AMkEEEFH3333333331732kMMMEMMMP8A/wD/AP8A+/8AffffffffQQQQQV//AP8A/wCwwwwQQwwwQQQQwwwQQww//wD/AP8A6wQQQQffffffffffavfaQwwwQwww/wD/AP8A/wD73333333330EEEEFf/wD/AP8A8MMMEEMMMMEEEMMMEEMMP/8A/wD/AOsEEEEH33333333325X2kMNcuYGWKrR7/8Aq9999999999pBBBBB/8A/wD/APvDDDBBBDDDDDDBBBDDDf8Af/8A/wDBBBBBV9999999999WX99DDDDBDDD3/wD/AP8A/wB/fffffffffSQQQQUf/wD/AP8A/wA8MMMMEEEEEEMMMM93/wD/AP8A+EEEEEH3333333333p8P32kMMMEMMMP/AP8A/wD/AK99999999999JBBBBB3/wD/AP8A/wD7zywwwwwwxzz/AP8A/wD/AP8A7BBBBBFd99999999992/CX99DDDDBDDDT/8A/wD/APa99999999999NBBBBBBz//AP8A/wD/AP8A/wD/AP8A/wD/AP8A/wD/AP8A/OEEEEEEX33333333332b/8ACD19tDDDBBDDD3//AP8A/wDa99999999999tJBBBBBBDzz//AP8A/wD/AP8A/wD/AP8A/POMEEEEEEV333333333332b/wD/ACAk/fSQwwwQQww9/wD/AP8A/wB7X3333333333300kEEEEEEEs8cNsPMNPNNOOPNNOe9fvXPn3333333m7/AP8A/wDwoJP30kMMMEEMMNP/AP8A/wD+/r333333333333300ctPNMEEEEEEEEEEEEEE033333333109/vP3Z/8A/wD/AP8A88KCT19NDDDBBDDDT3//AP8A/wDv699999999993nP8AfffbTTTTTTTTTTXfffffffffffffffffdvq+v/8A/sPzzwgIPX20MMMMEMMMNPf/AP8A/wD+/rf333338f333333333333333333333333333333333vZ/8A/wD/AM7uMMPzzzwwILP30kMMMMEMMMNPf/8A/wD/AP8AO6399X999999999999999999999999999999972O/wD/AP8A/wD+44gww8PPPPLCgg9fbSwwwwwQwww08/8A/wD/AP8A/wDvev799999999999999999999999999y2uf/8A/wD/AP8A/wDOMMfoMEMBDTzzzywIJPX20sMMMMEEMMMNPP8A/wD/AP8A/wD+tjznusss/fffffffffc8stvjj/8A/wD/AP8A/wD/AP8AOMMMMOIEMMMAADDzzzzwwIJPX20kMMMMEEEMMMMPPP8A/wD/AO+5vPf/AP8A/wD/AP8A/wD/AP8A/wD/AP8A/wD/AP8A/wD/AP8A/wD/ADzDDDHDTRjDDDDHAAAAAw88888MKCDx99NLDDDDDBBDDDDDDDzzz/8Az3y/dsu//wD/AP8A/wD/AP8A/wD/AP8A+884xzxyw60cQwwwwxzffQAAAAAAMPPPPPLDAgk8ffTSwwwwwwwQQQwwwwwwww0888804o400w440w04w8wwwgQQQwwwwwxzffcYwgAAAAAAAAMNPPPPPLDAgk8dfbTSwwwwwwwwQQQQQQwwwwwwwwwwwwwwwwQQQQQQwwwwwwxzXfecYwghDAAAAAAAAAAAEMPPPPPPLDAgg08cffTTTwwwwwwwwwwwwwwwQQQQwwwwwwwwwwwwwxzTffecYwwgjHPPPAAAAAAAAAAAAAAEMPPPPPPPDDCggg08cdffbTTTTSwwwwwwwwwwwwwwxzTTTTffeccYwwghjDPPPPPPPAQQAAAAAAAAAAAAAAAMMPPPPPPPPDDCggggw088ccccdffffffffecccccc4wwwgghjDHPPPPPPPOMAAP/EACQRAAIBBAEEAgMAAAAAAAAAAAARAUBQYGEhMDFBcBDwIFGQ/9oACAEDAQE/EKBjvrH1WPC2PDGPDXhz/gQxjGMYxjGMYx3xjHTsY6pU7sTHZ5JtTHVT0ZJtzxJ1rur9Yz6TjF5ZBNE0TRNE0TRNE0TRNE0TRJWxP6vsUM3+KGb/AB+Trga+OBRbzwdkEm8HgZWRKJb7wTKYnu/vYjt71m9xh6ypXNV6t6+XYFa1aFZVbkKtQro/hCELroQhekIZLCMUXsFYksO//8QAIxEBAQACAQUBAAIDAAAAAAAAEQAQIAEwQFBgYSExcEFRgP/aAAgBAgEBPxD/AIaIiIiIiIjzZERuzMzMzMzO5ER4siNGZnYiIiIiIiIjVmZnQiPAkaM6ERHckRGjOhHckaOhHQZmcfuSIiIiM/uWZ6BGjoR2RGWckbM5I7kjLOxGWcnWMs5NnJ4Uy7GWeu5NXJ40y6nWcmr5Uw9s4PMmH1fnPO3HpHO56Pz6fz6fz/T/ADjj+nedubj0nnHGeI8qvrvrvrvrvrvrvrvrvrvrvrvpuAcvhz/nz3OOPTuccenc6h/YHP8Au/U5/m5Dgv5c3PH5xcfr0Tnbm49M49O5259N405uPR+NePVn1A9TfSTLoYfPu7ky6GHzbg6hl0MPl3B1HQy6mHyLg1eq5Ms6mXr8x+junJqz2LoZZ2Ms98zOTZnJ2joaM7kaMzPVZmdCN2dDR7ZnJEaMz0iIiIiIiI6bOpoz3rOhEaszMzPTZmZmdSI0Z8MzOpEREdUiIiNWZ63/xAAuEAEAAgECBAUEAwEBAQEBAAABABEhMVEQQWHwYHGBocEwUJHRIECxcICQoPH/2gAIAQEAAT8Q/wDhpUqVKlSvq1KlSpUqV46qV9wqVK8S1K8A1K8L14PqV4Kr7DUqVKlf0KlSpUqV9hrwBX9qpX2+pX9qvu9f1q+vcuX/AHrly5f1qleGa+ncv7rcv6df1K8CX4DuX9Gv6dfca+jfg+/o14Dvwzf0K+yV44v73fim/wCdf8jr/wAw3/8ABypUqVKlSpUqV/wqpUqVKlSpX9apUqVKleOKlSpX2mpUqV90q3gQJatXqzvX5nevzO1fmVXTUKccjXCY3Ze3hhQTbGQ/MW0kPINP81bQSFLutfJijClTtBe/8hleoapYZ1hDaitAW4vb6WCzhaosxe0QvgV6lXpprxGFyhq5DOsNfcVoC3F7Q4xsYHQDmufxBcE0gryE0driIoiJqP8APkhuCV1S9ZfSriN1D9GpUr7rUqV9v71s4djfM7C+Y9BkqbaW8rqpQ4scBvcMlL6KXQPrV/z73vPbd3HVqbabOaZ3R8QbjWLhba+bOzb52zfNDy+g6vJ/jY6dm3ztm+XrmPQRG2+bPWM5s5ZfIOa7T2BJWrXv9Bl2PpHV/hUqV9EUVss0QM+saX/R+oYt0ovo/cqlSvtfctnDsG7wzZB/QFumYgHpK4eRUHkWXrmXnesTuj4gtEWCVDvNXStFwg0LFDoyfeUQfDkf11iACFvW+XxqzIDroS3nl7RNF5dmN65icxnbd3EI9KaxVqiufAO1iVVJWCo7NvhT1QtS6AhcNNV0isB6Fwe/2uDdV2eTjg/EumWNh5vQjA8wjD8o/wAg/WtBq6LD5DFwsgKROScHV5PCww2vtVbJfHOarR6ajzy9ogVcrsDWnk9HM7NvnbN8VOCFCLVFEs1UwtroWYmYAq6hS9M853R8R+dptVrQUuVsAIl2OkVpfnUc6oalGom8ts2mI2xWV6EMmmYWHzE+0s5wg3hScydj6RMyo2NQC1OgHOCyCwUDqGDyuNXkwS+osIOeSKHQ18tYvr11VWFY852R8RQtKKoDVpZQ9W4rlNoSeRUXpcRAQaRKRjVjyRQ6mnlrALzwJPVSEjRrm8ls/LHfDVYkwTeXRUtSuXA71wCgQ1K5n3apUr7P3LZwGNCJfNYID1hSlTma44qdp5w0gtcsyauraGjqwmwBBsR0SEJLGHIZPSkOQbhNqD0A/LKNc3cF6HV6RMQ5QOwjknbd3F+ttG4heb5cLfP5Wtpq3zJ2bfwANStmQ1slU6RAIBCkdE2g4FHXYn4XtCcvK0D55sBq1mVrS2ho6sIsIUWI6JB9MVmiX5lWPkcHV5PCwwRDLyugBlehE1ehfqaiOR6MGU7qZPuWes75vnbN/B10fKd/34BdyDvC6C1Quy8DbgjOaWfXEKQWI5Kx9WXlAQV2ABWGMO24d/J6TsfSOvAbOYi6SvmCg82PnXoQZWGJa6tlajZ7wGaytkC0euPJZYNKbWcI+Q9G16SvJfA8wHGll/Il+rCiFKZlDJ6+1RzgoAoNaAWXqeFYIfAGEy6kd6UT1h8YbdRqm+fAy/CsKVcN/elSvsnctnBYgEaRwSs9hUsVflxU7TzhpCVKdKFnyxniravlPfP9QgQV+iMCKFo3qWQHJrrc9t3cey78YHZt8V2khOTeMCS2Y2lygNL/APk4JDgEYI4etwjQBTAnXnPbuFqeTwsAKtnTrT9sRUtDhIEnT5M7zvnbN/B10fKd/wB4ModY6Rv7sP8AUau6o/yd82QABgP8CZmcqutyhypQNrh2PpHXgQQId1oweWPzNX1WpB5nWEVyjbdRNdDRZdJYAjydGNStqlZaHnEqV1kzfPHWFbRk3rGp5xDlpgbXJyIgw8ilPbeMA75u/fa+xd62cOwbv8FOw85y4bd52nvH+p2Paeyy73vPbd3Hsu/GB2bfO2b52HXOU7Vs4A9RJmAKV2ZXrCD6iQFWOS5zw1PJ/hYaQ9w3zvO+ds38HXR8p3/eNDzneN89h/yd82zvGxO+b8DLsfSOvCzsRNP2PMmhoSzrqPkmnBII8uj0jYLUGHInNbPpHzINyQEmh5z3jg7Rsmp5z2yXddo9t4gDvm79/qV/f71s4dg3f4Kdx5zlw27ztPfP9T8W5SkT2iesJpYCyk2RZTW8QLigvLqtztu7iDCg4J/ybKOU2VYbM7JvnbN87DrnKEMpfZA/7KrEKvkPoUUc6rDtCygocc1TV1jKJMIlZo0t9uGp5PCwCypEqylVmnGTaCf38C1UAc0EqqAHVFD8swHsvO2b+Dro+U7XvGh5zvO+ew/5Ow7JT4VTnYi5r5DUWNZNBGDW6FoJRg2ACdj6R14EfUqCYrXlYw62mpBEyFg1XrL2rUWcJQxjOXOYIIrQZXaVf4z0RNQabiAjdW7wulXz2jrLjWNHJV/ggDzRaIlj7xH+ruXb5ZEb/MSUgdOeQ5GA9IEQYzzUL7CwglzQ/PAcZwrud0OaraGNsquahg1WrzBG0V26g4dEu8dfAFf3USCZRBaweUQHX0mLTSp6vBn7DbRTGAXhcXI1ru6083OYp3MzFMBOHOoxgzNpQUllI1h4cO0uwc2JUSavRrXNYs1xKtGl0h7Fy69p3I2AFAxl1uKrBBnUaOJUJBtUNj+YfegIL3KyeVRbJghYgLaR1uMXAh0MfMAI2IDNOcQRdiqLF0Z5zFOyEQqoCcOdRgRIroRpzmtz8QAQeTL8JcrVBlrPVlB5XAqYNGOg6HB0TpF6LWlBExTUj2LAl00oCjnTJOnK8n+FwCgW9C0A5DXOVimMZuBDoYocARsQGaRFmR4iyYMHQlpwZ4t9bL6NKwC8oXHXMzZACrSRqBBRBY48Q3nHQVCGBGVbbixmozV6J5RuiC7X8AuLOrZRM5DWbxFIikFlc0EdeFcal35N26PKLjMyaD0BE/EXF9rv4CKWwbaanKvdzPfJGUI3fmfelLpqsc6ZSMWsRetKD36QimBNBoB0Cj0mDKOUO1P7CBLRsD0SFzIw9+rAerB82S0y1TmoR6DekxSeZKMHyxHpZf4gJ6aAgWbBuRGFpKXVBrRL8mIArAsOiheq0dA8BV9nt+tbv/PMr+p7tI1POds3+D68Hok+QCjRvLpiVZjiBINHlavz4QqV92rxXX2xQF6sD1qv51/wMZh9YTCnuLtJ2Az5n8ToErT/ALLwALVRtnPmMdIi8BGQ1JfVeBVCusu2CrzkdV3frhsWyOkP5KqH2Sh0DYNoBNeaTY0crq/zLywVyqNNZ3GVCh0U0usPTiHjGv6ZIlTeStv4p6y/EL7AW+xEio64qX5tLrNVHLpCbjpCnJFeahf4T8Tse2aeF10zNNf4ONcefHSU7fwZ6WHkaMCBopsjeqU8riGgMYCwDoSrEKmiQDOmZX/B4Fg0eUMYQWq0VdX0lULIfkXdrsTse2aZTJdwxw4U1LYxrmEhgo+EZjhQKVPjEYjiqWbojq2xnTEPNokW31R1OCOVRk7N1ZjZk1Ae5MQzziufZrmaVpKeB10B1PL9QRVMW7cvHkIgRXJKSql7tlsWE6mSMsSTyDngZUc7BTCRue69IULIzZ1eFcj8TT4wPkA0lYtbrG96SN7LDFbyo8av9OBYNHkcHR8p2PbwSc4EgeVfdY9lZHSC0OLbNYKX6GoFLDFlOkES7/0Se4SoAuDnRp7rK3iza64xz8oqMS9aaqmrLyVM444LEpNIs4KW6iHwhnLGQbBcZgJWlVQmpTGuueFCh6hwX7HDvOyOrL8gg4DokvvKFgGVjfMjGmhZMAZC7UaFvjZ/pQLBo8iWbn5iiqeU7HtnsY9p2zsm09s24GGCt0WlyeZlHo9INZrMB0SJhWa/5E19bjRclNA3BhOp6k9hMmrBE3GBfiW0Gx1mdniB3nZHVnatn/hJDhkHGj0oTJ35kqHuxsp173VVvcTRHl8gDyg9tg6rBda852PbwaDyxYfTGBAKYQKva6Yg4SBhBut6sjBFA1GF4I0uLQ8hxmMr9FgULStqRCDCKIg3yOTTECuRUWBwn4jnYfu8EfEN2DKm9Y95W75afqHIKbgB6FSuXqH5SJYW5wcO87I6s7Vs8CB/49dgF+WSArQN6VCIFhUf49alOnhUrxq/XO1qwLRtgOaNP5mf9YAbjAEBevwq5ZdcVBFLcxMDm9VV9Z2PbPeTGKJJkNDfGHausNJFDIdR1hAYoYB0DSZoIxltTazB59IIkKNClKeVlV1OsXni1I1E2hggpyqbWrR0IT5Ry9CHP4nSMJKh5R16MHC9hYNx5kJUdGBdaWyyiwNDbq7EWdfTycD0A4d52R1Z3rZmR20ZsUNsp6cLALFQFq0v4TPPXnGlgnXW7ZdcPGzxfqNtuWlI82I8+6rBf+wOkLwK6Cjg1ICStAUZhRP6SS9BsRT+WwjcTSDQAUP5wUvrE4ZKX86bT0i7ethG6uvA450IQ2NQesSLuqe9xki4z6NjY6HAQRukB5aHpUWwrYL/ANhglWleSFBxRoOEuhseFzlBGxgaFAE1O7CHqQuTHNj8sKbq3C1FGCgwRQ9MdvMW+txv1rAm6/8AGjx6/VEq1oBOjU71+J3r8TvX4nevxO9fid6/E71+J3r8TvX4nevxO1fidu/E7d+J278Tt34nbvxO3fidu/E7V+J278TtX4h2L/k7B+J2D8TtH4nTULLeVnjl+rr5naWHLM7R+52j9ztH7naP3O0fudo/c7R+52j9ztH7naP3O8/ud5/c7z+53n9zvP7nef3O8/ud5/c7z+53n9zvP7neP3O8fud4/c7x+4rN1O/VVZ6eOX/yC/8AkF+mFddgCqzhvmpoqoSkAZTZ1TljMKYyust652JAjTQJYfQF35QL2shdZcOlPzC58M9nzwf5w0O0ZTpPo/KS0MVUbt0bRgu4AVg6lBXvwBQEjRM9/hAUAq4A5sdsS1XJKlcslQKvUA1XETQyckFhY06mj/M8evB+mTaMpgHGCcsVAFWtHAaegLDWo7PQnqe5AVitXGoFVYxMcflWUaGyGHUMjA5iv+8DCLEHmBywF9ID4RzGGBtt1jswlvd01b4XT/XOYlmyDFPbMwsMsaDWUgiaCWesVnpGxph90RdDI02QkaY0gt0eX8zx6/8ARDx2/Zj/AMgnjd+1D41v7YeM7+3HjFfE4LoXwUAph0hlDeJSjygWLYVy34IAI2uptCrL0lLabOUwNm6xXBwVe7hkZV1mTVVcuHmZcMmSlc4ByUb8ALN524CqyOOUoAr14W0MXXBEaSnwdf2wSKGDVhlqCyWNbSsl6tIal6SiqUcoNkqG5k8uCK3WCmjX91VbW2aBOUXZwbAUFe8QYLNuDVKc8yC1WHV4IgKa6f0L8Na8EVNSjK9WkQOS8cEVstquX2+2JauZTwQ2CjaYyty0iWqsF5+lf3m/79uhdQyK55EAu7WfiCQmE++DTZrFVt1itwBjlGqKW+ct0Lrjf32/7NNXWJuDWqjgodzFIWh4Ft0LuXgrVrN0a1UpAUw/fr/qmQOB5sETZsIKCXh1PA1/xUgLg0IoMA0YO2DaDQ+/X/RDnoXVxdppl9kVatuvA1/RGCAKA6wwGtzEQvldX9+uX9XBahXJ5yywwm68C3L+rQgljlMAjd5a5eALl/RNBj1lzF00Hl4DuX/RuU2rUvWXBY+XgK5f8tSbeAbl/wBXW9PA1y5cQUdErS4ikSk+93Ll/wBgIAWsY0NArSvBVmShCGxpKZf3W5cv+2CtBayyoyuuNPBmRQyuqULahzONy5cuX9ouXLl/36gro0YZQKDI+DgoIOHWCqQqy7bzUNDmfQuXLly5cuX/AFLly5cuXL+yWEML3liFHIMSo6BcHhEU0aggijfPaUZXm9JbQxdX4HEqmCVlvVpFsFGOe8VdW/C9uRV3PMyhZNmIC6F/f0TUq40FjPKeZl6VBCwp8PC6GoNI1fSLatV0JoZaZualjWqgKoLeGDsUsWm4av3NFQqbo1qpm110hhisaC+RFWrbrTxMKNjTwKSDq1grDpUN4i1A5W8AHKyFk2Y5cEVCmV0+xoBKnRrWBQGViU0zdGtVKUtRzjrjSKUAzzd4isrSs8FXVvxlcu4IEHDrwwEVDBfnAG23TheCnLXhuFdYBu2sYxLiFGlvLgLCx6kRIJpeeFuVV1wRU1pcQAq2MErCjhQGzJeILQur5xKU1gEVBXLfggBTa6m0pZyc6jVtacoNljfJ4IaoFERWV68EKrryC/8A84P/2Q==" src="/assets/img/nsa-explainer.mp4" aria-label="Explainer video, 1 minute 23 seconds: securing symmetry-aware physical AI against edits hidden inside turns" onended="this.parentNode.classList.remove('playing')"></video>
<button type="button" class="spot-play" aria-label="Play the explainer video, 1 minute 23 seconds" onclick="var m=this.parentNode,v=m.querySelector('video');m.classList.add('playing');v.controls=true;v.play();v.focus()"><span class="spot-cta"><i class="fas fa-play" aria-hidden="true"></i><span class="spot-long">Watch the explainer &middot; 1:23</span><span class="spot-short">Watch &middot; 1:23</span></span></button>
</div>
<div class="spot-ideas">
<div class="spot-idea"><i class="fas fa-crosshairs" aria-hidden="true"></i><b>Find where attacks hide</b><span>An edit buried in a big turn passes a standard monitor. We map such attacks and prove what monitors miss.</span></div>
<div class="spot-idea"><i class="fas fa-undo-alt" aria-hidden="true"></i><b>Undo the turn, then compare</b><span>Our monitor turns the new input back through every angle and keeps the smallest gap left. Turns cost nothing; edits set off the alarm.</span></div>
<div class="spot-idea"><i class="fas fa-flag-checkered" aria-hidden="true"></i><b>Score it red versus blue</b><span>Cars and robot arms first, scored in rounds of new attacks, then stronger defenses. Drones and foundation models come next.</span></div>
</div>
<p class="spot-foot">What we build: <b>a red-team toolkit, an assurance toolkit, and an open benchmark</b>.</p>
<p class="spot-more"><a class="spot-next" href="#amazon-award"><span>Also watch: Engineering trust into AI agent teams</span><i class="fas fa-arrow-right" aria-hidden="true"></i></a></p>
</div>
</div>

<script>
(function () {
var root = document.getElementById('explainers');
if (!root || !root.classList || !root.querySelectorAll) return;
var tabs = Array.prototype.slice.call(root.querySelectorAll('.spot-tab')), panes = [], i;
for (i = 0; i < tabs.length; i++) panes.push(document.getElementById(tabs[i].getAttribute('aria-controls')));
function find(id) { for (var j = 0; j < panes.length; j++) if (panes[j].id === id) return j; return -1; }
function show(k) {
for (var j = 0; j < tabs.length; j++) {
var on = j === k, v = panes[j].querySelector('video');
tabs[j].classList[on ? 'add' : 'remove']('on');
tabs[j].setAttribute('aria-selected', on ? 'true' : 'false');
tabs[j].tabIndex = on ? 0 : -1;
panes[j].classList[on ? 'add' : 'remove']('on');
if (!on && v && !v.paused) v.pause();
}
}
/* a choice made by hand also updates the address, so the link can be shared and same-page links keep working */
function pick(k) {
show(k);
if (window.history && history.replaceState) { try { history.replaceState(null, '', '#' + panes[k].id); } catch (e) {} }
}
function fromHash() {
var k = find(location.hash.replace('#', ''));
if (k >= 0) show(k);
return k >= 0;
}
/* a link on this page to either project opens that project before the page scrolls to it */
document.addEventListener('click', function (e) {
var a = e.target, h, k;
while (a && a.nodeName !== 'A') a = a.parentNode;
h = a && a.getAttribute && a.getAttribute('href');
if (!h || h.charAt(0) !== '#') return;
k = find(h.slice(1));
if (k >= 0) show(k);
});
for (i = 0; i < tabs.length; i++) (function (k) {
tabs[k].addEventListener('click', function () { pick(k); });
tabs[k].addEventListener('keydown', function (e) {
var key = e.key, n = -1;
if (key === 'ArrowRight' || key === 'ArrowDown') n = (k + 1) % tabs.length;
else if (key === 'ArrowLeft' || key === 'ArrowUp') n = (k + tabs.length - 1) % tabs.length;
else if (key === 'Home') n = 0;
else if (key === 'End') n = tabs.length - 1;
if (n < 0) return;
e.preventDefault(); pick(n); tabs[n].focus();
});
})(i);
/* matching parts of the panels get the same height, so nothing moves when the choice changes */
var PARTS = ['.spot-top', '.spot-title', '.spot-lede', '.spot-ideas', '.spot-foot', '.spot-more'], wait = 0;
function level() {
var s, j, el, m;
for (s = 0; s < PARTS.length; s++) {
m = 0;
for (j = 0; j < panes.length; j++) { el = panes[j].querySelector(PARTS[s]); if (el) el.style.minHeight = ''; }
for (j = 0; j < panes.length; j++) { el = panes[j].querySelector(PARTS[s]); if (el) m = Math.max(m, el.getBoundingClientRect().height); }
for (j = 0; j < panes.length; j++) { el = panes[j].querySelector(PARTS[s]); if (el && m) el.style.minHeight = m + 'px'; }
}
/* a link to either project lands with the whole block, selector included, just below the page header */
m = root.getBoundingClientRect().top;
for (j = 0; j < panes.length; j++) panes[j].style.scrollMarginTop = Math.round(panes[j].getBoundingClientRect().top - m + 80) + 'px';
}
root.classList.add('js');
if (!fromHash()) show(0);
level();
window.addEventListener('hashchange', fromHash);
window.addEventListener('resize', function () { clearTimeout(wait); wait = setTimeout(level, 120); });
window.addEventListener('load', level);
if (document.fonts && document.fonts.ready && document.fonts.ready.then) document.fonts.ready.then(level);
})();
</script>

<div class="rintro" markdown="1">
AI is moving off the screen and into the world. Learned models are now being asked to
fly aircraft, drive vehicles, and manipulate objects &mdash; **physical AI**, where a
model's output is an action rather than a sentence. That changes what failure means: a
wrong action is executed, compounds through contact and dynamics, and cannot be taken
back. My research asks what it takes to build physical AI that can be trusted.

At the core is physical AI itself: learned dynamics models, controllers, and perception
systems that respect the physics they act in. Three pillars make that work trustworthy
&mdash; the **geometric foundations** that make guarantees tractable, **safe
reinforcement learning** for decisions under requirements that are never fully
specified, and **uncertainty quantification** so a system knows when it should not be
trusted. This agenda is supported by NSF, the FAA, NASA, the NSA, and Amazon.
</div>

<div class="tgrid">
<a class="tcard" href="#physical-ai">
<div class="ci"><i class="fas fa-robot" aria-hidden="true"></i></div>
<div class="cn">01</div>
<div class="ct">Physical AI</div>
<div class="cc">8 selected papers</div>
</a>
<a class="tcard" href="#geometry">
<div class="ci"><i class="fas fa-shapes" aria-hidden="true"></i></div>
<div class="cn">02</div>
<div class="ct">Geometric Foundations</div>
<div class="cc">9 selected papers</div>
</a>
<a class="tcard" href="#safe-rl">
<div class="ci"><i class="fas fa-shield-alt" aria-hidden="true"></i></div>
<div class="cn">03</div>
<div class="ct">Safe Reinforcement Learning</div>
<div class="cc">6 selected papers</div>
</a>
<a class="tcard" href="#uncertainty">
<div class="ci"><i class="fas fa-bullseye" aria-hidden="true"></i></div>
<div class="cn">04</div>
<div class="ct">Uncertainty Quantification</div>
<div class="cc">5 selected papers</div>
</a>
</div>

<div class="theme" id="physical-ai">
<div class="watermark" aria-hidden="true">01</div>
<div class="thead">
<div class="ticon"><i class="fas fa-robot" aria-hidden="true"></i></div>
<div>
<h2 class="ttitle">Physical AI: Learning That Respects Physics</h2>
<div class="tsub">Dynamics, control, and perception for systems that act in the world</div>
</div>
</div>
<p class="tbody">A learned model of the physical world is only as trustworthy as the structure it
respects. A network fit to trajectory data will often predict well over a short horizon
while quietly violating the physics the real system obeys, and a controller that plans
on that model inherits every violation, compounded over the rollout. My work builds the
structure in rather than hoping it is learned: metriplectic flow matching that respects
the thermodynamics of dissipative systems, fast and accurate system identification, and
diagnostics for what neural PDE solvers actually learn. The same principle governs
control &mdash; Lyapunov&ndash;barrier networks that enforce stability and safety
jointly, model-predictive controllers that widen their safety margins when an ensemble
of learned models starts to disagree, and imitation learning that reweights corrupted
demonstrations so a robot does not inherit the mistakes in its data. New NSA-funded work
carries the principle into perception, developing tools to attack and certify the
symmetry-aware networks that encode 3D physical symmetries for LiDAR perception and
robotic manipulation (<a href="#nsa-project">watch the explainer</a>).</p>
<div class="demo demo-drag" id="demo-phys">
<div class="demo-head"><span class="demo-title"><span class="demo-live"><i></i>Live</span>Two learned models, one pendulum</span><span class="demo-hud" data-hud></span></div>
<canvas role="img" aria-label="Animation of two learned models of the same pendulum, released from the same state. The unconstrained model gains energy with every swing until it goes over the top; the structure-preserving model loses energy, as a real pendulum does, and comes to rest."></canvas>
<div class="demo-foot"><span>Drag either bob to release both models from the same state.</span><button type="button" class="demo-btn" data-act="restart">Restart</button></div>
</div>
<ul class="papers">
<li><span class="pv">ECC</span><span class="pt">Metriplectic Conditional Flow Matching for Structure-Preserving Dynamics Learning</span><span class="py">2026</span></li>
<li><span class="pv">NeurIPS</span><span class="pt"><a href="https://arxiv.org/abs/2509.19526" target="_blank">Metriplectic Conditional Flow Matching for Dissipative Dynamics</a></span><span class="py">2025</span></li>
<li><span class="pv">PLOS ONE</span><span class="pt"><a href="https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0309661" target="_blank">Forward Variable Selection Enables Fast and Accurate Dynamic System Identification with Karhunen-Loève Decomposed Gaussian Processes</a></span><span class="py">2024</span></li>
<li><span class="pv">ICLR</span><span class="pt">What Does a Neural PDE Solver Really Learn? A Residual-Spectrum Diagnostic</span><span class="py">2026</span></li>
<li><span class="pv">RICO</span><span class="pt"><a href="https://www.sciencedirect.com/science/article/pii/S2666720725000426" target="_blank">Distributionally Robust Lyapunov-Barrier Networks for Safe and Stable Control Under Uncertainty</a></span><span class="py">2025</span></li>
<li><span class="pv">OJ-CSYS</span><span class="pt">How Much Do Your Models Disagree? Adaptive MPC Safety from Ensemble Uncertainty</span><span class="py">2026</span></li>
<li><span class="pv">ACC</span><span class="pt">Density-Ratio Weighted Behavioral Cloning: Learning Control Policies from Corrupted Datasets</span><span class="py">2026</span></li>
<li><span class="pv">EAAI</span><span class="pt"><a href="https://www.sciencedirect.com/science/article/abs/pii/S0952197624010698" target="_blank">A Survey on Reinforcement Learning in Aviation Applications</a></span><span class="py">2024</span></li>
</ul>
</div>

<div class="theme" id="geometry">
<div class="watermark" aria-hidden="true">02</div>
<div class="thead">
<div class="ticon"><i class="fas fa-shapes" aria-hidden="true"></i></div>
<div>
<h2 class="ttitle">Geometric Foundations for Trustworthy Learning</h2>
<div class="tsub">Optimal transport and the geometry of generative flows</div>
</div>
</div>
<p class="tbody">Every method here eventually asks how far apart two probability
distributions are. KL divergence is blind to the geometry of the underlying space,
treating beliefs on adjacent states as no closer than beliefs at opposite ends of it
&mdash; fatal for a safety argument, since <em>close</em> is the word every guarantee
turns on. Optimal transport measures how much probability mass must move and how far, so
error is expressed in the units of the state space: barycenters interpolate between
disagreeing agents, trust regions are bounded in transport cost, flows contract at
explicit rates. That last point is where the same geometry stops measuring and starts
generating. In its dynamic formulation a Wasserstein distance <em>is</em> a velocity
field carrying one distribution onto another &mdash; the object a flow matching model
learns. Constraining that field to be metriplectic, to remain on a manifold, or to
satisfy a temporal-logic specification is therefore not a second agenda but the same
one: shaping transport paths so a learned simulator is stable in the very metric its
guarantees are written in.</p>
<div class="demo demo-drag" id="demo-geo">
<div class="demo-head"><span class="demo-title"><span class="demo-live"><i></i>Live</span>Blending optimism and pessimism with a Wasserstein barycenter</span><span class="demo-hud" data-hud></span></div>
<canvas role="img" aria-label="Schematic animation of how WBSAC explores, shown at a single state with the actors held fixed. Each curve is a Gaussian policy over a one-dimensional action. The pessimistic actor maximizes the lower bound of the twin critics; the optimistic actor maximizes their mean plus a bonus for their disagreement, which pulls it toward actions the critics are unsure about. Actions are sampled from the Wasserstein barycenter of the two policies: a single Gaussian whose mean and standard deviation interpolate linearly, moving along the Wasserstein geodesic from the pessimistic actor to the optimistic one as the optimism weight grows from zero during training. For comparison, a KL-constrained exploration policy stays close to the pessimistic actor. Positions, widths and the KL radius are illustrative."></canvas>
<div class="demo-foot"><span>Drag the knob to change the blend. A KL constraint keeps exploration near the pessimistic actor; the barycenter can travel all the way. Schematic: one state, actors held fixed, illustrative sizes.</span><button type="button" class="demo-btn" data-act="toggle">Compare with a KL constraint</button></div>
</div>
<ul class="papers">
<li><span class="pv">L-CSS</span><span class="pt"><a href="https://ieeexplore.ieee.org/document/11563844" target="_blank">Blending Optimism and Pessimism via Wasserstein Barycenters for Continuous Control</a></span><span class="py">2026</span></li>
<li><span class="pv">CDC</span><span class="pt"><a href="https://arxiv.org/abs/2607.14291" target="_blank">Wasserstein Stability of Contracting Flows: Effective Rates, Euler Self-Correction, and Noise Tightening</a></span><span class="py">2026</span></li>
<li><span class="pv">L4DC</span><span class="pt">WAVE: Wasserstein Adaptive Value Estimation for Actor-Critic Reinforcement Learning</span><span class="py">2025</span></li>
<li><span class="pv">ICML</span><span class="pt"><a href="https://arxiv.org/abs/2506.12497" target="_blank">Wasserstein-Barycenter Consensus for Cooperative Multi-Agent Reinforcement Learning</a></span><span class="py">2025</span></li>
<li><span class="pv">NeuS</span><span class="pt"><a href="https://arxiv.org/abs/2602.02009" target="_blank">Logic-Guided Vector Fields for Constrained Generative Modeling</a></span><span class="py">2026</span></li>
<li><span class="pv">ICLR</span><span class="pt">Geometry-Grounded Flow Matching on Compact Manifolds</span><span class="py">2026</span></li>
<li><span class="pv">NeurIPS</span><span class="pt">GeoReason: Step-Level Hallucination Detection via Hidden-State Trajectory Geometry</span><span class="py">2026</span></li>
<li><span class="pv">ACC</span><span class="pt"><a href="https://arxiv.org/abs/2509.14521" target="_blank">Geometry-Aware Decentralized Sinkhorn for Wasserstein Barycenters</a></span><span class="py">2026</span></li>
<li><span class="pv">NeurIPS</span><span class="pt">Understanding Reward Ambiguity Through Optimal Transport Theory in Inverse Reinforcement Learning</span><span class="py">2023</span></li>
</ul>
</div>

<div class="theme" id="safe-rl">
<div class="watermark" aria-hidden="true">03</div>
<div class="thead">
<div class="ticon"><i class="fas fa-shield-alt" aria-hidden="true"></i></div>
<div>
<h2 class="ttitle">Safe and Constraint-Aware Reinforcement Learning</h2>
<div class="tsub">Policies that carry a safety argument, not just good average performance</div>
</div>
</div>
<p class="tbody">Most work on safe reinforcement learning assumes the constraint is handed
to you in closed form. For a robot or an aircraft it rarely is: the specification is
partial, expressed in temporal logic, implied by human corrections, or buried in a
dataset of demonstrations of unknown quality. My work learns the policy and the
constraint <em>together</em> &mdash; inferring unknown temporal specifications during
training, refining behavior from human feedback, and correcting offline policies for
constraints the data only implies. A recurring device is hierarchy: decomposing
long-horizon tasks so that safety can be reasoned about at the level of abstraction
where it is actually specified.</p>
<div class="demo demo-fig" id="demo-rl">
<div class="demo-head"><span class="demo-title"><span class="demo-tag">Method</span>Learning the safety rule and the policy together</span><span class="demo-hud demo-cite">IEEE OJ-CSYS 2024</span></div>
<div class="fig"><svg class="fw" viewBox="0 0 700 316" role="img" aria-label="Concept diagram. The safety rule and the policy are learned together. The rule starts with unknown parameters. The current rule constrains the policy; a human expert labels the policy’s behavior safe or unsafe; those labels refine the rule. The loop repeats until most rollouts are safe." xmlns="http://www.w3.org/2000/svg"><path class="gbr" d="M170,34 L170,22 L284,22 M416,22 L530,22 L530,34"/><text x="350" y="25.5" class="gcap" text-anchor="middle">LEARNED TOGETHER</text><rect class="gc acc" x="70" y="44" width="200" height="132" rx="14"/><g class="gi acc" transform="translate(170,74)"><path d="M0,-15 L12,-10 L12,0 C12,8 6.5,13 0,15.5 C-6.5,13 -12,8 -12,0 L-12,-10 Z"/><path d="M-5.5,0.5 L-1.5,4.5 L6,-4"/></g><text x="170" y="116" class="gt" text-anchor="middle">Safety rule</text><text x="170" y="136" class="gs" text-anchor="middle">parameters unknown,</text><text x="170" y="152" class="gs" text-anchor="middle">learned from labels</text><rect class="gc acc" x="430" y="44" width="200" height="132" rx="14"/><g class="gi acc" transform="translate(530,74)"><path class="gl" d="M-13,-7 L0,-12"/><path class="gl" d="M-13,-7 L0,0"/><path class="gl" d="M-13,-7 L0,12"/><path class="gl" d="M-13,7 L0,-12"/><path class="gl" d="M-13,7 L0,0"/><path class="gl" d="M-13,7 L0,12"/><path class="gl" d="M0,-12 L13,-6"/><path class="gl" d="M0,-12 L13,6"/><path class="gl" d="M0,0 L13,-6"/><path class="gl" d="M0,0 L13,6"/><path class="gl" d="M0,12 L13,-6"/><path class="gl" d="M0,12 L13,6"/><circle class="gn" cx="-13" cy="-7" r="3"/><circle class="gn" cx="-13" cy="7" r="3"/><circle class="gn" cx="0" cy="-12" r="3"/><circle class="gn" cx="0" cy="0" r="3"/><circle class="gn" cx="0" cy="12" r="3"/><circle class="gn" cx="13" cy="-6" r="3"/><circle class="gn" cx="13" cy="6" r="3"/></g><text x="530" y="116" class="gt" text-anchor="middle">Policy</text><text x="530" y="136" class="gs" text-anchor="middle">trained under</text><text x="530" y="152" class="gs" text-anchor="middle">the current rule</text><rect class="gc hum" x="245" y="232" width="210" height="70" rx="14"/><g class="gi hum" transform="translate(277,267)"><circle cx="0" cy="-7" r="5.5"/><path d="M-11,13 C-11,4 -6,0.5 0,0.5 C6,0.5 11,4 11,13"/></g><text x="305" y="255" class="gt" text-anchor="start">Human expert</text><text x="305" y="272" class="gs" text-anchor="start">labels behavior</text><text x="305" y="287" class="gs" text-anchor="start">safe or unsafe</text><polyline class="ga" points="270,96 422.5,96"/><polygon class="gah" points="430,96 422.5,99.9 422.5,92.1"/><text x="350" y="87" class="gal" text-anchor="middle">constrains</text><path class="ga" d="M530,176 C530,263 522.5,267 462.5,267"/><polygon class="gah" points="455,267 462.5,263.1 462.5,270.9"/><text x="542" y="220" class="gal" text-anchor="start">behavior</text><path class="ga" d="M245,267 C185,267 170,270.5 170,183.5"/><polygon class="gah" points="170,176 173.9,183.5 166.1,183.5"/><text x="158" y="220" class="gal" text-anchor="end">labels</text><text x="350" y="208" class="gnote" text-anchor="middle">repeat until most rollouts are safe</text></svg><svg class="ft2" viewBox="0 0 340 374" role="img" aria-label="Concept diagram. The safety rule and the policy are learned together. The rule starts with unknown parameters. The current rule constrains the policy; a human expert labels the policy’s behavior safe or unsafe; those labels refine the rule. The loop repeats until most rollouts are safe." xmlns="http://www.w3.org/2000/svg"><rect class="gc acc" x="34" y="10" width="290" height="78" rx="14"/><g class="gi acc" transform="translate(66,49)"><path d="M0,-15 L12,-10 L12,0 C12,8 6.5,13 0,15.5 C-6.5,13 -12,8 -12,0 L-12,-10 Z"/><path d="M-5.5,0.5 L-1.5,4.5 L6,-4"/></g><text x="94" y="37" class="gt" text-anchor="start">Safety rule</text><text x="94" y="54" class="gs" text-anchor="start">parameters unknown,</text><text x="94" y="69" class="gs" text-anchor="start">learned from labels</text><polyline class="ga" points="179,88 179,114.5"/><polygon class="gah" points="179,122 175.1,114.5 182.9,114.5"/><text x="189" y="109" class="gal" text-anchor="start">constrains</text><rect class="gc acc" x="34" y="122" width="290" height="78" rx="14"/><g class="gi acc" transform="translate(66,161)"><path class="gl" d="M-13,-7 L0,-12"/><path class="gl" d="M-13,-7 L0,0"/><path class="gl" d="M-13,-7 L0,12"/><path class="gl" d="M-13,7 L0,-12"/><path class="gl" d="M-13,7 L0,0"/><path class="gl" d="M-13,7 L0,12"/><path class="gl" d="M0,-12 L13,-6"/><path class="gl" d="M0,-12 L13,6"/><path class="gl" d="M0,0 L13,-6"/><path class="gl" d="M0,0 L13,6"/><path class="gl" d="M0,12 L13,-6"/><path class="gl" d="M0,12 L13,6"/><circle class="gn" cx="-13" cy="-7" r="3"/><circle class="gn" cx="-13" cy="7" r="3"/><circle class="gn" cx="0" cy="-12" r="3"/><circle class="gn" cx="0" cy="0" r="3"/><circle class="gn" cx="0" cy="12" r="3"/><circle class="gn" cx="13" cy="-6" r="3"/><circle class="gn" cx="13" cy="6" r="3"/></g><text x="94" y="149" class="gt" text-anchor="start">Policy</text><text x="94" y="166" class="gs" text-anchor="start">trained under</text><text x="94" y="181" class="gs" text-anchor="start">the current rule</text><polyline class="ga" points="179,200 179,226.5"/><polygon class="gah" points="179,234 175.1,226.5 182.9,226.5"/><text x="189" y="221" class="gal" text-anchor="start">behavior</text><rect class="gc hum" x="34" y="234" width="290" height="78" rx="14"/><g class="gi hum" transform="translate(66,273)"><circle cx="0" cy="-7" r="5.5"/><path d="M-11,13 C-11,4 -6,0.5 0,0.5 C6,0.5 11,4 11,13"/></g><text x="94" y="261" class="gt" text-anchor="start">Human expert</text><text x="94" y="278" class="gs" text-anchor="start">labels behavior</text><text x="94" y="293" class="gs" text-anchor="start">safe or unsafe</text><polyline class="ga" points="179,312 179,334 14,334 14,49 26.5,49"/><polygon class="gah" points="34,49 26.5,52.9 26.5,45.1"/><text x="102.5" y="327" class="gal" text-anchor="middle">labels</text><text x="170" y="360" class="gnote" text-anchor="middle">repeat until most rollouts are safe</text></svg></div>
<div class="demo-foot"><span>The rule’s parameters start unknown. The policy is trained under the current estimate of the rule, an expert labels its behavior safe or unsafe, and those labels refine the rule. The two are learned together until most rollouts are safe.</span><a class="demo-btn" href="https://ieeexplore.ieee.org/abstract/document/10569078" target="_blank" rel="noopener">Read the paper</a></div>
</div>
<ul class="papers">
<li><span class="pv">OJ-CSYS</span><span class="pt"><a href="https://ieeexplore.ieee.org/abstract/document/10569078" target="_blank">Concurrent Learning of Control Policy and Unknown Safety Specifications in Reinforcement Learning</a></span><span class="py">2024</span></li>
<li><span class="pv">ICAPS</span><span class="pt">Policy Refinement with Human Feedback for Safe Reinforcement Learning</span><span class="py">2023</span></li>
<li><span class="pv">RSS</span><span class="pt"><a href="https://arxiv.org/abs/2506.14058" target="_blank">Implicit Constraint-Aware Off-Policy Correction for Offline Reinforcement Learning</a></span><span class="py">2025</span></li>
<li><span class="pv">MDPI</span><span class="pt"><a href="https://www.mdpi.com/2227-7390/13/1/149" target="_blank">Multilevel Constrained Bandits: A Hierarchical Upper Confidence Bound Approach with Safety Guarantees</a></span><span class="py">2025</span></li>
<li><span class="pv">NeSy</span><span class="pt"><a href="https://openreview.net/forum?id=tXOU6EULup" target="_blank">Hierarchical Neuro-Symbolic Decision Transformer</a></span><span class="py">2025</span></li>
<li><span class="pv">RLC</span><span class="pt"><a href="https://arxiv.org/abs/2606.23933" target="_blank">Flow-Corrected Thompson Sampling for Non-Stationary Contextual Bandits</a></span><span class="py">2026</span></li>
</ul>
</div>

<div class="theme" id="uncertainty">
<div class="watermark" aria-hidden="true">04</div>
<div class="thead">
<div class="ticon"><i class="fas fa-bullseye" aria-hidden="true"></i></div>
<div>
<h2 class="ttitle">Uncertainty Quantification and Calibrated Confidence</h2>
<div class="tsub">Systems that know when they should not be trusted</div>
</div>
</div>
<p class="tbody">Trustworthiness requires more than average accuracy: a deployed system needs
a defensible account of its own uncertainty, and a controller should become more
conservative exactly when its models are least reliable. Conformal prediction offers
distribution-free, finite-sample coverage guarantees, but standard formulations assume
flat, exchangeable data &mdash; an assumption a physical system breaks routinely as it
drifts into conditions its training data never covered. I extend it to settings with
real structure &mdash; hierarchical data with group-level effects, and predictions
living on manifolds &mdash; while preserving coverage, and study how conformal
ensembles hold up when the distribution shifts online. Applications run from
autonomous systems to clinical decision support.</p>
<div class="demo" id="demo-uq">
<div class="demo-head"><span class="demo-title"><span class="demo-live"><i></i>Live</span>A prediction interval that adapts</span><span class="demo-hud" data-hud></span></div>
<canvas role="img" aria-label="Animation of a live data stream with a prediction line and a 90 percent prediction interval. When the data shifts and becomes noisier, points start falling outside the interval; the interval widens until coverage recovers, then narrows again when the shift ends."></canvas>
<div class="demo-foot"><span>Shift the data and watch the 90% interval miss, adapt, and recover.</span><button type="button" class="demo-btn" data-act="shift">Shift the data</button></div>
</div>
<ul class="papers">
<li><span class="pv">RAM</span><span class="pt"><a href="https://www.sciencedirect.com/science/article/pii/S2590037425000536" target="_blank">Conformal Prediction Across Scales: Finite-Sample Coverage with Hierarchical Efficiency</a></span><span class="py">2025</span></li>
<li><span class="pv">Sci. Rep.</span><span class="pt">A Hierarchical Conformal Framework for Uncertainty-Aware Length of Stay Prediction in Multi-Hospital Settings</span><span class="py">2026</span></li>
<li><span class="pv">AAAI</span><span class="pt"><a href="https://arxiv.org/abs/2601.01223" target="_blank">Adaptive Conformal Prediction via Bayesian Uncertainty Weighting for Hierarchical Healthcare Data</a></span><span class="py">2026</span></li>
<li><span class="pv">ICML</span><span class="pt"><a href="https://arxiv.org/abs/2602.16015" target="_blank">Geometry-Aware Uncertainty Quantification via Conformal Prediction on Manifolds</a></span><span class="py">2026</span></li>
<li><span class="pv">Forecasting</span><span class="pt"><a href="https://www.mdpi.com/2571-9394/8/5/77" target="_blank">Heterogeneous-Horizon Conformal Ensembles for Online Prediction Under Distribution Shift: An Empirical Comparison with Strongly Adaptive Methods</a></span><span class="py">2026</span></li>
</ul>
</div>

<div class="rfund" markdown="1">

## Funding

<ul>
<li><span class="agency">Amazon</span> — Amazon Research Award (AWS Agentic AI): Trust-Aware Coordination for Multi-Agent LLM Systems on AWS, 2026<br><span class="role">PI</span> &middot; <a class="fvid-link" href="#amazon-award">Watch the 1-minute explainer</a></li>
<li><span class="agency">National Security Agency</span> — NCAE-C: Red-Teaming and Assurance for Geometric AI in Defense Autonomy, 2026&ndash;2028<br><span class="role">PI</span> &middot; <a class="fvid-link" href="#nsa-project">Watch the explainer (1:23)</a></li>
<li><span class="agency">National Science Foundation</span> — RII: Safety Validation of Autonomous Systems from Multiple Sources of Information, 2022&ndash;2024<br><span class="role">Single PI</span></li>
<li><span class="agency">Federal Aviation Administration</span> — Safety Verification Framework for Learning-based Aviation Systems (SVF-LAS), 2021&ndash;2023<br><span class="role">Lead PI</span></li>
<li><span class="agency">NASA</span> — Fault Diagnosis for Safety-Critical Autonomous Systems using Reinforcement Learning, 2021&ndash;2022<br><span class="role">Lead PI</span></li>
<li><span class="agency">National Science Foundation</span> — NRT-AI: AWARE-AI, AWAREness for Sensing Humans Responsibly with AI, 2021&ndash;2026<br><span class="role">Senior Personnel, co-lead of the software track</span></li>
</ul>

</div>

<p style="margin-top: 2.5rem; font-size: .9rem;">
A complete list of papers, filterable by theme, is on the
<a href="/publications/">publications page</a>.
</p>

<script>
(function () {
'use strict';
var DOC = document.documentElement, WHITE = [255, 255, 255];
function css(n) { return getComputedStyle(DOC).getPropertyValue(n).trim(); }
function hex(s) {
if (!s || s.charAt(0) !== '#') return null;
if (s.length === 4) s = '#' + s[1] + s[1] + s[2] + s[2] + s[3] + s[3];
return [parseInt(s.slice(1, 3), 16), parseInt(s.slice(3, 5), 16), parseInt(s.slice(5, 7), 16)];
}
function mixc(a, b, t) { return [0, 1, 2].map(function (i) { return Math.round(a[i] * (1 - t) + b[i] * t); }); }
function col(c, a) { return a == null ? 'rgb(' + c.join(',') + ')' : 'rgba(' + c.join(',') + ',' + a + ')'; }
function sprite(c) {
var s = document.createElement('canvas'), n = 64, g = s.getContext('2d');
s.width = s.height = n;
var gr = g.createRadialGradient(n / 2, n / 2, 0, n / 2, n / 2, n / 2);
gr.addColorStop(0, col(mixc(c, WHITE, 0.55), 1));
gr.addColorStop(0.16, col(c, 0.9));
gr.addColorStop(0.42, col(c, 0.26));
gr.addColorStop(1, col(c, 0));
g.fillStyle = gr; g.fillRect(0, 0, n, n);
return s;
}
/* Panel palette. Validated on the dark panels: accent, amber and gray pass the
   CVD and normal-vision floors pairwise, and all clear 3:1 against the panel. */
var P = {};
function palette() {
var dark = DOC.getAttribute('data-theme') === 'dark';
var theme = hex(css('--global-theme-color')) || (dark ? [38, 152, 186] : [181, 9, 172]);
P.dark = dark;
P.bg = dark ? [13, 26, 31] : [24, 13, 27];
P.t1 = dark ? [232, 238, 240] : [243, 238, 244];
P.t2 = mixc(P.bg, P.t1, 0.7);
P.acc = dark ? theme : mixc(theme, WHITE, 0.3);
P.warn = [217, 119, 6];
P.mut = mixc(P.bg, WHITE, dark ? 0.68 : 0.6);
P.hair = mixc(P.bg, WHITE, 0.17);
P.rod = mixc(P.bg, P.t1, 0.5);
P.sAcc = sprite(P.acc); P.sWarn = sprite(P.warn); P.sMut = sprite(P.mut);
}
palette();
var REDUCE = !!(window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches);
var FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
function rng(seed) {
return function () {
seed = seed + 0x6D2B79F5 | 0;
var t = Math.imul(seed ^ seed >>> 15, 1 | seed);
t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t;
return ((t ^ t >>> 14) >>> 0) / 4294967296;
};
}
function gauss(r) { var u = 1 - r(), v = r(); return Math.sqrt(-2 * Math.log(u)) * Math.cos(2 * Math.PI * v); }
function ease(t) { return t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2; }
function clamp(x, a, b) { return Math.max(a, Math.min(b, x)); }
function circle(c, x, y, r) { c.beginPath(); c.arc(x, y, Math.max(r, 0.1), 0, 2 * Math.PI); }
function rrect(c, x, y, w, h, r) {
r = Math.min(r, w / 2, h / 2);
c.beginPath();
c.moveTo(x + r, y); c.lineTo(x + w - r, y); c.arcTo(x + w, y, x + w, y + r, r);
c.lineTo(x + w, y + h - r); c.arcTo(x + w, y + h, x + w - r, y + h, r);
c.lineTo(x + r, y + h); c.arcTo(x, y + h, x, y + h - r, r);
c.lineTo(x, y + r); c.arcTo(x, y, x + r, y, r); c.closePath();
}
function glow(c, spr, x, y, size, a) {
c.globalAlpha = a == null ? 1 : a;
c.drawImage(spr, x - size / 2, y - size / 2, size, size);
c.globalAlpha = 1;
}
function add(c, on) { c.globalCompositeOperation = on ? 'lighter' : 'source-over'; }
function label(c, s, x, y, o) {
o = o || {};
c.font = (o.w || 400) + ' ' + (o.size || 12) + 'px ' + FONT;
c.textAlign = o.align || 'left'; c.textBaseline = 'alphabetic';
c.shadowColor = col(P.bg, 0.95); c.shadowBlur = 6;
c.globalAlpha = o.a == null ? 1 : o.a;
c.fillStyle = col(o.color || P.t2); c.fillText(s, x, y);
c.shadowBlur = 0; c.globalAlpha = 1;
return c.measureText(s).width;
}
function warnMark(c, x, y, a) {
c.globalAlpha = a == null ? 1 : a;
c.beginPath(); c.moveTo(x, y - 9.5); c.lineTo(x + 6, y + 1); c.lineTo(x - 6, y + 1); c.closePath();
c.fillStyle = col(P.warn); c.fill();
c.fillStyle = col(P.bg); c.fillRect(x - 0.75, y - 6, 1.5, 3.6); c.fillRect(x - 0.75, y - 1.4, 1.5, 1.5);
c.globalAlpha = 1;
}
function makeBg(d) {
var b = d.bgc || (d.bgc = document.createElement('canvas'));
b.width = d.cv.width; b.height = d.cv.height;
var g = b.getContext('2d'), w = b.width, h = b.height, s = d.dpr, x, y;
g.fillStyle = col(P.bg); g.fillRect(0, 0, w, h);
var rg = g.createRadialGradient(w * 0.5, h * 0.42, 0, w * 0.5, h * 0.42, Math.max(w, h) * 0.62);
rg.addColorStop(0, col(P.acc, P.dark ? 0.13 : 0.15)); rg.addColorStop(1, col(P.acc, 0));
g.fillStyle = rg; g.fillRect(0, 0, w, h);
g.fillStyle = col(WHITE, 0.075);
var step = 22 * s, dot = Math.max(1, Math.round(s));
for (y = step / 2; y < h; y += step) for (x = step / 2; x < w; x += step) g.fillRect(Math.round(x), Math.round(y), dot, dot);
}
var demos = [];
function demo(id, setup) {
var el = document.getElementById(id);
if (!el) return;
var cv = el.querySelector('canvas');
if (!cv || !cv.getContext) return;
var d = { el: el, cv: cv, ctx: cv.getContext('2d'), W: 0, H: 0, dpr: 1, run: false, last: 0, hud: el.querySelector('[data-hud]') };
d.size = function () {
d.dpr = Math.min(window.devicePixelRatio || 1, 2);
if (d.heightFor) cv.style.height = d.heightFor(cv.clientWidth) + 'px';
d.W = cv.clientWidth; d.H = cv.clientHeight;
if (!d.W || !d.H) return;
cv.width = Math.round(d.W * d.dpr); cv.height = Math.round(d.H * d.dpr);
d.ctx.setTransform(d.dpr, 0, 0, d.dpr, 0, 0);
makeBg(d);
if (d.layout) d.layout();
};
d.clear = function () {
var c = d.ctx;
c.globalCompositeOperation = 'source-over'; c.globalAlpha = 1; c.setLineDash([]);
c.drawImage(d.bgc, 0, 0, d.W, d.H);
};
d.loop = function (tok) {
return function f(now) {
if (!d.run || tok !== d.tok) return;
var dt = d.last ? Math.min((now - d.last) / 1000, 0.05) : 0;
d.last = now;
if (d.W) { d.step(dt); d.draw(); }
requestAnimationFrame(f);
};
};
d.start = function () { if (!d.run && !REDUCE) { d.run = true; d.last = 0; d.tok = (d.tok || 0) + 1; requestAnimationFrame(d.loop(d.tok)); } };
d.stop = function () { d.run = false; };
d.paint = function (force) { if (!d.W) return; if (REDUCE && d.still && (force || !d.stilled)) { d.stilled = true; d.still(); } else d.draw(); };
d.setHud = function (h) { if (d.hud && d.hudText !== h) { d.hud.innerHTML = h; d.hudText = h; } };
d.pt = function (e) { var b = cv.getBoundingClientRect(); return [e.clientX - b.left, e.clientY - b.top]; };
setup(d);
d.size();
d.paint();
if (!REDUCE) {
if ('IntersectionObserver' in window) {
new IntersectionObserver(function (en) { if (en[en.length - 1].isIntersecting) d.start(); else d.stop(); }, { threshold: 0.1 }).observe(el);
} else {
d.start();
}
}
Array.prototype.forEach.call(el.querySelectorAll('[data-act]'), function (b) {
b.addEventListener('click', function () { d.act(b.getAttribute('data-act'), b); if (!d.run) d.paint(true); });
});
demos.push(d);
}
/* ================================================================
   1. Physical AI: two learned models of one pendulum
   ================================================================ */
demo('demo-phys', function (d) {
var W2 = 6.8, OM = Math.sqrt(W2), TH0 = 1.1, TRAIL = 40, EMAX = 2.4;
var M = [{ z: -0.05, k: 1, key: 'warn', spr: 'sWarn', name: 'unconstrained model' },
{ z: 0.05, k: 1.012, key: 'acc', spr: 'sAcc', name: 'structure-preserving model' }];
var R = { z: 0.05, k: 1 };
var ALL = [M[0], M[1], R];
var th0 = TH0, t = 0, drag = -1, L = 70, py = 120, cx = [0, 0], e0 = 1, over = -1, burst = -1, narrow = false;
function setState(a) {
th0 = a; t = 0; over = -1; burst = -1;
ALL.forEach(function (m) { m.th = a; m.w = 0; m.tr = []; });
e0 = Math.max(1 - Math.cos(a), 0.02);
}
function energy(m) { return (1 - Math.cos(m.th)) + m.w * m.w / (2 * W2 * m.k); }
function pos(i, th) { return [cx[i] + L * Math.sin(th), py + L * Math.cos(th)]; }
function gx(i) { return cx[i] + L + Math.max(22, L * 0.34); }
function ey(e) { return py + L - Math.min(e, EMAX) * L; }
function sim(dt) {
var n = 6, h = dt / n, s, j, m;
for (s = 0; s < n; s++) {
for (j = 0; j < 3; j++) {
m = ALL[j];
m.w += h * (-W2 * m.k * Math.sin(m.th) - 2 * m.z * OM * m.w);
m.th += h * m.w;
}
}
t += dt;
ALL.forEach(function (mm) { mm.tr.push(mm.th); if (mm.tr.length > TRAIL) mm.tr.shift(); });
if (over < 0 && energy(M[0]) > 2) { over = t; burst = 0; }
if (burst >= 0) { burst += dt; if (burst > 1.2) burst = -1; }
}
function hud() {
d.setHud('<span class="dm-ring"></span>real pendulum &nbsp;&middot;&nbsp; t = <b>' + t.toFixed(1) + ' s</b>');
}
d.layout = function () {
narrow = d.W < 480;
L = Math.max(30, Math.min(d.W * 0.26 - 30, d.H * 0.27, 80));
py = 1.4 * L + 24;
cx = narrow ? [d.W * 0.23, d.W * 0.7] : [d.W * 0.24, d.W * 0.72];
};
d.step = function (dt) {
if (drag >= 0) return;
sim(dt);
if (t > 11 || (over >= 0 && t - over > 2.6)) setState(th0);
hud();
};
d.draw = function () {
var c = d.ctx, i, k;
d.clear();
for (i = 0; i < 2; i++) {
var m = M[i], color = P[m.key], b = pos(i, m.th), rb = pos(i, R.th), x = cx[i], g = gx(i), e = energy(m);
/* swing circle, the top of it, and the energy gauge aligned with it */
c.strokeStyle = col(P.hair); c.lineWidth = 1;
circle(c, x, py, L); c.stroke();
c.setLineDash([3, 4]); c.strokeStyle = col(P.mut, 0.55);
c.beginPath(); c.moveTo(x, py - L); c.lineTo(g + 9, py - L); c.stroke(); c.setLineDash([]);
rrect(c, g - 3, ey(EMAX), 6, ey(0) - ey(EMAX), 3); c.fillStyle = col(P.hair); c.fill();
var top = ey(e);
rrect(c, g - 3, top, 6, Math.max(6, ey(0) - top), 3); c.fillStyle = col(color); c.fill();
add(c, true); glow(c, P[m.spr], g, top + 2, 26, 0.7); add(c, false);
circle(c, g, ey(energy(R)), 4.2); c.strokeStyle = col(P.t1, 0.9); c.lineWidth = 1.5; c.stroke();
label(c, 'energy', g, ey(EMAX) - 7, { align: 'center', size: 10.5 });
/* real pendulum: a ghost ring on a faint rod */
c.strokeStyle = col(P.t1, 0.16); c.lineWidth = 1.5;
c.beginPath(); c.moveTo(x, py); c.lineTo(rb[0], rb[1]); c.stroke();
/* trail */
add(c, true); c.lineCap = 'round';
for (k = 1; k < m.tr.length; k++) {
var f = k / m.tr.length, p0 = pos(i, m.tr[k - 1]), p1 = pos(i, m.tr[k]);
c.strokeStyle = col(color, 0.05 + 0.5 * f * f); c.lineWidth = 1.5 + 3.5 * f;
c.beginPath(); c.moveTo(p0[0], p0[1]); c.lineTo(p1[0], p1[1]); c.stroke();
}
add(c, false);
/* rod, mount, bob */
c.strokeStyle = col(P.rod); c.lineWidth = 2;
c.beginPath(); c.moveTo(x, py); c.lineTo(b[0], b[1]); c.stroke();
c.beginPath(); c.moveTo(x - 9, py); c.lineTo(x + 9, py); c.stroke();
circle(c, x, py, 3); c.fillStyle = col(P.t1); c.fill();
add(c, true); glow(c, P[m.spr], b[0], b[1], 58, 0.95); add(c, false);
circle(c, b[0], b[1], 8.5); c.fillStyle = col(color); c.fill();
circle(c, b[0] - 2.4, b[1] - 2.6, 2.4); c.fillStyle = col(WHITE, 0.55); c.fill();
circle(c, rb[0], rb[1], 13.5); c.strokeStyle = col(P.t1, 0.75); c.lineWidth = 1.5; c.stroke();
/* names and status */
var ny = py + L + 26, fs = narrow ? 11.5 : 12.5, nm = narrow ? m.name.replace(' model', '') : m.name;
c.font = '500 ' + fs + 'px ' + FONT;
var nw = c.measureText(nm).width;
circle(c, x - nw / 2 - 9, ny - 4.5, 4.5); c.fillStyle = col(color); c.fill();
label(c, nm, x - nw / 2 + 1, ny, { size: fs, w: 500, color: P.t1 });
if (e > 2) {
warnMark(c, x - 41, ny + 19);
label(c, 'over the top', x - 31, ny + 19, { size: 11.5, w: 600, color: P.t1 });
} else {
var v = Math.round((e / e0 - 1) * 100);
label(c, 'energy ' + (v >= 0 ? '+' : '−') + Math.min(Math.abs(v), 999) + '%' + (narrow ? '' : ' since release'), x, ny + 19, { align: 'center', size: 11.5 });
}
if (i === 0 && burst >= 0) {
add(c, true);
c.strokeStyle = col(P.warn, 1 - burst / 1.2); c.lineWidth = 2;
circle(c, x, py - L, 8 + burst * 46); c.stroke();
add(c, false);
}
}
};
function project(a) { setState(a); for (var k = 0; k < 280; k++) sim(1 / 60); burst = -1; hud(); d.draw(); }
d.still = function () { project(TH0); };
d.act = function () { setState(TH0); hud(); };
function near(p) {
for (var i = 0; i < 2; i++) {
var b = pos(i, M[i].th), rb = pos(i, R.th);
if (Math.hypot(p[0] - b[0], p[1] - b[1]) < 30 || Math.hypot(p[0] - rb[0], p[1] - rb[1]) < 30) return i;
}
return -1;
}
function moveTo(p) { setState(clamp(Math.atan2(p[0] - cx[drag], p[1] - py), -2.7, 2.7)); hud(); }
d.cv.addEventListener('pointerdown', function (e) {
var p = d.pt(e), i = near(p);
if (i < 0) return;
drag = i; d.cv.setPointerCapture(e.pointerId); e.preventDefault();
d.cv.style.cursor = 'grabbing'; moveTo(p); if (!d.run) d.paint();
});
d.cv.addEventListener('pointermove', function (e) {
if (drag >= 0) { moveTo(d.pt(e)); if (!d.run) d.paint(); }
});
function up() { if (drag >= 0) { drag = -1; d.cv.style.cursor = ''; if (REDUCE) project(th0); } }
d.cv.addEventListener('pointerup', up);
d.cv.addEventListener('pointercancel', up);
setState(TH0); hud();
});
/* ================================================================
   2. Geometric foundations: blending optimism and pessimism with a
   Wasserstein barycenter (WBSAC, Shahrooei and Baheri, IEEE L-CSS 2026).
   The pessimistic actor maximizes the twin critics' lower bound (eq. 6); the
   optimistic actor maximizes their mean plus beta times their standard
   deviation (eq. 7). Actions are sampled from the W2 barycenter of the two
   Gaussian policies (eqs. 9-10: means and standard deviations interpolate
   linearly), which lies on the constant-speed W2 geodesic between them
   (Prop. 2). The optimism weight starts at zero and grows linearly during
   training (the schedule only increases; the loop restarts with a fade).
   Curves are true densities, so each encloses the same area. The comparison
   curve is drawn as in OAC: the pessimistic Gaussian with its mean shifted
   within a KL ball, which keeps exploration close to the pessimistic policy.
   Schematic of one state with the actors held fixed; positions, widths and
   the KL radius are illustrative.
   ================================================================ */
demo('demo-geo', function (d) {
var MP = -0.45, SP = 0.075, MO = 0.42, SO = 0.2, KLM = MP + SP * Math.SQRT2;
var xi = 0, phase = 0, pt = 0, fade = 0, drag = false, idle = 9, kl = false, time = 0, drops = [], acc = 0, geo = null, r = rng(9), ly2 = null, lyT = 0;
function hud() { d.setHud('optimism weight ξₒ <b>' + xi.toFixed(2) + '</b>'); }
d.heightFor = function (w) { return w < 540 ? 346 : 324; };
d.layout = function () {
var W = d.W, n = W < 540;
geo = { n: n, x0: n ? 18 : 40, x1: W - (n ? 18 : 40), top: 62 };
geo.base = geo.top + (n ? 162 : 152);
geo.ty = geo.base + (n ? 78 : 74); geo.tx0 = n ? 88 : Math.round(W * 0.27); geo.tx1 = W - geo.tx0;
ly2 = null;
};
function xa(a) { return geo.x0 + (a + 1) / 2 * (geo.x1 - geo.x0); }
/* a Gaussian density, scaled so that the pessimistic actor peaks at 1 */
function bell(a, mu, sg) { return Math.exp(-(a - mu) * (a - mu) / (2 * sg * sg)) * SP / sg; }
function yb(h) { return geo.base - h * (geo.base - geo.top); }
function path(c, fn) {
c.beginPath();
for (var k = 0; k <= 200; k++) { var a = -1 + k / 100, x = xa(a), y = yb(fn(a)); if (k) c.lineTo(x, y); else c.moveTo(x, y); }
}
function blend() { return [(1 - xi) * MP + xi * MO, (1 - xi) * SP + xi * SO]; }
/* screen y of the highest point of the pessimistic (and KL) curves between two x positions */
function tallest(xl, xr) {
var h = 0;
for (var x = xl; x <= xr; x += 1) { var a = (x - geo.x0) / (geo.x1 - geo.x0) * 2 - 1; h = Math.max(h, bell(a, MP, SP), kl ? bell(a, KLM, SP) : 0); }
return yb(h);
}
d.step = function (dt) {
time += dt; idle += dt;
/* autoplay: the weight rises from 0 to 1, pauses, then the run restarts behind a fade */
if (drag || idle <= 2.5) fade = 0;
else {
pt += dt;
if (phase === 0) { xi = Math.min(1, xi + dt / 7); if (xi >= 1) { phase = 1; pt = 0; } }
else if (phase === 1) { if (pt > 2.4) { phase = 2; pt = 0; } }
else if (phase === 2) { fade = Math.min(1, pt / 0.45); if (pt >= 0.45) { xi = 0; drops = []; ly2 = null; phase = 3; pt = 0; } }
else if (phase === 3) { fade = Math.max(0, 1 - pt / 0.45); if (pt >= 0.45) { fade = 0; phase = 4; pt = 0; } }
else if (pt > 0.6) { phase = 0; pt = 0; }
}
/* the agent tries actions drawn from the exploration policy */
acc += dt * 9;
var b = blend();
while (acc >= 1) { acc -= 1; drops.push({ a: clamp(b[0] + gauss(r) * b[1], -1, 1), t: 0 }); }
drops = drops.filter(function (q) { q.t += dt; return q.t < 1.1; });
hud();
};
d.draw = function () {
d.clear();
if (!geo) return;
var c = d.ctx, b = blend(), me = b[0], se = b[1], ph = geo.base - geo.top;
/* where the twin critics disagree (high epistemic uncertainty); the optimistic actor is pulled toward it */
var fx = xa(MO + 0.1), fy = geo.base - ph * 0.3, rx = (geo.x1 - geo.x0) * 0.28, ry = ph * 0.62, haze = 0.18;
c.save(); c.translate(fx, fy); c.scale(rx / ry, 1);
var g = c.createRadialGradient(0, 0, 0, 0, 0, ry);
g.addColorStop(0, col(P.t1, haze)); g.addColorStop(0.55, col(P.t1, haze * 0.7)); g.addColorStop(1, col(P.t1, 0));
c.fillStyle = g; circle(c, 0, 0, ry); c.fill(); c.restore();
if (geo.n) label(c, 'critics disagree here', geo.x1, geo.top + 6, { align: 'right', size: 11 });
else label(c, 'critics disagree here', fx, geo.base - ph * 0.86, { align: 'center', size: 11 });
c.fillStyle = col(P.hair); c.fillRect(geo.x0, geo.base, geo.x1 - geo.x0, 1);
label(c, 'action', geo.x1, geo.base + 20, { align: 'right', size: 11, a: 0.8 });
/* the two actors */
path(c, function (a) { return bell(a, MP, SP); }); c.lineTo(xa(1), geo.base); c.lineTo(xa(-1), geo.base); c.closePath();
c.fillStyle = col(P.mut, 0.2); c.fill();
path(c, function (a) { return bell(a, MP, SP); }); c.strokeStyle = col(P.mut); c.lineWidth = 1.8; c.stroke();
c.setLineDash([6, 4]); path(c, function (a) { return bell(a, MO, SO); }); c.strokeStyle = col(P.t1, 0.85); c.lineWidth = 1.6; c.stroke(); c.setLineDash([]);
if (kl) {
/* KL-constrained exploration: the pessimistic Gaussian, mean shifted within a KL ball (illustrative radius: 1 nat) */
c.setLineDash([2, 3]); path(c, function (a) { return bell(a, KLM, SP); });
c.strokeStyle = col(P.t1, 0.8); c.lineWidth = 2.2; c.stroke(); c.setLineDash([]);
}
/* the exploration policy: their Wasserstein barycenter, always one Gaussian */
path(c, function (a) { return bell(a, me, se); }); c.lineTo(xa(1), geo.base); c.lineTo(xa(-1), geo.base); c.closePath();
c.fillStyle = col(P.acc, P.dark ? 0.28 : 0.26); c.fill();
add(c, true); path(c, function (a) { return bell(a, me, se); }); c.strokeStyle = col(P.acc, 0.35); c.lineWidth = 8; c.stroke(); add(c, false);
path(c, function (a) { return bell(a, me, se); }); c.strokeStyle = col(P.acc); c.lineWidth = 2.4; c.stroke();
/* actions being tried */
add(c, true);
drops.forEach(function (q) {
var x = xa(q.a), top = yb(bell(q.a, me, se));
if (q.t < 0.4) glow(c, P.sAcc, x, top + (geo.base - top) * ease(q.t / 0.4), 10, 0.9);
else { c.fillStyle = col(P.acc, 0.8 * (1 - (q.t - 0.4) / 0.7)); c.fillRect(x - 0.75, geo.base - 7, 1.5, 7); }
});
add(c, false);
/* means slide along a straight line */
c.strokeStyle = col(P.t2, 0.7); c.lineWidth = 1.2; c.beginPath(); c.moveTo(xa(MP), geo.base + 0.5); c.lineTo(xa(MO), geo.base + 0.5); c.stroke();
circle(c, xa(MP), geo.base, 4); c.fillStyle = col(P.mut); c.fill();
circle(c, xa(MO), geo.base, 4); c.fillStyle = col(P.bg); c.fill(); c.strokeStyle = col(P.t1); c.lineWidth = 1.5; c.stroke();
var xm = xa(me);
c.beginPath(); c.moveTo(xm, geo.base - 6); c.lineTo(xm + 6, geo.base); c.lineTo(xm, geo.base + 6); c.lineTo(xm - 6, geo.base); c.closePath(); c.fillStyle = col(P.acc); c.fill();
/* labels */
label(c, geo.n ? 'pessimistic' : 'pessimistic actor', xa(MP), geo.base + 20, { align: 'center', size: 12, w: 500, color: P.t1 });
label(c, geo.n ? 'optimistic' : 'optimistic actor', xa(MO), geo.base + 20, { align: 'center', size: 12, w: 500, color: P.t1 });
label(c, geo.n ? 'critics’ lower bound' : 'maximizes the critics’ lower bound', xa(MP), geo.base + 35, { align: 'center', size: 11 });
label(c, geo.n ? 'mean + β·disagreement' : 'maximizes mean + β · disagreement', xa(MO), geo.base + 35, { align: 'center', size: 11 });
var pk = yb(bell(me, me, se)), lx = clamp(xm, geo.x0 + 80, geo.x1 - 80);
/* the label sits above the peak, rising just enough to clear the taller curves beneath it */
c.font = '600 12.5px ' + FONT; var hw1 = c.measureText('W₂ barycenter').width / 2 + 4;
c.font = '400 11px ' + FONT; var hw2 = c.measureText('the exploration policy').width / 2 + 4;
var target = Math.min(pk - 11, tallest(lx - hw2, lx + hw2) - 6, tallest(lx - hw1, lx + hw1) + 8), dtl = time - lyT;
/* rise at once (never overlap), settle back down gently */
lyT = time;
if (ly2 === null || !d.run || drag || dtl <= 0 || dtl > 0.2 || target < ly2) ly2 = target;
else ly2 += (target - ly2) * (1 - Math.exp(-dtl / 0.3));
var y2 = ly2;
/* a faint leader once the label has risen, unless a taller curve is in the way */
var la = 0.55 * clamp((pk - y2 - 20) / 8, 0, 1) * clamp((tallest(xm - 1, xm + 1) - pk + 2) / 10, 0, 1);
if (la > 0.01) { c.strokeStyle = col(P.t2, la); c.lineWidth = 1; c.beginPath(); c.moveTo(lx, y2 + 6); c.lineTo(xm, pk - 5); c.stroke(); }
label(c, 'W₂ barycenter', lx, y2 - 14, { align: 'center', size: 12.5, w: 600, color: P.t1 });
label(c, 'the exploration policy', lx, y2, { align: 'center', size: 11 });
if (kl) {
/* legend, in a strip above the curves that nothing else uses */
var ly = 19, room = geo.x1 - geo.x0 - 24, txt = 'KL-constrained exploration: stays near the pessimistic actor';
c.font = '400 11px ' + FONT;
if (c.measureText(txt).width > room) txt = 'KL-constrained: stays near the pessimistic actor';
if (c.measureText(txt).width > room) txt = 'KL-constrained exploration';
c.setLineDash([2, 3]); c.strokeStyle = col(P.t1, 0.8); c.lineWidth = 2.2;
c.beginPath(); c.moveTo(geo.x0, ly - 4); c.lineTo(geo.x0 + 18, ly - 4); c.stroke(); c.setLineDash([]);
label(c, txt, geo.x0 + 24, ly, { size: 11 });
}
/* the optimism weight */
var tx0 = geo.tx0, tx1 = geo.tx1, ty = geo.ty, kx = tx0 + xi * (tx1 - tx0);
label(c, 'pessimistic', tx0 - 18, ty + 4, { align: 'right', size: 11 });
label(c, 'optimistic', tx1 + 18, ty + 4, { size: 11 });
rrect(c, tx0, ty - 3, tx1 - tx0, 6, 3); c.fillStyle = col(P.hair); c.fill();
rrect(c, tx0, ty - 3, Math.max(6, kx - tx0), 6, 3); c.fillStyle = col(P.acc); c.fill();
add(c, true); glow(c, P.sAcc, kx, ty, 30, 0.7); add(c, false);
circle(c, kx, ty, 7.5); c.fillStyle = col(P.bg); c.fill(); c.strokeStyle = col(P.acc); c.lineWidth = 2.5; c.stroke();
label(c, 'optimism weight ξₒ starts at 0 and grows linearly during training', (tx0 + tx1) / 2, ty + 22, { align: 'center', size: 11 });
if (fade > 0) { c.globalAlpha = fade; c.drawImage(d.bgc, 0, 0, d.W, d.H); c.globalAlpha = 1; }
};
d.still = function () { xi = 0.5; fade = 0; drops = []; ly2 = null; hud(); d.draw(); };
d.act = function (a, btn) { kl = !kl; btn.textContent = kl ? 'Hide the KL constraint' : 'Compare with a KL constraint'; };
function onTrack(p) { return geo && Math.abs(p[1] - geo.ty) < 18 && p[0] > geo.tx0 - 16 && p[0] < geo.tx1 + 16; }
function seek(p) { xi = clamp((p[0] - geo.tx0) / (geo.tx1 - geo.tx0), 0, 1); phase = xi >= 1 ? 1 : 0; pt = 0; fade = 0; idle = 0; hud(); }
d.cv.addEventListener('pointerdown', function (e) {
var p = d.pt(e);
if (!onTrack(p)) return;
drag = true; d.cv.setPointerCapture(e.pointerId); e.preventDefault(); seek(p);
if (!d.run) d.paint();
});
d.cv.addEventListener('pointermove', function (e) {
var p = d.pt(e);
if (drag) { seek(p); if (!d.run) d.paint(); }
else d.cv.style.cursor = onTrack(p) ? 'ew-resize' : '';
});
function up() { if (drag) { drag = false; idle = 0; } }
d.cv.addEventListener('pointerup', up);
d.cv.addEventListener('pointercancel', up);
hud();
});
/* ================================================================
   4. Uncertainty: a live prediction interval through a shift
   ================================================================ */
demo('demo-uq', function (d) {
var r = rng(5), NW = 70, TICK = 0.16, acc = 0, n = 0, pts = [], R = [], alpha = 0.1;
var shift = false, left = 0, spans = [], auto = 5, touched = false, VN = NW, btn = d.el.querySelector('[data-act="shift"]');
d.layout = function () { VN = d.W < 480 ? 46 : NW; };
for (var i = 0; i < 40; i++) R.push(Math.abs(gauss(r) * 0.08));
function mean(k) { return 0.5 * Math.sin(k / 7) + 0.22 * Math.sin(k / 2.9 + 1); }
function quant(arr, lev) {
if (lev >= 1) return Math.max.apply(null, arr);
var s = arr.slice().sort(function (x, y) { return x - y; });
return s[clamp(Math.ceil(lev * s.length) - 1, 0, s.length - 1)];
}
function setShift(on) {
shift = on; left = on ? 70 : 0;
if (on) spans.push({ a: n, b: -1 });
else if (spans.length && spans[spans.length - 1].b < 0) spans[spans.length - 1].b = n;
if (btn) btn.textContent = on ? 'End the shift' : 'Shift the data';
}
function tick() {
var m = mean(n), q = quant(R.slice(-40), 1 - alpha), y = m + gauss(r) * (shift ? 0.27 : 0.08), miss = Math.abs(y - m) > q;
pts.push({ n: n, m: m, y: y, q: q, miss: miss, age: 0 });
if (pts.length > NW + 2) pts.shift();
R.push(Math.abs(y - m)); if (R.length > 120) R.shift();
/* adaptive conformal inference: widen after a miss, narrow slowly after a hit */
alpha = clamp(alpha + 0.05 * (0.1 - (miss ? 1 : 0)), 0, 0.5);
spans = spans.filter(function (s) { return s.b < 0 || s.b > n - NW - 2; });
n++;
if (shift && --left <= 0) setShift(false);
}
function hud() {
var w = pts.slice(-20), cov = w.length ? Math.round(100 * w.filter(function (p) { return !p.miss; }).length / w.length) : 100;
d.setHud('coverage, last 20 points <b>' + cov + '%</b> &nbsp;&middot;&nbsp; target 90%');
}
for (i = 0; i < 160; i++) tick();
pts.forEach(function (p) { p.age = 1; });
function X(k) { return d.W - 26 - (n - 1 - k + acc / TICK) * ((d.W - 34) / (VN - 1)); }
function Y(v) { return d.H * 0.47 - v * d.H * 0.29; }
d.step = function (dt) {
acc += dt;
while (acc >= TICK) { acc -= TICK; tick(); }
pts.forEach(function (p) { p.age += dt; });
if (!touched && !shift) { auto -= dt; if (auto <= 0) { setShift(true); auto = 14; } }
hud();
};
d.draw = function () {
var c = d.ctx, k, p, x, y, s;
d.clear();
c.save(); c.beginPath(); c.rect(0, 0, d.W, d.H - 24); c.clip();
/* shaded shift periods */
spans.forEach(function (sp) {
var x0 = Math.max(0, X(sp.a - 0.5)), x1 = sp.b < 0 ? d.W : X(sp.b - 0.5);
if (x1 <= 0) return;
c.fillStyle = col(P.warn, 0.09); c.fillRect(x0, 0, x1 - x0, d.H);
c.fillStyle = col(P.warn, 0.7); c.fillRect(x0, 0, 1, d.H);
var sl = sp.b < 0 ? 'data shifted' : 'shift';
c.font = '400 11.5px ' + FONT;
if (x0 + 14 + c.measureText(sl).width < d.W) label(c, sl, x0 + 7, 18, { size: 11.5, color: P.t1 });
else label(c, sl, x0 - 7, 18, { size: 11.5, color: P.t1, align: 'right' });
});
/* 90% interval */
c.beginPath();
pts.forEach(function (q, j) { var xx = X(q.n), yy = Y(q.m + q.q); if (j) c.lineTo(xx, yy); else c.moveTo(xx, yy); });
for (k = pts.length - 1; k >= 0; k--) c.lineTo(X(pts[k].n), Y(pts[k].m - pts[k].q));
c.closePath(); c.fillStyle = col(P.acc, P.dark ? 0.22 : 0.24); c.fill();
c.strokeStyle = col(P.acc, 0.5); c.lineWidth = 1; c.stroke();
/* prediction, with a soft glow */
c.beginPath();
pts.forEach(function (q, j) { var xx = X(q.n), yy = Y(q.m); if (j) c.lineTo(xx, yy); else c.moveTo(xx, yy); });
c.lineJoin = 'round';
add(c, true); c.strokeStyle = col(P.acc, 0.22); c.lineWidth = 7; c.stroke(); add(c, false);
c.strokeStyle = col(P.acc); c.lineWidth = 2; c.stroke();
/* observations */
add(c, true);
for (k = 0; k < pts.length; k++) {
p = pts[k]; x = X(p.n); y = Y(p.y); s = Math.min(1, p.age / 0.18 + 0.2);
if (p.miss) {
glow(c, P.sWarn, x, y, 26 * s, 0.75);
if (p.age < 0.8) { c.strokeStyle = col(P.warn, 1 - p.age / 0.8); c.lineWidth = 2; circle(c, x, y, 5 + p.age * 30); c.stroke(); }
} else glow(c, P.sMut, x, y, 12 * s, 0.45);
}
add(c, false);
for (k = 0; k < pts.length; k++) {
p = pts[k]; x = X(p.n); y = Y(p.y); s = Math.min(1, p.age / 0.18 + 0.2);
if (p.miss) {
circle(c, x, y, 6.5 * s); c.fillStyle = col(P.bg); c.fill();
c.strokeStyle = col(P.warn); c.lineWidth = 2; circle(c, x, y, 4.5 * s); c.stroke();
} else { circle(c, x, y, 2.8 * s); c.fillStyle = col(P.mut); c.fill(); }
}
c.restore();
/* legend */
var ly = d.H - 9;
circle(c, 18, ly - 4, 2.8); c.fillStyle = col(P.mut); c.fill();
var w1 = label(c, 'covered', 26, ly, { size: 11 });
c.strokeStyle = col(P.warn); c.lineWidth = 2; circle(c, 44 + w1, ly - 4, 4); c.stroke();
var w2 = label(c, 'missed', 53 + w1, ly, { size: 11 });
c.fillStyle = col(P.acc, 0.35); c.fillRect(71 + w1 + w2, ly - 9, 18, 10);
c.fillStyle = col(P.acc); c.fillRect(71 + w1 + w2, ly - 4.5, 18, 2);
label(c, '90% prediction interval', 95 + w1 + w2, ly, { size: 11 });
};
d.still = function () { d.draw(); };
d.act = function () { touched = true; setShift(!shift); };
(function preset() {
if (!REDUCE) return;
pts = []; spans = []; n = 0;
for (var j = 0; j < NW; j++) { if (j === 30) setShift(true); tick(); }
if (shift) setShift(false);
pts.forEach(function (p) { p.age = 1; });
})();
hud();
});
var rt;
window.addEventListener('resize', function () {
clearTimeout(rt);
rt = setTimeout(function () { demos.forEach(function (d) { d.size(); d.paint(); }); }, 150);
});
if ('MutationObserver' in window) {
new MutationObserver(function () { palette(); demos.forEach(function (d) { if (d.W) { makeBg(d); d.paint(); } }); })
.observe(DOC, { attributes: true, attributeFilter: ['data-theme'] });
}
})();
</script>
