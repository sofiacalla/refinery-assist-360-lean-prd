# Refinery Assist 360 — Lean PRD & Prototype

**Meridian Maintenance Decision System**

---

> This document is a Lean PRD. Its purpose is to translate a real customer problem into a working prototype that makes the solution tangible — so the engineering team can fully understand the intent, pressure-test the design, and make the right technical decisions when building the production version. Treat the prototype as a proof of concept, not a specification. The engineering team owns the architecture.

---

## The Business Problem

Refinery maintenance is time-critical and high-stakes. When a pump fails or a compressor shows signs of stress, a technician needs to:

1. Identify the right procedure from a large corpus of technical documents
2. Check whether any active safety bulletins affect the asset
3. Log the work in a way that supervisors and auditors can trace

Today this happens manually — technicians search through binders and SharePoint, supervisors chase status over radio, and shift handovers rely on notes scribbled in the last ten minutes before changeover. Mistakes in this process create safety risk, unplanned downtime, and compliance exposure.

**Refinery Assist 360** compresses that process from minutes to seconds by letting technicians describe a symptom in plain language and receive an AI-generated, document-cited work card with safety checks built in. Supervisors get a live dashboard and structured handover reports instead of having to chase status manually.

---

## What the App Is

Refinery Assist 360 is a browser-based decision support tool with two primary users: **Maintenance Technicians** and **Shift Supervisors**.

- Technicians describe a symptom → the app generates a structured work card, citing the relevant procedure and flagging active safety bulletins for the asset
- Supervisors monitor all open work orders in real time, reassign or escalate as needed, and generate a structured handover report at shift end
- Every action — card generated, bulletin acknowledged, outcome logged — is written to an immutable audit trail

The prototype runs entirely in the browser (no server, no build step) and calls the Anthropic API directly to power the AI work card generation.

---

## User Workflows

### Maintenance Technician (Jane Doe — TEC-0847)

1. **Log in** and select the Maintenance Technician role
2. Go to the **Work Card** tab
3. Select the **Asset** showing symptoms (e.g. P-204B Centrifugal Pump)
4. Describe the symptom in plain language, or pick a Quick Example
5. Click **Generate Work Card** — the AI reasons over the indexed document corpus and active bulletins
6. Review the card:
   - **Diagnosis** — likely root cause
   - **Cited Procedure** — document ID, revision, and page range
   - **Safety Advisories** — any active bulletins for this asset; must be acknowledged before proceeding
7. Acknowledge the advisories to unlock the action sequence
8. Work through the **Action Sequence**, marking each step done
9. Review **Required Parts & Tools** and the **Escalation Path**
10. **Log the Outcome** — Completed, Escalate, or Defer — which writes to the Audit Trail

The technician also has read-only access to the Safety Bulletin Radar, Audit Trail, and Configuration tabs.

---

### Shift Supervisor (K. Thompson — SUP-0023)

1. **Log in** and select the Shift Supervisor role
2. Open the **Shift Dashboard** tab to see the live fleet status:
   - Active, escalated, completed work orders, and average time-to-card
   - Over-time work orders highlighted in red
3. **Filter** by Unit, Status, or Technician to focus on a subset
4. Take action on any row: **Reassign**, **Escalate**, or **Close**
5. At shift end, click **Shift Handover** to generate a structured summary for the incoming supervisor
6. Use the **Safety Bulletin Radar** tab to monitor unacknowledged critical advisories across the fleet
7. Use the **Audit Trail** tab to review the full timestamped log or export it as CSV

The supervisor has full access to all tabs including dashboard actions and handover report generation.

---

## Getting Started

### 1. Get an API key

You need an Anthropic API key. Get one at [console.anthropic.com](https://console.anthropic.com).

### 2. Add the key to the app

Create a file called `config.js` in the project folder with this content:

```js
const CONFIG = {
    ANTHROPIC_API_KEY: "sk-ant-..."
};
```

Replace `sk-ant-...` with your actual key. This file is excluded from git (see `.gitignore`) and will never be committed.

### 3. Open the app

Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari). No build step, no server, no installation required.

### 4. Select a role

On the login screen, choose your role:

| Role | Demo User | Badge |
|------|-----------|-------|
| Maintenance Technician | Jane Doe | TEC-0847 |
| Shift Supervisor | K. Thompson | SUP-0023 |

---

## Sample Data

The prototype ships with realistic pre-loaded data so it works immediately out of the box:

**Assets:**

| ID | Type | Unit |
|----|------|------|
| P-204B | Centrifugal Pump | CDU-2 |
| K-101A | Reciprocating Compressor | HDS-1 |
| E-301 | Shell & Tube Heat Exchanger | CDU-2 |
| R-102 | Fixed-Bed Reactor | HDS-1 |
| CT-05 | Cooling Tower | Utilities |
| FV-218 | Pneumatic Control Valve | CDU-1 |

**Technicians:** Jane Doe, John Deer  
**Safety Bulletins:** 6 active (1 Critical, 2 High, 2 Medium, 1 Low)  
**Work Orders:** 5 pre-loaded (2 In Progress, 1 Escalated, 2 Completed)

---

## Keeping Your API Key Safe

`config.js` is listed in `.gitignore` and will not be committed. Before pushing, verify with:

```bash
git status   # config.js should not appear in the tracked files list
```

Share the repo without the key. Anyone cloning adds their own `config.js`. Never hardcode the key inside `index.html` — the `<script src="config.js">` tag keeps it separate.

---

## Known Prototype Limitations

These are intentional shortcuts for the prototype phase. The table below maps each shortcut to the production approach.

| Area | Prototype | Production |
|------|-----------|------------|
| Authentication | Manual role toggle on login screen | Corporate SSO / Azure AD |
| Document corpus | 6 curated sample documents in prompt context | Full SharePoint + database connector with indexing |
| Safety bulletin feed | Static sample data | Live manufacturer feeds + internal bulletin repository |
| Audit trail | Session-only in-memory (resets on refresh) | Immutable persistent store with corporate identity |
| Issue tracking | In-browser state | Centralised store synced to maintenance management system |
| Supervisor dashboard | Static + session data | Live data model with real-time updates |
| AI reasoning | General-purpose LLM over prompt context | Purpose-built retrieval pipeline (RAG) over full corpus |
| Infrastructure | None — static HTML file | Cloud-hosted, HA, compliance-aligned, monitored |

---

## AI Model

Work cards are generated by **Claude claude-opus-4-5** via the Anthropic Messages API. The prompt instructs Claude to return structured JSON and cite the relevant procedure reference, revision, and page range in every response. If source documentation is absent from the prompt context, Claude will say so rather than hallucinate a reference.

**Note:** This is a browser-based API call. In production the AI layer moves server-side so the API key is never client-exposed.

---

## Tech Stack & File Structure

- Pure HTML, CSS, JavaScript — no framework, no build step
- Anthropic Messages API (claude-opus-4-5)
- Self-contained single file (`index.html`) + separate `config.js` for key isolation

```
simple-prototyping/
├── index.html       Main application (all tabs, UI, logic)
├── config.js        API key — NOT committed to git
├── .gitignore       Excludes config.js
└── README.md        This file
```

---

## Feedback & Issues

This prototype was AI-generated and may contain inconsistencies or contradictory sample data. Review all content before use in a customer-facing demo. Final architecture, technology choices, and production implementation belong to the engineering team.
