# Design Hub — Odoo v13 to v19 Upgrade Presentation

## Overview

A single-file HTML presentation for **Design Hub** (client) prepared by **Centrix Plus** (service provider). The presentation targets Design Hub's top management and communicates the business value of upgrading from Odoo v13 to v19, with emphasis on manufacturing and shop floor features relevant to their interior design and manufacturing business.

## Client Profile

- **Company**: Design Hub
- **Industry**: Interior design + in-house manufacturing (furniture, fixtures, fit-outs)
- **Workflow**: Graphic/interior design → client approval → manufacturing in own workshop
- **Team size**: ~55 people
- **Current Odoo**: v13 — Sales, Purchase, Analytics, Finance (some accounting customizations)
- **Upgrade approach**: Full data migration (not fresh install) — all historical data preserved

## Presentation Strategy

- **Audience**: Top management
- **Tone**: Premium & Corporate
- **Language**: English
- **Narrative**: "The Journey" — from v13 limitations to v19 capabilities
- **Format**: Before vs After contrast on feature slides
- **Scope**: Features and benefits only — no pricing

## Slide Structure (12-14 slides)

### Slide 1: Cover
- Headline: "Transforming Design Hub's Operations"
- Subline: "Odoo v13 → v19 Upgrade Proposal"
- Centrix Plus branding at bottom
- Date

### Slide 2: About Design Hub
- 3 key stat cards: "55+ Team Members" | "Design → Manufacture Workflow" | "Full In-house Workshop"
- One line acknowledging their expertise in interior design and manufacturing

### Slide 3: The Challenge — Odoo v13 Today
- 5-6 limitation cards:
  - End-of-life: no more security updates or official support
  - No dedicated Shop Floor module — production tracking is manual
  - Basic manufacturing — no multi-stage routing
  - No built-in wastage/scrap tracking
  - Limited quality control integration
  - Aging UI — not mobile/tablet friendly for workshop use

### Slide 4: The Opportunity — Odoo v19
- Big statement: "6 major versions of innovation — purpose-built for manufacturers"
- 4-5 highlight badges previewing key features (Shop Floor, Manufacturing, Quality, Modern UI, etc.)

### Slide 5: Feature — Shop Floor Module
- **Before (v13)**: No shop floor visibility, manual tracking, paper-based or spreadsheet-based production monitoring
- **After (v19)**: Real-time production dashboard, tablet-friendly interface for workshop workers, work order tracking, operator assignments
- **Bottom line**: "Real-time visibility into every workstation — no more guessing"

### Slide 6: Feature — Advanced Manufacturing
- **Before (v13)**: Basic BoM and manufacturing orders, limited work center management, no capacity planning
- **After (v19)**: Enhanced Bill of Materials, improved manufacturing orders, work center management with capacity planning, manufacturing dashboards
- **Bottom line**: "Plan, execute, and monitor production from a single screen"

### Slide 7: Feature — Multi-Stage Production
- **Before (v13)**: Single-step production, no routing between operations, no per-stage tracking
- **After (v19)**: Routing with multiple operations (e.g., cutting → assembly → finishing → QC), work order per stage, progress tracking per operation
- **Bottom line**: "Track every step — from raw material to finished product"

### Slide 8: Feature — Wastage & Scrap Management
- **Before (v13)**: No structured waste tracking, material losses unaccounted, cost impact invisible
- **After (v19)**: Track material waste per production order, scrap reasons, cost impact analysis, wastage reporting
- **Bottom line**: "Every dirham of material accounted for — reduce waste, protect margins"

### Slide 9: Feature — Quality Control
- **Before (v13)**: No integrated quality checks, QC is manual and disconnected from production
- **After (v19)**: In-process quality checks, quality alerts, control points at each manufacturing stage, pass/fail tracking
- **Bottom line**: "Catch defects at the source — before they become costly rework"

### Slide 10: Feature — Modern UI & Performance
- **Before (v13)**: Dated interface, slow on mobile, limited dashboard capabilities
- **After (v19)**: Completely redesigned interface, faster performance, mobile/tablet friendly, improved reporting and dashboards, dark mode
- **Bottom line**: "A modern ERP experience your team will actually enjoy using"

### Slide 11: Feature — Enhanced Sales, Purchase & Accounting
- **Before (v13)**: Functional but aging modules, limited analytics, basic bank reconciliation
- **After (v19)**: Improved invoicing workflows, enhanced bank reconciliation, better analytics dashboards, spreadsheet integration, improved purchase workflows
- **Bottom line**: "The modules you already rely on — now significantly more powerful"

### Slide 12: Your Data, Fully Preserved
- Headline: "Your History. Fully Intact."
- Visual checklist of migrated data:
  - Chart of Accounts
  - Journal Entries
  - Customer & Vendor Records
  - Sales Orders
  - Purchase Orders
  - Product Catalog
  - Invoices & Payments
  - Accounting Balances
- Note: "Centrix Plus performs a full data migration — not a fresh start"

### Slide 13: Why Centrix Plus
- 3 value proposition cards:
  - "Odoo Upgrade Specialists" — experience with version migrations
  - "Manufacturing Domain Expertise" — understanding of production workflows
  - "End-to-End Support" — from migration planning to go-live and beyond

### Slide 14: Next Steps
- Clean call to action: "Let's Schedule a Walkthrough"
- Contact details placeholder for Centrix Plus

## Visual Design

### Color Palette
| Role | Color | Hex |
|------|-------|-----|
| Primary background | Deep navy | #0A1628 |
| Secondary background | Lighter navy | #132240 |
| Accent | Gold | #C9A84C |
| Primary text | White | #FFFFFF |
| Body text | Light gray | #B8C4D4 |
| Positive / v19 | Soft green | #4CAF7C |
| Negative / v13 | Muted red | #C75B5B |

### Typography
- Headings: Google Fonts — Inter or Poppins (clean sans-serif)
- Body: System sans-serif stack as fallback

### Slide Layout
- Each slide is full-viewport height (100vh)
- "Before vs After" feature slides use a split layout:
  - Left panel: v13 limitations (darker, red-tinted cards)
  - Right panel: v19 capabilities (gold/green-tinted cards)
- Icons: Simple SVG line icons for each feature (factory, grid, layers, etc.)

### Footer
- Subtle "Prepared by Centrix Plus" on each slide
- Slide counter (e.g., 3/14)

## Technical Implementation

### Single HTML File
- All CSS embedded in `<style>` tags
- All JS embedded in `<script>` tags
- Google Fonts loaded via CDN (only external dependency)
- No frameworks — vanilla HTML/CSS/JS
- File can be opened in any browser or emailed as attachment

### Navigation
- Click right half of screen → next slide
- Click left half of screen → previous slide
- Arrow keys (left/right) for keyboard navigation
- Dot indicators at bottom for direct slide jump
- Smooth CSS transitions between slides

### Responsive
- Desktop-first (primary use — screen/projector)
- Adapts to tablet/mobile for on-the-go viewing
- Split layouts stack vertically on smaller screens

### File Size
- Target: under 100KB — lightweight, instant loading
