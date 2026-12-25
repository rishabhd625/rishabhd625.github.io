---
layout: project-custom
order: 2
title: "Portable Car Lift"
category: "Assistive Technology"
org: "Cornell Assistive Technologies"
role: "Subteam Lead — 5-person team"
date_range: "March 2026 – Present"
status: "In Progress"
tools:
  - "Team Leadership"
  - "Prototyping"
  - "Mechanism Design"
tags:
  - "In Progress"
  - "Assistive Tech"
  - "Fusion 360"
  - "DFM / DFA"
description: >-
  A portable scissor lift that raises people to car seat height. First prototype built;
  custom lightweight version now in CAD.
card_image: /assets/images/cards/car-lift.jpg
card_image_alt: "CAD render of the raised scissor lift with a slatted platform and a linear actuator in the base"
card_image_fit: cover
card_image_position: "50% 50%"
card_description: "A portable scissor lift that raises people to car seat height. First prototype built; custom lightweight version now in CAD."
featured: true
featured_order: 4
---

<!-- ── PROBLEM ──────────────────────────────────── -->
<section class="proj-section">
  <p class="section-eyebrow r">The Problem</p>
  <h2 class="section-heading r">Getting into a car shouldn't depend on being lifted</h2>
  <p class="problem-text r" style="margin-bottom: 1.75rem;">
    For people with limited mobility, strength, or balance, whether from a long-term condition or recovery from
    something like hip surgery, <strong>getting up into a car seat is a real barrier</strong>. It takes leg lift,
    weight-bearing, and balance all at once. That raises the risk of a fall, strains caregivers, and costs people their independence.
  </p>
  <div class="proto-stats r">
    <div class="proto-stat"><p class="proto-stat-num">250+ lb</p><p class="proto-stat-label">Target Capacity</p></div>
    <div class="proto-stat"><p class="proto-stat-num">~30 lb</p><p class="proto-stat-label">Target Weight</p></div>
    <div class="proto-stat"><p class="proto-stat-num">14–26 in.</p><p class="proto-stat-label">Powered Lift Range</p></div>
  </div>
</section>

<!-- ── GAP IN EXISTING SOLUTIONS ──────────────────────────────────── -->
<section class="proj-section">
  <p class="section-eyebrow r">Gap in Existing Solutions</p>
  <h2 class="section-heading r">Two extremes, little in between</h2>
  <div class="gap-spectrum r">
    <div class="gap-extreme">
      <img class="gap-extreme-img" src="/assets/images/car-lift/adaptedstep.png" alt="Adapted step example" loading="lazy">
      <div class="gap-extreme-body">
        <p class="gap-extreme-label">Existing Option A</p>
        <p class="gap-extreme-name">Adjustable Steps</p>
        <p class="gap-extreme-desc">Lower the entry point, but the user still has to lift a leg and step up under their own power.</p>
        <span class="gap-extreme-flaw">✕ Still requires leg lift</span>
      </div>
    </div>
    <div class="gap-middle">
      <p class="gap-middle-label">Our Approach</p>
      <p class="gap-middle-name">Portable<br>Scissor Lift</p>
      <span class="gap-middle-badge">⟵ The gap we're filling ⟶</span>
    </div>
    <div class="gap-extreme">
      <img class="gap-extreme-img" src="/assets/images/car-lift/bodysling.png" alt="Body sling example" loading="lazy">
      <div class="gap-extreme-body">
        <p class="gap-extreme-label">Existing Option B</p>
        <p class="gap-extreme-name">Body Slings</p>
        <p class="gap-extreme-desc">Work for full transfers, but a caregiver has to run them and they aren't designed for everyday personal use.</p>
        <span class="gap-extreme-flaw">✕ Fully caregiver-operated</span>
      </div>
    </div>
  </div>
  <p class="problem-text r">
    We're designing for the middle: a portable lift that raises the user to car seat height, so nobody has to do the lifting by hand.
  </p>
</section>

<!-- ── CONCEPT ──────────────────────────────────── -->
<section class="proj-section">
  <p class="section-eyebrow r">Early Concept</p>
  <h2 class="section-heading r">A scissor lift that folds down for transport</h2>
  <div class="proj-img-wrap r">
    <img class="proj-img" src="/assets/images/car-lift/scissorlift-diagram.png" alt="Scissor lift concept diagram with labeled components" loading="lazy">
    <p class="proj-img-caption">Early concept: raise the user to seat height, then transfer sideways into the car</p>
  </div>
</section>

<!-- ── PROTOTYPE ──────────────────────────────────── -->
<section class="proj-section">
  <div class="phase-header r">
    <span class="phase-num">Prototype 1</span>
    <h2 class="phase-name">Learning from a simple build first</h2>
  </div>
  <p class="problem-text r" style="margin-bottom: 1.75rem;">
    Without one specific user to design around, our requirements were too open-ended. Instead of starting with a custom lift,
    we mounted an <strong>off-the-shelf electric chair lift</strong> on a wooden platform we designed and built. Team members sat on it to
    see how the lift felt in use. It was a cheap way to study the problem without solving the actuation first, and it gave the team shop experience.
  </p>
  <div class="img-gallery" style="grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));">
    <div class="img-slot has-img r" style="aspect-ratio: 4 / 5;">
      <img src="/assets/images/car-lift/prototype-chair-mount.jpg" alt="Chair lift base mounted to the wooden platform" loading="lazy">
      <p class="img-caption">Chair lift mounted to the platform</p>
    </div>
    <div class="img-slot has-img r" style="aspect-ratio: 4 / 5;">
      <img src="/assets/images/car-lift/prototype-platform-load.jpg" alt="Person standing on the wooden platform on its folding legs" loading="lazy">
      <p class="img-caption">Platform holding a team member</p>
    </div>
    <div class="img-slot has-img r" style="aspect-ratio: 4 / 5;">
      <img src="/assets/images/car-lift/prototype-at-car.jpg" alt="Prototype in a parking lot next to a car" loading="lazy">
      <p class="img-caption">Checking the fit beside a car</p>
    </div>
  </div>
  <div style="margin-top: 1rem;" class="r">
    <img class="proj-img" src="/assets/images/car-lift/prototype-folding-legs.jpg" alt="Underside of the platform with folding legs and swiveling feet" loading="lazy">
    <p class="proj-img-caption">Underside: folding legs with swiveling, leveling feet for uneven ground</p>
  </div>
  <div class="callout-box r">
    <p class="callout-eyebrow">What it taught us</p>
    <p class="callout-title">An off-the-shelf lift wouldn't work</p>
    <p class="callout-text">The prototype was <strong>too heavy to be portable</strong>, and there was <strong>limited space</strong> for both the lift and the person. Both findings pointed to a custom design.</p>
  </div>
</section>

<!-- ── CURRENT DESIGN ──────────────────────────────────── -->
<section class="proj-section">
  <div class="phase-header r">
    <span class="phase-num">Current Design</span>
    <h2 class="phase-name">A custom lift, designed around weight</h2>
  </div>
  <p class="problem-text r" style="margin-bottom: 1.75rem;">
    The new design keeps the scissor lift but replaces the purchased chair and wooden platform. A
    <strong>linear actuator</strong> pushes the base rod along a C-channel, which raises the scissor arms. The structure uses standard aluminum stock in place of wood to bring the weight down.
  </p>
  <div class="proj-img-wrap r" style="max-width: 460px; margin: 0 auto 2rem;">
    <img class="proj-img" src="/assets/images/car-lift/cad-full-assembly-light.png" alt="CAD of the raised scissor lift with a slatted platform and a linear actuator in the base" loading="lazy">
    <p class="proj-img-caption">CAD of the custom lift, raised</p>
  </div>

  <div class="callout-box r">
    <p class="callout-eyebrow">Key Design Decision</p>
    <p class="callout-title">Only power the part of the lift that carries someone</p>
    <p class="callout-text">Going from flat to 26 inches would take a long actuator stroke. But nobody sits on the lift until it reaches about 14 inches, so the actuator doesn't need to cover that part. We added a <strong>sliding connection</strong> that lets a caregiver raise the empty lift by hand to sitting height and lock it in. The actuator then handles only the loaded range, from 14 to 26 inches, which cuts its required stroke from about 7 inches to 4.</p>
  </div>
  <div class="proj-img-wrap r" style="max-width: 460px; margin: 0 auto 2rem;">
    <img class="proj-img" src="/assets/images/car-lift/cad-sliding-part.png" alt="CAD of the sliding connection part" loading="lazy">
    <p class="proj-img-caption">Sliding connection between the actuator and the lift</p>
  </div>
  <div class="proj-img-wrap r">
    <img class="proj-img" src="/assets/images/car-lift/cad-base.png" alt="CAD of the slatted base with the linear actuator" loading="lazy">
    <p class="proj-img-caption">Spaced base slats save weight and are easier to manufacture</p>
  </div>
</section>

<!-- ── MY ROLE ──────────────────────────────────── -->
<section class="proj-section">
  <p class="section-eyebrow r">My Role</p>
  <h2 class="section-heading r">Leading the team from prototype to custom design</h2>
  <div class="role-grid">
    <div class="role-card r">
      <div class="role-icon">👥</div>
      <p class="role-name">Team Lead</p>
      <ul class="role-bullets">
        <li>Lead a 5-person engineering team, whose members did most of the CAD</li>
        <li>Plan the timeline, delegate work, and run design reviews</li>
      </ul>
    </div>
    <div class="role-card r">
      <div class="role-icon">⚙️</div>
      <p class="role-name">Design Support</p>
      <ul class="role-bullets">
        <li>Work closely with members on their CAD and help them through design problems</li>
        <li>Guide decisions on the mechanism, materials, and dimensions to balance strength and weight</li>
      </ul>
    </div>
    <div class="role-card r">
      <div class="role-icon">🗣️</div>
      <p class="role-name">User Research</p>
      <ul class="role-bullets">
        <li>Gathered feedback from therapists and other experts</li>
        <li>Turned it into design requirements</li>
      </ul>
    </div>
  </div>
</section>

<!-- ── REFLECTION ──────────────────────────────────── -->
<section class="proj-section">
  <p class="section-eyebrow r">Reflection</p>
  <h2 class="section-heading r">What I've learned so far</h2>
  <ul class="reflection-list">
    <li class="r"><span class="reflection-bullet"><svg width="10" height="10" viewBox="0 0 10 10" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polyline points="2 5 4.2 7.2 8 3"></polyline></svg></span><span><strong>A rough prototype can narrow a vague problem.</strong> Building something simple showed us which constraints mattered most: weight and space.</span></li>
    <li class="r"><span class="reflection-bullet"><svg width="10" height="10" viewBox="0 0 10 10" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polyline points="2 5 4.2 7.2 8 3"></polyline></svg></span><span><strong>Organization keeps a team moving.</strong> Clear planning means nobody is stuck waiting, but the plan also has to adapt to people's needs and outside factors.</span></li>
    <li class="r"><span class="reflection-bullet"><svg width="10" height="10" viewBox="0 0 10 10" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polyline points="2 5 4.2 7.2 8 3"></polyline></svg></span><span><strong>Leading means balancing flexibility and accountability.</strong> I'm still working on when to be lenient and when to be strict.</span></li>
  </ul>
</section>

<!-- ── NEXT STEPS ──────────────────────────────────── -->
<section class="proj-section">
  <p class="section-eyebrow r">Next Steps</p>
  <h2 class="section-heading r">Where this is headed</h2>
  <ul class="next-steps-list">
    <li class="r"><span class="step-bullet">01</span>Finish the full CAD assembly, including the seat.</li>
    <li class="r"><span class="step-bullet">02</span>Run structural and stability analysis under load.</li>
    <li class="r"><span class="step-bullet">03</span>Manufacture the custom lift in house.</li>
    <li class="r"><span class="step-bullet">04</span>Test it at a car and get feedback on comfort, usability, and trust.</li>
  </ul>
</section>

<!-- ── BACK BUTTON ──────────────────────────────────── -->
<div class="proj-footer-nav r">
  <a href="/projects/" class="btn btn-ghost">
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="15 18 9 12 15 6"></polyline></svg>
    Back to Projects
  </a>
</div>
