---
name: design-skill
description: >-
  Clarity-first UI design tuned for Mistral Large 4. Load when building or
  styling web/app UI, dashboards, forms, or components. Enforces 5-second
  usability, hover/focus tooltips, generous spacing, plain copy, and warm
  domain-grounded craft.
user-invocable: true
disable-model-invocation: true
---

# Clarity-First Frontend Design (`design-skill`)

Design interfaces that **click within 5 seconds** for busy, non-technical users.
Craft and warmth come from typography, color discipline, and domain-appropriate
layout — never at the expense of clarity.

## Non-Negotiable Rules

1. **Zero Ambiguity & Hover/Focus Explanations:**
   - One obvious primary action per screen/section; keep secondary actions quieter
     and destructive actions clearly separated.
   - Pair icons with plain text labels (`[+] Request holiday`, not a bare `+`).
     Icon-only buttons only for universal micro-controls (`×`, `< >`), always
     with accessible label + tooltip.
   - Add clean `:hover` + `:focus-visible` non-clipping tooltips wherever nuance
     exists: **disabled buttons** (why disabled & how to enable), **calculated
     metrics** (formula/breakdown), **status badges/calendar blocks** (plain
     meaning), and **truncated text**.
   - Never rely on color alone: combine soft tinted fill + dark readable text
     (WCAG AA: `>= 4.5:1` text, `>= 3:1` controls).

2. **Generous Breathing Room (Anti-Cramped Floor):**
   Use a `4px / 8px` spacing scale and err toward more whitespace:
   - Page outer padding: `24–40px` desktop (`16–20px` mobile); cap forms/prose
     at `680–760px` and dashboards/calendars at `1200–1360px`.
   - Section gaps: `32–48px` | Card/modal padding: `20–28px` | Grid gaps:
     `16–24px`.
   - Table/list rows: `>= 48px` height, `16–20px` cell padding | Tap targets:
     `>= 40px` (`44px` mobile), buttons `>= 10px 18px`.
   - Density caps: max **3–4 KPIs** per row, max **2–3 columns** on desktop,
     **no card-inside-card nesting** (use whitespace & subtle dividers instead).

3. **Plain Copy & Real States:**
   - Audience vocabulary, active verbs, sentence case (*"Request holiday"*, not
     *"Submit leave entity"*). Match button verb to confirmation toast.
   - Handle loading, empty (with direct next action), error (plain cause + fix),
     focus rings, and mobile responsiveness.

4. **Domain-Grounded Craft (No Generic AI Slop):**
   - Pick 4–6 intentional tokens: calm warm/cool off-white surface, crisp
     `#FFFFFF` elevated cards, deep charcoal ink, 1 domain-matched primary
     color, and soft semantic status tints.
   - 1–2 clean, legible fonts (`15–16px` body, `1.5–1.6` line-height,
     `tabular-nums` on all numbers/dates/tables).
   - Avoid: generic purple-indigo SaaS gradients, unrequested neon dark modes,
     identical floating card soup, ALL-CAPS eyebrows, fake `01/02/03` numbers,
     and gratuitous scroll animations. Respect `prefers-reduced-motion`.

## Fast Workflow
- **New page / major view:** Briefly lock tokens (4–6 hex colors, font, layout
  hierarchy, key tooltips) inside your plan or in 6–8 lines before coding.
- **Small UI tweak:** Skip the design brief; apply the rules directly.
- **Quick 5-second sanity check before finishing:** Obvious primary action,
  spacious padding/rows, tooltips on metrics/statuses/disabled buttons, all
  states + mobile clean.
