# AgentHub Admin Panel — Specification

## 1. Product Description

**AgentHub** is a SaaS platform where companies rent pre-configured AI agents
equipped with skills (capabilities such as web browsing, document reading, or
calendar management) and deploy them for specific business tasks.

This document specifies the **internal admin panel** used by AgentHub staff
(not customers) to monitor revenue, manage users and agents, audit contracts,
and triage execution errors. The admin user is assumed to be a trusted
internal operator with full read/write access to platform data.

## 2. Tech Stack and Constraints

- **Markup:** HTML5 with semantic tags (`<header>`, `<nav>`, `<main>`,
  `<section>`, `<table>`).
- **Styling:** Tailwind CSS loaded exclusively via CDN
  (`https://cdn.tailwindcss.com`). No custom CSS files. No inline `style`
  attributes.
- **Interactivity:** Vanilla JavaScript only. No frameworks (React, Vue,
  Angular), no jQuery, no build tools, no bundlers.
- **Data:** All content hardcoded directly in HTML. No `fetch()`, no API
  calls, no backend.
- **Deliverable:** Single `index.html` file at the repository root.
- **Browser support:** Modern evergreen browsers (Chrome, Firefox, Safari,
  Edge — latest two versions). Layout must be usable on desktop (≥1024px)
  and tablet (≥768px) viewports.

## 3. Global Layout

- **Top bar (`<header>`):** Fixed at top, contains the AgentHub wordmark on
  the left and a dark/light mode toggle button on the right.
- **Sidebar (`<nav>`):** Persistent, fixed-width (240px on desktop), contains
  six navigation links — one per section. The link matching the currently
  visible section displays an active state (filled background, accent text
  color).
- **Main content area (`<main>`):** Occupies the remaining width. Each of
  the six sections is rendered as a `<section>` element; only the active
  section is visible, others are hidden via the `hidden` Tailwind utility.

## 4. Section Specifications

### 4.1 Dashboard

1. Four metric cards arranged in a responsive 2×2 grid on desktop, stacking
   to a single column on tablet. Each card contains an SVG icon, a label
   ("Total Revenue (this month)", "Discount & Coupon Losses", "Active
   Agents", "Failing Agents"), and a hardcoded value (e.g., "$48,920").
2. Each card uses a distinct accent color on its left border bar — emerald
   for revenue, amber for losses, blue for active agents, rose for failing
   agents — and a subtle drop shadow (`shadow-sm`).
3. Below the cards, a full-width placeholder `<div>` representing the weekly
   activity chart, rendered as a dashed-border container (`border-2
   border-dashed`) with the centered label "Weekly activity chart" at a
   fixed height of 320px.

### 4.2 User Management

1. A semantic `<table>` with a header row (Name, Email, Plan, Status, "")
   and at least 5 hardcoded user rows. Plan values are one of "Free", "Pro",
   "Enterprise". Status renders as a colored badge (green for "Active",
   gray for "Inactive", red for "Suspended").
2. Each row's last cell contains a kebab-icon button (⋮) that toggles a
   dropdown menu with two items: "View detail" and "Delete". The dropdown
   is absolutely positioned and aligned to the right edge of the trigger.
3. Selecting "View detail" opens a centered modal overlay displaying the
   full user record (all visible fields plus a hardcoded user ID, signup
   date, and last login). The modal closes via an X button in its top-right
   corner and via clicking the semi-transparent backdrop.

### 4.3 Agent Management

1. A list of at least 4 agent cards, each displaying the agent name, owner
   (linked to a user from User Management — same names must appear),
   a status badge ("Active" / "Inactive" / "Failing", color-coded), and
   a collapsed skill list hidden behind an expand control (chevron icon).
2. Clicking the expand control rotates the chevron 180° and reveals the
   agent's skills as a horizontal list of pill-shaped tags using a CSS
   transition on `max-height` (300ms ease). Clicking again collapses them.
3. Each agent card has a kebab-icon (⋮) action dropdown with two items:
   "Configure" and "Delete". "Configure" opens a modal containing an
   editable `<textarea>` pre-populated with that agent's hardcoded system
   prompt, plus Save and Cancel buttons (Save is non-functional — closes
   the modal).

### 4.4 Skills

1. An informational panel at the top of the section (`bg-blue-50
   dark:bg-blue-950`) containing a 1–2 sentence definition of what a "skill"
   means in AgentHub: a discrete capability that can be attached to agents
   to extend their behavior, billed per-skill on contracts.
2. A grid of at least 4 skill cards (3 columns on desktop, 2 on tablet),
   each showing the skill name, a one-line description, and a footer line
   reading "Enabled on N agents" with a hardcoded number.
3. Each skill card has a kebab-icon (⋮) dropdown with "View detail"
   (non-functional placeholder — does not open a modal in this section) and
   "Delete".

### 4.5 Agent Contracts

1. A semantic `<table>` with at least 4 hardcoded contract rows. Columns:
   Client, Agent (must reference agents from Agent Management), Contracted
   Skills (rendered as a comma-separated list of skill names), Start Date,
   End Date, Total Paid (formatted as USD).
2. Each row's last cell contains a kebab-icon (⋮) action dropdown with one
   item: "View detail".
3. "View detail" opens a wide modal showing the full contract breakdown —
   client info block, agent info block, an itemized list of contracted
   skills with each skill's individual hardcoded price, and a total line
   summing those prices. Modal closes via X button and backdrop click.

### 4.6 Error Log

1. A list (or compact `<table>`) of at least 6 hardcoded error entries.
   Each entry displays a timestamp (ISO 8601 format), the agent name (from
   Agent Management), an error type rendered as a color-coded badge
   (red for "Critical", amber for "Warning", blue for "Info"), and a
   one-line description.
2. Each entry has a kebab-icon (⋮) action dropdown with two items: "View
   detail" and "Mark as resolved". Choosing "Mark as resolved" applies a
   visual "resolved" treatment to the row (reduced opacity, strikethrough
   description) — this is a client-side state change only.
3. "View detail" opens a modal containing the full error trace as
   monospaced preformatted text (`<pre>`), plus the timestamp, agent, and
   error type. Modal closes via X button and backdrop click.

## 5. Component Inventory

The following components are reused across sections and must be implemented
once and applied consistently:

- **Sidebar** — fixed-width navigation with six links and active-state
  styling.
- **Top bar** — header with branding and dark mode toggle.
- **Metric card** — used in Dashboard; icon + label + value + accent bar.
- **Status badge** — colored pill used in User Management, Agent
  Management, and Error Log.
- **Action dropdown (kebab menu)** — kebab-icon button that toggles a
  positioned menu; appears in Users, Agents, Skills, Contracts, Errors.
- **Modal** — centered overlay with semi-transparent backdrop, close
  button, and backdrop-click-to-close behavior; appears in Users, Agents,
  Contracts, Errors.
- **Collapsible section** — expand/collapse control with chevron rotation
  and height transition; used in Agent Management.
- **Dark mode toggle** — button in the top bar that toggles the `dark`
  class on the `<html>` element.

## 6. Acceptance Criteria

The prototype is considered complete when **all** of the following are true:

1. `SPECS.md` is committed to the repository in a Git commit that precedes
   any commit introducing an HTML file.
2. Tailwind CSS is loaded via CDN; no custom CSS files exist; no `style`
   attributes appear on any element.
3. The sidebar contains six navigation links, and clicking each shows the
   corresponding section while hiding the others.
4. The active sidebar link visually differs from the inactive links.
5. Every list/table row in Users, Agents, Skills, Contracts, and Errors
   has a kebab-icon dropdown that opens on click.
6. Any open dropdown closes when the user clicks outside its menu area.
7. Any open dropdown closes when another dropdown is opened.
8. "View detail" opens a working modal in User Management, Agent Contracts,
   and Error Log; "Configure" opens a working modal in Agent Management.
9. Every modal closes via its close button **and** via clicking the
   backdrop.
10. Agent skill lists are collapsed on initial render and expand/collapse
    on click with a visible CSS transition.
11. The dark/light mode toggle in the top bar switches the entire panel
    between color schemes using Tailwind's `dark:` utilities.
12. The selected color mode is preserved when the user navigates between
    sections (does not reset on section change).
13. The same agent name appears in at least Agent Management, Agent
    Contracts, and Error Log (data consistency).
14. All interactivity works without JavaScript errors in the browser
    console.
15. The layout renders without horizontal scroll at 1024px and 768px
    viewport widths.