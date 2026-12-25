---
layout: project-custom
order: 4
title: "Competition Glider Design & Build"
category: "Aerospace"
org: "MAE 3050 — Introduction to Aeronautics"
role: "Member — 3-person team"
date_range: "October – December 2026"
tools:
  - "Fusion 360"
  - "XFLR5"
  - "Laser Cutting"
tags:
  - "Aerospace"
  - "Fusion 360"
  - "XFLR5"
  - "Laser Cutting"
description: >-
  A 1.5 m balsa and spruce glider built to stay airborne as long as possible over 20 meters.
  Laser-cut ribs with 57% of the material removed, stability checked in XFLR5, and a straight
  flight of about 6 seconds.
card_image: /assets/images/cards/glider.jpg
card_image_alt: "Completed glider with a yellow tissue-covered wing resting on its launcher"
card_image_fit: cover
card_image_position: "50% 50%"
card_description: "A 1.5 m balsa and spruce glider that flew straight for about 6 seconds."
featured: true
featured_order: 2
---

<!-- ── PROBLEM ──────────────────────────────────── -->
<section class="proj-section">
  <p class="section-eyebrow r">The Challenge</p>
  <h2 class="section-heading r">Stay in the air as long as possible before crossing 20 meters</h2>
  <p class="problem-text r" style="margin-bottom: 1.75rem;">
    The task was to design and build an unpowered wooden glider, launch it from an upper floor of Cornell's
    Duffield Hall, and keep it flying as long as possible before it crossed a 20-meter line. Because only the time
    before the line mattered, a long, fast glide didn't help. We wanted a light glider that
    <strong>flew slowly and stayed stable</strong>, built from balsa, spruce, and tissue paper with a
    1.5 m limit on wingspan. I did all of the CAD and some of the early sizing calculations, and the three of us built it together.
  </p>
  <div class="proj-img-wrap r">
    <video class="proj-img" src="/assets/images/glider/flight-2.mp4" poster="/assets/images/glider/flight-2-poster.jpg" controls muted playsinline preload="metadata" aria-label="Video of the glider's second competition flight"></video>
    <p class="proj-img-caption">Second competition flight: straight and stable, about 6 seconds from release to touchdown</p>
  </div>
</section>

<!-- ── ITERATION ──────────────────────────────────── -->
<section class="proj-section">
  <p class="section-eyebrow r">Design Iteration</p>
  <h2 class="section-heading r">Three versions, two builds</h2>
  <div class="proto-list">

    <div class="proto-card r">
      <div class="proto-header">
        <span class="proto-num">V1</span>
        <div>
          <p class="proto-name">Two-spar wing</p>
          <p class="proto-change">CAD only</p>
        </div>
      </div>
      <p class="proto-desc">The first concept used two spars, seven solid ribs, and a short nose. The project constraints changed before we built it, so I reworked the design around a single spar.</p>
      <img class="proj-img" src="/assets/images/glider/cad-original.png" alt="CAD model of the original two-spar glider with seven solid ribs" loading="lazy">
    </div>

    <div class="proto-card r">
      <div class="proto-header">
        <span class="proto-num">V2</span>
        <div>
          <p class="proto-name">First build</p>
          <p class="proto-change">Single spar, round lightening holes, hand-cut tail</p>
        </div>
      </div>
      <p class="proto-desc">Removing a spar saved weight, and the longer wingspan called for more ribs. We laser cut the ribs, cut the tail by hand, and covered the wing in tissue.</p>
      <div class="img-gallery">
        <div class="img-slot has-img">
          <img src="/assets/images/glider/first-build-frame.jpg" alt="Uncovered wing frame with ribs on a single spruce spar" loading="lazy">
          <p class="img-caption">Ribs on the single spruce spar</p>
        </div>
        <div class="img-slot has-img">
          <img src="/assets/images/glider/tail-cutting.jpg" alt="Cutting the balsa tail with a hobby knife" loading="lazy">
          <p class="img-caption">Cutting the tail by hand</p>
        </div>
      </div>
      <div style="margin-top: 1rem;">
        <img class="proj-img" src="/assets/images/glider/first-build-complete.jpg" alt="Completed first glider with yellow tissue-covered wing" loading="lazy">
        <p class="proj-img-caption">First completed glider, resting on the launcher</p>
      </div>
    </div>

    <div class="proto-card r">
      <div class="proto-header">
        <span class="proto-num">V3</span>
        <div>
          <p class="proto-name">Competition glider</p>
          <p class="proto-change">Larger cutouts, reinforced wing joint, laser-cut tail</p>
        </div>
      </div>
      <p class="proto-desc">I replaced the round holes with larger shaped cutouts, taking out 57% of the material in each main rib. The two end ribs stayed solid so the tissue had a firm edge to wrap and glue to. Laser-cut supports give the wing more glue area where it meets the fuselage.</p>
      <img class="proj-img" src="/assets/images/glider/cad-final.png" alt="CAD model of the final single-spar glider with 16 ribs" loading="lazy">
      <div style="margin-top: 1rem;">
        <img class="proj-img" src="/assets/images/glider/rib-comparison.png" alt="Solid end rib above a main rib with shaped cutouts" loading="lazy">
        <p class="proj-img-caption">Solid end rib (top) and main rib with 57% of the material removed (bottom)</p>
      </div>
      <div class="img-gallery" style="margin-top: 1rem;">
        <div class="img-slot has-img">
          <img src="/assets/images/glider/wing-joint.png" alt="CAD close-up of the support pieces joining wing and fuselage" loading="lazy">
          <p class="img-caption">Supports where the wing meets the fuselage</p>
        </div>
        <div class="img-slot has-img">
          <img src="/assets/images/glider/laser-layout.png" alt="Laser cutting layout for ribs and wing supports" loading="lazy" style="object-fit: contain; background: #fff;">
          <p class="img-caption">Laser-cut layout for the ribs and supports</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ── ANALYSIS ──────────────────────────────────── -->
<section class="proj-section">
  <p class="section-eyebrow r">Analysis</p>
  <h2 class="section-heading r">Sizing for slow, stable flight</h2>
  <ul class="phase-bullets">
    <li class="r"><strong>Airfoil:</strong> compared lift and drag polars in XFLR5 and chose the NACA 4412, whose nearly flat underside is also easier to cover in tissue without sagging</li>
    <li class="r"><strong>Wing:</strong> used the full 1.5 m span with a 0.178 m chord (aspect ratio 8.4), sized for a 4 m/s flight speed</li>
    <li class="r"><strong>Stability:</strong> used XFLR5 to place the wing and tail, for a design static margin of about 10%</li>
    <li class="r"><strong>Balance:</strong> kept the full 5 ft spruce stick as the fuselage, so a small amount of clay on the long nose could set the center of gravity</li>
  </ul>
</section>

<!-- ── FLIGHT TEST ──────────────────────────────────── -->
<section class="proj-section">
  <p class="section-eyebrow r">Competition</p>
  <h2 class="section-heading r">Two flights, one fix in between</h2>
  <p class="problem-text r" style="margin-bottom: 1.75rem;">
    The first flight <strong>veered to the right</strong>, possibly because the tape on the wing left it
    unbalanced. We repaired the damage and evened out the weight as we taped. The second flight
    <strong>stayed straight and stable</strong> and landed about 6 seconds after release, compared with our 5.2-second design estimate.
  </p>
  <div class="proj-img-wrap r" style="max-width: 460px; margin-left: auto; margin-right: auto;">
    <video class="proj-img" src="/assets/images/glider/flight-1.mp4" poster="/assets/images/glider/flight-1-poster.jpg" controls muted playsinline preload="metadata" aria-label="Video of the glider's first competition flight"></video>
    <p class="proj-img-caption">First flight: the glider banks and turns right</p>
  </div>
  <div class="results-grid">
    <div class="result-card r">
      <p class="result-stat">~6 s</p>
      <p class="result-label">Best Flight</p>
      <p class="result-detail">Release to touchdown, timed from video</p>
    </div>
    <div class="result-card r">
      <p class="result-stat">57%</p>
      <p class="result-label">Lighter Ribs</p>
      <p class="result-detail">Main ribs compared with the solid version</p>
    </div>
    <div class="result-card r">
      <p class="result-stat">1.5 m</p>
      <p class="result-label">Wingspan</p>
      <p class="result-detail">The maximum allowed, carried on a single spar</p>
    </div>
  </div>
</section>

<!-- ── REFLECTION ──────────────────────────────────── -->
<section class="proj-section">
  <p class="section-eyebrow r">Reflection</p>
  <h2 class="section-heading r">What I took away</h2>
  <ul class="reflection-list">
    <li class="r"><span class="reflection-bullet"><svg width="10" height="10" viewBox="0 0 10 10" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polyline points="2 5 4.2 7.2 8 3"></polyline></svg></span><span><strong>Balance mattered as much as the design.</strong> Too much nose weight and the glider would dive; too little and it would pitch up and stall. A few strips of tape may have been enough to turn the first flight.</span></li>
    <li class="r"><span class="reflection-bullet"><svg width="10" height="10" viewBox="0 0 10 10" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polyline points="2 5 4.2 7.2 8 3"></polyline></svg></span><span><strong>A long fuselage was a cheap way to balance.</strong> The longer lever arm meant we could trim the glider without adding much weight to the nose.</span></li>
    <li class="r"><span class="reflection-bullet"><svg width="10" height="10" viewBox="0 0 10 10" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polyline points="2 5 4.2 7.2 8 3"></polyline></svg></span><span><strong>Next time, I'd slow it down further.</strong> More lift and drag would keep it up longer before the line, as long as it stays clear of stall.</span></li>
  </ul>
</section>

<!-- ── BACK BUTTON ──────────────────────────────────── -->
<div class="proj-footer-nav r">
  <a href="/projects/" class="btn btn-ghost">
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="15 18 9 12 15 6"></polyline></svg>
    Back to Projects
  </a>
</div>
