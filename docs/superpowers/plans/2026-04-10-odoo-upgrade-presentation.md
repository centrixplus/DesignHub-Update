# Odoo v13→v19 Upgrade Presentation — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-file HTML presentation (14 slides) for Design Hub's top management showcasing the business value of upgrading from Odoo v13 to v19.

**Architecture:** Single self-contained HTML file with embedded CSS and JS. Slide-based navigation using CSS transforms. No frameworks — vanilla HTML/CSS/JS only. Google Fonts (Inter) loaded via CDN as the only external dependency.

**Tech Stack:** HTML5, CSS3 (custom properties, flexbox, grid, transitions), vanilla JavaScript

**Spec:** `docs/superpowers/specs/2026-04-10-odoo-upgrade-presentation-design.md`

---

## File Structure

- **Create:** `presentation.html` — the single deliverable file containing all slides, styles, and navigation logic

---

### Task 1: HTML Skeleton + CSS Foundation + Navigation JS

**Files:**
- Create: `presentation.html`

This task creates the complete file with all structural scaffolding, the full CSS design system, and navigation logic — but with only placeholder content in slides (just titles). Subsequent tasks fill in slide content one by one.

- [ ] **Step 1: Create `presentation.html` with full skeleton**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Design Hub — Odoo v13 to v19 Upgrade Proposal</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        /* ===== RESET & BASE ===== */
        *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
        html { font-size: 16px; scroll-behavior: smooth; }
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: #0A1628;
            color: #B8C4D4;
            overflow: hidden;
            height: 100vh;
            width: 100vw;
        }

        /* ===== CSS CUSTOM PROPERTIES ===== */
        :root {
            --bg-primary: #0A1628;
            --bg-secondary: #132240;
            --bg-card: #1A2D4A;
            --accent: #C9A84C;
            --accent-light: #E0C872;
            --text-primary: #FFFFFF;
            --text-secondary: #B8C4D4;
            --text-muted: #7A8BA3;
            --positive: #4CAF7C;
            --positive-bg: rgba(76, 175, 124, 0.1);
            --positive-border: rgba(76, 175, 124, 0.3);
            --negative: #C75B5B;
            --negative-bg: rgba(199, 91, 91, 0.1);
            --negative-border: rgba(199, 91, 91, 0.3);
            --transition-speed: 0.5s;
        }

        /* ===== SLIDE CONTAINER ===== */
        .slides-wrapper {
            display: flex;
            width: 100vw;
            height: 100vh;
            transition: transform var(--transition-speed) cubic-bezier(0.4, 0, 0.2, 1);
        }
        .slide {
            min-width: 100vw;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 60px 80px;
            position: relative;
        }

        /* ===== TYPOGRAPHY ===== */
        h1 {
            font-size: 3rem;
            font-weight: 700;
            color: var(--text-primary);
            line-height: 1.2;
            margin-bottom: 16px;
        }
        h2 {
            font-size: 2.2rem;
            font-weight: 600;
            color: var(--text-primary);
            line-height: 1.3;
            margin-bottom: 12px;
        }
        h3 {
            font-size: 1.4rem;
            font-weight: 600;
            color: var(--accent);
            line-height: 1.4;
            margin-bottom: 8px;
        }
        p {
            font-size: 1.1rem;
            line-height: 1.7;
            color: var(--text-secondary);
        }
        .subtitle {
            font-size: 1.3rem;
            color: var(--accent);
            font-weight: 400;
            letter-spacing: 0.5px;
        }
        .big-statement {
            font-size: 1.8rem;
            font-weight: 300;
            color: var(--text-primary);
            text-align: center;
            max-width: 800px;
            line-height: 1.5;
        }

        /* ===== CARDS ===== */
        .card {
            background: var(--bg-card);
            border: 1px solid rgba(255, 255, 255, 0.06);
            border-radius: 12px;
            padding: 28px 32px;
            transition: transform 0.3s ease;
        }
        .card:hover {
            transform: translateY(-2px);
        }
        .stat-card {
            text-align: center;
            padding: 32px 24px;
        }
        .stat-card .stat-number {
            font-size: 2.4rem;
            font-weight: 700;
            color: var(--accent);
            display: block;
            margin-bottom: 8px;
        }
        .stat-card .stat-label {
            font-size: 1rem;
            color: var(--text-secondary);
            font-weight: 400;
        }

        /* ===== LIMITATION CARDS (v13) ===== */
        .limitation-card {
            background: var(--negative-bg);
            border: 1px solid var(--negative-border);
            border-radius: 10px;
            padding: 20px 24px;
            display: flex;
            align-items: flex-start;
            gap: 16px;
        }
        .limitation-card .icon {
            color: var(--negative);
            font-size: 1.3rem;
            flex-shrink: 0;
            margin-top: 2px;
        }
        .limitation-card .text strong {
            color: var(--negative);
            display: block;
            margin-bottom: 4px;
            font-size: 1rem;
        }
        .limitation-card .text span {
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        /* ===== BEFORE / AFTER SPLIT LAYOUT ===== */
        .split-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            width: 100%;
            max-width: 1100px;
            margin-top: 24px;
        }
        .split-panel {
            display: flex;
            flex-direction: column;
            gap: 14px;
        }
        .split-panel-header {
            font-size: 0.85rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 2px;
            padding-bottom: 10px;
            margin-bottom: 4px;
        }
        .split-panel-header.before {
            color: var(--negative);
            border-bottom: 2px solid var(--negative-border);
        }
        .split-panel-header.after {
            color: var(--positive);
            border-bottom: 2px solid var(--positive-border);
        }
        .split-item {
            border-radius: 8px;
            padding: 16px 20px;
            font-size: 1rem;
            line-height: 1.5;
        }
        .split-item.before {
            background: var(--negative-bg);
            border: 1px solid var(--negative-border);
            color: var(--text-secondary);
        }
        .split-item.after {
            background: var(--positive-bg);
            border: 1px solid var(--positive-border);
            color: var(--text-secondary);
        }
        .bottom-line {
            margin-top: 20px;
            padding: 16px 24px;
            background: rgba(201, 168, 76, 0.08);
            border: 1px solid rgba(201, 168, 76, 0.2);
            border-radius: 8px;
            text-align: center;
            color: var(--accent-light);
            font-size: 1.05rem;
            font-weight: 500;
            max-width: 1100px;
            width: 100%;
        }

        /* ===== FEATURE ICON ===== */
        .feature-icon {
            width: 56px;
            height: 56px;
            border-radius: 14px;
            background: rgba(201, 168, 76, 0.1);
            border: 1px solid rgba(201, 168, 76, 0.25);
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 16px;
        }
        .feature-icon svg {
            width: 28px;
            height: 28px;
            stroke: var(--accent);
            fill: none;
            stroke-width: 1.5;
            stroke-linecap: round;
            stroke-linejoin: round;
        }

        /* ===== BADGE ===== */
        .badge-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 14px;
            justify-content: center;
            margin-top: 32px;
        }
        .badge {
            background: var(--bg-card);
            border: 1px solid rgba(201, 168, 76, 0.2);
            border-radius: 50px;
            padding: 12px 28px;
            font-size: 0.95rem;
            color: var(--accent-light);
            font-weight: 500;
        }

        /* ===== CHECKLIST ===== */
        .checklist {
            list-style: none;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
            max-width: 700px;
        }
        .checklist li {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 1.05rem;
            color: var(--text-secondary);
        }
        .checklist li .check {
            width: 22px;
            height: 22px;
            border-radius: 50%;
            background: var(--positive-bg);
            border: 1px solid var(--positive-border);
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }
        .checklist li .check svg {
            width: 12px;
            height: 12px;
            stroke: var(--positive);
            fill: none;
            stroke-width: 2.5;
        }

        /* ===== VALUE PROPOSITION CARDS ===== */
        .value-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 24px;
            max-width: 1000px;
            margin-top: 32px;
        }
        .value-card {
            background: var(--bg-card);
            border: 1px solid rgba(255, 255, 255, 0.06);
            border-radius: 12px;
            padding: 36px 28px;
            text-align: center;
        }
        .value-card h3 {
            color: var(--accent);
            margin-bottom: 12px;
        }
        .value-card p {
            font-size: 0.95rem;
            color: var(--text-muted);
        }

        /* ===== CTA SLIDE ===== */
        .cta-button {
            display: inline-block;
            margin-top: 32px;
            padding: 16px 48px;
            background: var(--accent);
            color: var(--bg-primary);
            font-size: 1.1rem;
            font-weight: 600;
            border-radius: 8px;
            text-decoration: none;
            transition: background 0.3s ease;
        }
        .cta-button:hover {
            background: var(--accent-light);
        }

        /* ===== NAVIGATION DOTS ===== */
        .nav-dots {
            position: fixed;
            bottom: 28px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 10px;
            z-index: 100;
        }
        .nav-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.15);
            cursor: pointer;
            transition: all 0.3s ease;
            border: none;
            padding: 0;
        }
        .nav-dot.active {
            background: var(--accent);
            box-shadow: 0 0 8px rgba(201, 168, 76, 0.4);
        }

        /* ===== FOOTER ===== */
        .slide-footer {
            position: absolute;
            bottom: 20px;
            left: 80px;
            right: 80px;
            display: flex;
            justify-content: space-between;
            font-size: 0.75rem;
            color: var(--text-muted);
            letter-spacing: 0.5px;
        }

        /* ===== GRID HELPERS ===== */
        .grid-3 {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 24px;
            max-width: 1000px;
            width: 100%;
            margin-top: 24px;
        }
        .grid-2 {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 16px;
            max-width: 900px;
            width: 100%;
        }
        .grid-3-2 {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 16px;
            max-width: 1000px;
            width: 100%;
        }

        /* ===== RESPONSIVE ===== */
        @media (max-width: 1024px) {
            .slide { padding: 40px 40px; }
            h1 { font-size: 2.2rem; }
            h2 { font-size: 1.8rem; }
            .split-container { grid-template-columns: 1fr; gap: 24px; }
            .grid-3, .value-grid { grid-template-columns: 1fr 1fr; }
            .checklist { grid-template-columns: 1fr; }
            .slide-footer { left: 40px; right: 40px; }
        }
        @media (max-width: 640px) {
            .slide { padding: 30px 24px; }
            h1 { font-size: 1.8rem; }
            h2 { font-size: 1.5rem; }
            .big-statement { font-size: 1.3rem; }
            .grid-3, .value-grid, .grid-2, .grid-3-2 { grid-template-columns: 1fr; }
            .badge-grid { flex-direction: column; align-items: center; }
            .slide-footer { left: 24px; right: 24px; }
        }
    </style>
</head>
<body>
    <div class="slides-wrapper" id="slidesWrapper">
        <!-- SLIDES GO HERE (Tasks 2-8) -->
    </div>

    <!-- Navigation Dots -->
    <div class="nav-dots" id="navDots"></div>

    <script>
        (function() {
            const wrapper = document.getElementById('slidesWrapper');
            const dotsContainer = document.getElementById('navDots');
            let current = 0;
            let slides;
            let totalSlides;

            function init() {
                slides = wrapper.querySelectorAll('.slide');
                totalSlides = slides.length;
                // Build dots
                dotsContainer.innerHTML = '';
                for (let i = 0; i < totalSlides; i++) {
                    const dot = document.createElement('button');
                    dot.className = 'nav-dot' + (i === 0 ? ' active' : '');
                    dot.setAttribute('aria-label', 'Go to slide ' + (i + 1));
                    dot.addEventListener('click', () => goTo(i));
                    dotsContainer.appendChild(dot);
                }
                // Add slide footers
                slides.forEach((slide, i) => {
                    if (slide.dataset.nofooter) return;
                    const footer = document.createElement('div');
                    footer.className = 'slide-footer';
                    footer.innerHTML = '<span>Prepared by Centrix Plus</span><span>' + (i + 1) + ' / ' + totalSlides + '</span>';
                    slide.appendChild(footer);
                });
            }

            function goTo(index) {
                if (index < 0 || index >= totalSlides) return;
                current = index;
                wrapper.style.transform = 'translateX(-' + (current * 100) + 'vw)';
                dotsContainer.querySelectorAll('.nav-dot').forEach((d, i) => {
                    d.classList.toggle('active', i === current);
                });
            }

            // Keyboard navigation
            document.addEventListener('keydown', function(e) {
                if (e.key === 'ArrowRight' || e.key === ' ') { e.preventDefault(); goTo(current + 1); }
                if (e.key === 'ArrowLeft') { e.preventDefault(); goTo(current - 1); }
            });

            // Click navigation
            document.addEventListener('click', function(e) {
                if (e.target.closest('.nav-dot') || e.target.closest('.cta-button')) return;
                const x = e.clientX;
                if (x > window.innerWidth * 0.5) goTo(current + 1);
                else goTo(current - 1);
            });

            // Touch/swipe support
            let touchStartX = 0;
            document.addEventListener('touchstart', function(e) { touchStartX = e.touches[0].clientX; });
            document.addEventListener('touchend', function(e) {
                const diff = touchStartX - e.changedTouches[0].clientX;
                if (Math.abs(diff) > 50) {
                    if (diff > 0) goTo(current + 1);
                    else goTo(current - 1);
                }
            });

            init();
        })();
    </script>
</body>
</html>
```

- [ ] **Step 2: Open in browser to verify**

Run: `open /Users/burhan/Documents/Claude/DesignHub/presentation.html`

Expected: Empty dark navy page with navigation dots at the bottom. Arrow keys and click navigation should work (though no visible slides yet).

---

### Task 2: Cover Slide + About Design Hub Slide

**Files:**
- Modify: `presentation.html` — insert slides 1-2 inside `<div class="slides-wrapper">`

- [ ] **Step 1: Add Slide 1 (Cover) and Slide 2 (About) HTML**

Insert as the first children of `.slides-wrapper`:

```html
<!-- SLIDE 1: COVER -->
<div class="slide" data-nofooter="true" style="background: linear-gradient(135deg, #0A1628 0%, #132240 50%, #0A1628 100%);">
    <div style="text-align: center;">
        <div style="font-size: 0.85rem; text-transform: uppercase; letter-spacing: 3px; color: var(--accent); margin-bottom: 40px;">Upgrade Proposal</div>
        <h1 style="font-size: 3.5rem; margin-bottom: 20px;">Transforming <span style="color: var(--accent);">Design Hub's</span> Operations</h1>
        <p class="subtitle" style="font-size: 1.4rem; margin-bottom: 60px;">Odoo v13 &rarr; v19</p>
        <div style="width: 60px; height: 2px; background: var(--accent); margin: 0 auto 60px;"></div>
        <div style="color: var(--text-muted); font-size: 0.9rem;">
            <div style="margin-bottom: 4px;">Prepared by <strong style="color: var(--text-secondary);">Centrix Plus</strong></div>
            <div>April 2026</div>
        </div>
    </div>
</div>

<!-- SLIDE 2: ABOUT DESIGN HUB -->
<div class="slide">
    <h2 style="margin-bottom: 8px;">We Understand Your Business</h2>
    <p style="max-width: 700px; text-align: center; margin-bottom: 40px;">Design Hub combines creative interior design with precision manufacturing — all under one roof.</p>
    <div class="grid-3">
        <div class="card stat-card">
            <span class="stat-number">55+</span>
            <span class="stat-label">Team Members</span>
        </div>
        <div class="card stat-card">
            <span class="stat-number" style="font-size: 1.6rem;">Design &rarr; Build</span>
            <span class="stat-label">Integrated Workflow</span>
        </div>
        <div class="card stat-card">
            <span class="stat-number" style="font-size: 1.6rem;">In-House</span>
            <span class="stat-label">Manufacturing Workshop</span>
        </div>
    </div>
</div>
```

- [ ] **Step 2: Open in browser to verify**

Run: `open /Users/burhan/Documents/Claude/DesignHub/presentation.html`

Expected: Cover slide with "Transforming Design Hub's Operations" headline, gold accent color. Click/arrow to slide 2 showing 3 stat cards. Navigation dots show 2 dots.

---

### Task 3: Challenge Slide + Opportunity Slide

**Files:**
- Modify: `presentation.html` — append slides 3-4 inside `.slides-wrapper`

- [ ] **Step 1: Add Slide 3 (Challenge) and Slide 4 (Opportunity) HTML**

Append after slide 2:

```html
<!-- SLIDE 3: THE CHALLENGE -->
<div class="slide">
    <h2 style="margin-bottom: 8px;">The Challenge</h2>
    <p style="text-align: center; margin-bottom: 32px;">Odoo v13 has served you well — but it's holding you back.</p>
    <div class="grid-2">
        <div class="limitation-card">
            <div class="icon">&#10007;</div>
            <div class="text">
                <strong>End of Life</strong>
                <span>No more security updates, bug fixes, or official support from Odoo</span>
            </div>
        </div>
        <div class="limitation-card">
            <div class="icon">&#10007;</div>
            <div class="text">
                <strong>No Shop Floor Module</strong>
                <span>Production tracking relies on manual processes, spreadsheets, or paper</span>
            </div>
        </div>
        <div class="limitation-card">
            <div class="icon">&#10007;</div>
            <div class="text">
                <strong>Basic Manufacturing</strong>
                <span>No multi-stage routing — you can't track operations like cutting, assembly, and finishing separately</span>
            </div>
        </div>
        <div class="limitation-card">
            <div class="icon">&#10007;</div>
            <div class="text">
                <strong>No Wastage Tracking</strong>
                <span>Material waste goes unaccounted — invisible cost leakage</span>
            </div>
        </div>
        <div class="limitation-card">
            <div class="icon">&#10007;</div>
            <div class="text">
                <strong>Limited Quality Control</strong>
                <span>QC is disconnected from production — no in-process checks or quality alerts</span>
            </div>
        </div>
        <div class="limitation-card">
            <div class="icon">&#10007;</div>
            <div class="text">
                <strong>Aging Interface</strong>
                <span>Not mobile or tablet friendly — unusable on the workshop floor</span>
            </div>
        </div>
    </div>
</div>

<!-- SLIDE 4: THE OPPORTUNITY -->
<div class="slide">
    <p class="big-statement" style="margin-bottom: 16px;"><span style="color: var(--accent); font-weight: 600;">6 major versions</span> of innovation</p>
    <p style="text-align: center; max-width: 600px; margin-bottom: 40px;">Odoo v19 is purpose-built for companies that design and manufacture — here's what's waiting for you.</p>
    <div class="badge-grid">
        <div class="badge">&#9881; Shop Floor</div>
        <div class="badge">&#9874; Advanced Manufacturing</div>
        <div class="badge">&#8644; Multi-Stage Production</div>
        <div class="badge">&#9851; Wastage Control</div>
        <div class="badge">&#10004; Quality Management</div>
        <div class="badge">&#9889; Modern Interface</div>
    </div>
</div>
```

- [ ] **Step 2: Open in browser to verify**

Expected: Slide 3 shows 6 red-tinted limitation cards in a 2-column grid. Slide 4 shows the big statement with badge pills. Total 4 dots in navigation.

---

### Task 4: Feature Slides — Shop Floor + Advanced Manufacturing

**Files:**
- Modify: `presentation.html` — append slides 5-6 inside `.slides-wrapper`

- [ ] **Step 1: Add Slide 5 (Shop Floor) and Slide 6 (Manufacturing) HTML**

Append after slide 4:

```html
<!-- SLIDE 5: SHOP FLOOR -->
<div class="slide">
    <div class="feature-icon">
        <svg viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg>
    </div>
    <h2>Shop Floor Module</h2>
    <div class="split-container">
        <div class="split-panel">
            <div class="split-panel-header before">With Odoo v13</div>
            <div class="split-item before">No dedicated shop floor interface — supervisors rely on spreadsheets or whiteboards</div>
            <div class="split-item before">Workers have no digital access to their assigned tasks</div>
            <div class="split-item before">Production status updates are delayed and error-prone</div>
        </div>
        <div class="split-panel">
            <div class="split-panel-header after">With Odoo v19</div>
            <div class="split-item after">Real-time production dashboard — live view of every workstation and work order</div>
            <div class="split-item after">Tablet-friendly interface lets workers check in, update progress, and log time</div>
            <div class="split-item after">Operators are assigned to work centers with clear task queues</div>
        </div>
    </div>
    <div class="bottom-line">Real-time visibility into every workstation — no more guessing</div>
</div>

<!-- SLIDE 6: ADVANCED MANUFACTURING -->
<div class="slide">
    <div class="feature-icon">
        <svg viewBox="0 0 24 24"><path d="M2 20h20M5 20V8l4-5h6l4 5v12"/><path d="M9 20v-5h6v5"/><line x1="9" y1="8" x2="15" y2="8"/><line x1="9" y1="11" x2="15" y2="11"/></svg>
    </div>
    <h2>Advanced Manufacturing</h2>
    <div class="split-container">
        <div class="split-panel">
            <div class="split-panel-header before">With Odoo v13</div>
            <div class="split-item before">Basic Bill of Materials with limited nesting capabilities</div>
            <div class="split-item before">Simple manufacturing orders — no work center capacity planning</div>
            <div class="split-item before">Limited production dashboards and reporting</div>
        </div>
        <div class="split-panel">
            <div class="split-panel-header after">With Odoo v19</div>
            <div class="split-item after">Enhanced BoM with multi-level structures, by-products, and flexible components</div>
            <div class="split-item after">Work center management with capacity planning and scheduling</div>
            <div class="split-item after">Manufacturing dashboards with real-time KPIs and analytics</div>
        </div>
    </div>
    <div class="bottom-line">Plan, execute, and monitor production from a single screen</div>
</div>
```

- [ ] **Step 2: Open in browser to verify**

Expected: Two feature slides with split Before/After layout. Left panels red-tinted, right panels green-tinted. Gold bottom-line statement below each.

---

### Task 5: Feature Slides — Multi-Stage + Wastage

**Files:**
- Modify: `presentation.html` — append slides 7-8 inside `.slides-wrapper`

- [ ] **Step 1: Add Slide 7 (Multi-Stage) and Slide 8 (Wastage) HTML**

Append after slide 6:

```html
<!-- SLIDE 7: MULTI-STAGE PRODUCTION -->
<div class="slide">
    <div class="feature-icon">
        <svg viewBox="0 0 24 24"><circle cx="5" cy="12" r="2"/><circle cx="12" cy="12" r="2"/><circle cx="19" cy="12" r="2"/><line x1="7" y1="12" x2="10" y2="12"/><line x1="14" y1="12" x2="17" y2="12"/></svg>
    </div>
    <h2>Multi-Stage Production</h2>
    <div class="split-container">
        <div class="split-panel">
            <div class="split-panel-header before">With Odoo v13</div>
            <div class="split-item before">Single-step production — no way to define routing between operations</div>
            <div class="split-item before">Cannot track progress at each manufacturing stage independently</div>
            <div class="split-item before">Bottlenecks are invisible until a deadline is missed</div>
        </div>
        <div class="split-panel">
            <div class="split-panel-header after">With Odoo v19</div>
            <div class="split-item after">Define complete routings: Cutting &rarr; Assembly &rarr; Finishing &rarr; Quality Check</div>
            <div class="split-item after">Each stage generates its own work order with time tracking and operator assignment</div>
            <div class="split-item after">Visual pipeline shows exactly where each production order stands</div>
        </div>
    </div>
    <div class="bottom-line">Track every step — from raw material to finished product</div>
</div>

<!-- SLIDE 8: WASTAGE & SCRAP -->
<div class="slide">
    <div class="feature-icon">
        <svg viewBox="0 0 24 24"><path d="M3 6h18M8 6V4h8v2"/><path d="M5 6v14a2 2 0 002 2h10a2 2 0 002-2V6"/><line x1="10" y1="11" x2="10" y2="17"/><line x1="14" y1="11" x2="14" y2="17"/></svg>
    </div>
    <h2>Wastage & Scrap Management</h2>
    <div class="split-container">
        <div class="split-panel">
            <div class="split-panel-header before">With Odoo v13</div>
            <div class="split-item before">No structured waste tracking — material losses are absorbed silently</div>
            <div class="split-item before">No scrap reason categorization or reporting</div>
            <div class="split-item before">True production cost is understated because waste is invisible</div>
        </div>
        <div class="split-panel">
            <div class="split-panel-header after">With Odoo v19</div>
            <div class="split-item after">Track scrap per production order with reason codes and quantities</div>
            <div class="split-item after">Automatic cost impact calculation — see the real cost of waste</div>
            <div class="split-item after">Wastage analytics and reports to identify patterns and reduce loss</div>
        </div>
    </div>
    <div class="bottom-line">Every dirham of material accounted for — reduce waste, protect margins</div>
</div>
```

- [ ] **Step 2: Open in browser to verify**

Expected: Two more feature slides maintaining the same split layout pattern. Total 8 slides with dots.

---

### Task 6: Feature Slides — Quality Control + Modern UI

**Files:**
- Modify: `presentation.html` — append slides 9-10 inside `.slides-wrapper`

- [ ] **Step 1: Add Slide 9 (Quality) and Slide 10 (Modern UI) HTML**

Append after slide 8:

```html
<!-- SLIDE 9: QUALITY CONTROL -->
<div class="slide">
    <div class="feature-icon">
        <svg viewBox="0 0 24 24"><path d="M9 12l2 2 4-4"/><circle cx="12" cy="12" r="9"/></svg>
    </div>
    <h2>Quality Control</h2>
    <div class="split-container">
        <div class="split-panel">
            <div class="split-panel-header before">With Odoo v13</div>
            <div class="split-item before">Quality checks are manual and disconnected from production workflow</div>
            <div class="split-item before">No way to set control points at specific manufacturing stages</div>
            <div class="split-item before">Defects are caught late — often only at final inspection or by the client</div>
        </div>
        <div class="split-panel">
            <div class="split-panel-header after">With Odoo v19</div>
            <div class="split-item after">In-process quality checks embedded directly into manufacturing operations</div>
            <div class="split-item after">Quality control points at any stage — with pass/fail criteria and alerts</div>
            <div class="split-item after">Quality alerts trigger automatically when issues are detected</div>
        </div>
    </div>
    <div class="bottom-line">Catch defects at the source — before they become costly rework</div>
</div>

<!-- SLIDE 10: MODERN UI -->
<div class="slide">
    <div class="feature-icon">
        <svg viewBox="0 0 24 24"><rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg>
    </div>
    <h2>Modern UI & Performance</h2>
    <div class="split-container">
        <div class="split-panel">
            <div class="split-panel-header before">With Odoo v13</div>
            <div class="split-item before">Dated interface design that feels heavy and cluttered</div>
            <div class="split-item before">Poor mobile and tablet experience — not usable on the workshop floor</div>
            <div class="split-item before">Basic reporting with limited dashboard customization</div>
        </div>
        <div class="split-panel">
            <div class="split-panel-header after">With Odoo v19</div>
            <div class="split-item after">Completely redesigned, clean interface — faster and more intuitive</div>
            <div class="split-item after">Fully responsive — works beautifully on tablets for shop floor use</div>
            <div class="split-item after">Advanced reporting with customizable dashboards and spreadsheet integration</div>
        </div>
    </div>
    <div class="bottom-line">A modern ERP experience your team will actually enjoy using</div>
</div>
```

- [ ] **Step 2: Open in browser to verify**

Expected: Quality control and Modern UI slides. Same visual pattern. Total 10 slides.

---

### Task 7: Feature Slide — Enhanced Existing Modules + Data Migration Slide

**Files:**
- Modify: `presentation.html` — append slides 11-12 inside `.slides-wrapper`

- [ ] **Step 1: Add Slide 11 (Existing Modules) and Slide 12 (Data Migration) HTML**

Append after slide 10:

```html
<!-- SLIDE 11: ENHANCED EXISTING MODULES -->
<div class="slide">
    <div class="feature-icon">
        <svg viewBox="0 0 24 24"><path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5"/><path d="M2 12l10 5 10-5"/></svg>
    </div>
    <h2>Enhanced Sales, Purchase & Accounting</h2>
    <p style="text-align: center; max-width: 700px; margin-bottom: 20px;">The modules you already rely on — now significantly more powerful.</p>
    <div class="split-container">
        <div class="split-panel">
            <div class="split-panel-header before">With Odoo v13</div>
            <div class="split-item before">Functional but limited analytics and reporting capabilities</div>
            <div class="split-item before">Basic bank reconciliation requiring more manual effort</div>
            <div class="split-item before">Standard invoicing with limited automation</div>
        </div>
        <div class="split-panel">
            <div class="split-panel-header after">With Odoo v19</div>
            <div class="split-item after">Powerful analytics dashboards with drill-down and export to spreadsheet</div>
            <div class="split-item after">AI-assisted bank reconciliation — faster, smarter, fewer errors</div>
            <div class="split-item after">Improved invoicing workflows with better automation and follow-up</div>
        </div>
    </div>
    <div class="bottom-line">Your existing workflows — upgraded with 6 versions of refinement</div>
</div>

<!-- SLIDE 12: DATA MIGRATION -->
<div class="slide">
    <h2 style="margin-bottom: 8px;">Your History. <span style="color: var(--accent);">Fully Intact.</span></h2>
    <p style="text-align: center; max-width: 650px; margin-bottom: 40px;">This is a full upgrade — not a fresh start. Every record, every transaction, every balance carries forward.</p>
    <ul class="checklist">
        <li>
            <div class="check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg></div>
            Chart of Accounts
        </li>
        <li>
            <div class="check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg></div>
            Journal Entries
        </li>
        <li>
            <div class="check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg></div>
            Customers & Vendors
        </li>
        <li>
            <div class="check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg></div>
            Sales Orders
        </li>
        <li>
            <div class="check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg></div>
            Purchase Orders
        </li>
        <li>
            <div class="check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg></div>
            Product Catalog
        </li>
        <li>
            <div class="check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg></div>
            Invoices & Payments
        </li>
        <li>
            <div class="check"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg></div>
            Accounting Balances
        </li>
    </ul>
    <p style="margin-top: 32px; color: var(--text-muted); font-size: 0.95rem; text-align: center;">Centrix Plus performs a complete data migration — your team picks up right where they left off.</p>
</div>
```

- [ ] **Step 2: Open in browser to verify**

Expected: Slide 11 shows enhanced modules with split layout. Slide 12 shows "Your History. Fully Intact." with a green checklist grid. Total 12 slides.

---

### Task 8: Why Centrix Plus Slide + Next Steps Slide

**Files:**
- Modify: `presentation.html` — append slides 13-14 inside `.slides-wrapper`

- [ ] **Step 1: Add Slide 13 (Why Centrix Plus) and Slide 14 (Next Steps) HTML**

Append after slide 12:

```html
<!-- SLIDE 13: WHY CENTRIX PLUS -->
<div class="slide">
    <h2 style="margin-bottom: 8px;">Why <span style="color: var(--accent);">Centrix Plus</span></h2>
    <p style="text-align: center; max-width: 600px; margin-bottom: 16px;">Your upgrade partner — from planning to go-live and beyond.</p>
    <div class="value-grid">
        <div class="value-card">
            <div class="feature-icon" style="margin: 0 auto 16px;">
                <svg viewBox="0 0 24 24"><path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5"/><path d="M2 12l10 5 10-5"/></svg>
            </div>
            <h3>Odoo Upgrade Specialists</h3>
            <p>Proven experience migrating businesses across Odoo versions — with zero data loss</p>
        </div>
        <div class="value-card">
            <div class="feature-icon" style="margin: 0 auto 16px;">
                <svg viewBox="0 0 24 24"><path d="M2 20h20M5 20V8l4-5h6l4 5v12"/><path d="M9 20v-5h6v5"/></svg>
            </div>
            <h3>Manufacturing Expertise</h3>
            <p>Deep understanding of production workflows, shop floor operations, and make-to-order businesses</p>
        </div>
        <div class="value-card">
            <div class="feature-icon" style="margin: 0 auto 16px;">
                <svg viewBox="0 0 24 24"><path d="M12 22s-8-4.5-8-11.8A8 8 0 0112 2a8 8 0 018 8.2c0 7.3-8 11.8-8 11.8z"/><circle cx="12" cy="10" r="3"/></svg>
            </div>
            <h3>End-to-End Support</h3>
            <p>From migration planning and data validation to training, go-live support, and ongoing assistance</p>
        </div>
    </div>
</div>

<!-- SLIDE 14: NEXT STEPS -->
<div class="slide" style="background: linear-gradient(135deg, #0A1628 0%, #132240 50%, #0A1628 100%);">
    <div style="text-align: center;">
        <h2 style="font-size: 2.5rem; margin-bottom: 16px;">Let's Get Started</h2>
        <p style="max-width: 550px; margin: 0 auto 40px; font-size: 1.15rem;">We'd love to walk you through a live demo of Odoo v19 — tailored to Design Hub's workflow.</p>
        <a class="cta-button" href="mailto:info@centrixplus.com">Schedule a Walkthrough</a>
        <div style="margin-top: 48px; color: var(--text-muted); font-size: 0.9rem;">
            <div><strong style="color: var(--text-secondary);">Centrix Plus</strong></div>
            <div style="margin-top: 4px;">info@centrixplus.com</div>
        </div>
    </div>
</div>
```

- [ ] **Step 2: Open in browser to verify**

Run: `open /Users/burhan/Documents/Claude/DesignHub/presentation.html`

Expected: Full 14-slide presentation. All navigation works (arrows, clicks, dots, swipe). Premium dark navy theme with gold accents. All Before/After splits render correctly. Final slide has a gold CTA button.

- [ ] **Step 3: Verify file size**

Run: `ls -la /Users/burhan/Documents/Claude/DesignHub/presentation.html | awk '{print $5}'`

Expected: Under 100KB (should be roughly 25-40KB).
