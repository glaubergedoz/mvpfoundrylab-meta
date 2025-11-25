# 🧭 Kanban Policy — MVP Foundry Lab

> *“Kanban as the operating system of delivery — not just a board.”*


## 🎯 Scope & Purpose

This policy applies to the **MVP Foundry Lab** Product Line inside the [**GedozTech Lab**](https://gedoz.tech), across all management tools used for this Product Line (Jira, Azure Boards, Trello, GitHub Projects & Issues, GitLab Boards & Issues).

It defines **how work flows** through:

- **Discovery (Upstream)** — understanding the problem and shaping the solution.  
- **Delivery (Downstream)** — implementing, testing, securing, automating and deploying.

The concrete columns/status names may vary per tool, but they all map back to the same **conceptual flow** described here.  
Details of per-tool mapping live in [`docs/board-guidelines.md`](../docs/board-guidelines.md).


---

## 🛤️ Conceptual Workflow

All items follow the same high-level states, regardless of tool:

1. **Backlog / Planned**  
   - Item is captured, described at a basic level, and lives in the product backlog.  
   - Not yet ready for execution.

2. **Ready**  
   - Item satisfies the **Definition of Ready** (see [`docs/definition-of-ready.md`](../docs/definition-of-ready.md)).  
   - Clear purpose, basic scope, acceptance criteria and classification (Application, Product Category, Product Type, Platform, etc.).

3. **In Progress**  
   - Active work is being done.  
   - Item consumes **WIP capacity** in either Discovery or Delivery.

4. **Review**  
   - Work is functionally complete and under validation (code review, functional review, design review, etc.).

5. **Testing / Deploy** (Delivery only, when applicable)  
   - Automated tests, manual tests, security checks and deployment activities.  
   - Not all Discovery items go through this state.

6. **Done**  
   - Item satisfies the **Definition of Done** (see [`docs/definition-of-done.md`](../docs/definition-of-done.md)).  
   - Documentation, links, and any agreed deliverables are updated.

7. **Blocked** (flag/state)  
   - Item is temporarily blocked; reason must be visible (label/comment).
   - Blocked work still counts toward WIP.


---

## 🌊 Swimlanes

The MVP Foundry Lab uses a **dual-lane Kanban model**:

### 🔹 Discovery Lane (Upstream)

Typical items:

- problem and opportunity exploration  
- scope definition and constraints  
- personas, journeys and initial UX/DevEx thinking  
- initial architecture choices and trade-offs  
- technical spikes and feasibility checks  

**Goal:** reach a point where the Delivery lane has a **clear, meaningful, feasible** item to implement.

### 🔹 Delivery Lane (Downstream)

Typical items:

- implementing features and services  
- tests (unit, integration, basic security checks)  
- automation (CI/CD, scripts, observability hooks)  
- deployment and release activities  
- refinements, improvements and bug fixes  

**Goal:** turn shaped work into **running, demonstrable, deployable** software.


---

## 🎛️ WIP Policies

To favor focus and flow:

- **Discovery WIP**: limited to a small number of active items (initially **3**).  
- **Delivery WIP**: limited per engineer (**3 items per person**).  
- Blocked items must be explicitly marked (e.g. “Blocked” label/state) with a visible reason.

WIP limits are **starting points**, not rigid laws — they may be adjusted via Kaizen, but **never ignored silently**.


---

## ✅ Definitions

### Definition of Ready (DoR)

An item can move into **Ready / In Progress** only when it satisfies the criteria defined in:

- [`docs/definition-of-ready.md`](../docs/definition-of-ready.md)

At a minimum, this includes:

- clear purpose and basic description;  
- classification fields set (Application, Product Category, Product Type, Platform, Layer, OS, Language, Stack, Complexity, etc. — when applicable);  
- initial acceptance criteria or success conditions;  
- no obvious, unresolved dependency that would instantly block execution.

### Definition of Done (DoD)

An item can be considered **Done** only when it satisfies the criteria in:

- [`docs/definition-of-done.md`](../docs/definition-of-done.md)

Typically includes (as applicable):

- acceptance criteria validated;  
- tests run (and documented when relevant);  
- security baseline checks executed when applicable;  
- deployment performed or deployment instructions updated;  
- documentation, links and status updated (board + repository + spreadsheet where needed).


---

## 📊 Metrics & Insights

In line with the GedozTech Lab’s principles, the MVP Foundry Lab tracks metrics **to learn, not to police**.

Primary metrics (usually on **Delivery** items):

- **Lead Time** — from commitment (Ready/In Progress) to Done.  
- **Cycle Time** — time actively spent in progress.  
- **Throughput** — items completed per time window.  
- **WIP** — active items in Discovery and Delivery.  
- **Flow Efficiency** — active time vs waiting/blocked time.  
- **Blockers** — frequency and main causes.

Notes and experiments related to metrics are registered in:

- [`docs/process/metrics-history.md`](../docs/process/metrics-history.md)  
- [`docs/process/process-notes.md`](../docs/process/process-notes.md)


---

## 🔁 Feedback & Evolution

Kanban is treated as an **evolving system**, not a static rulebook.

- **Kaizen Log**  
  - Improvements, adjustments and experiments in the process are recorded in  
    [`docs/process/kaizen-log.md`](../docs/process/kaizen-log.md).

- **Retrospectives**  
  - Lightweight retros are run periodically using [`retrospective-template.md`](templates/retrospective-template.md).

- **Policy Review**  
  - This policy is revisited when metrics, experience or product needs indicate that  
    WIP limits, states, or checklists should change.


---

## 📘 Relationship to Other Documents

- The **GedozTech Lab** overview defines the *global* philosophy, governance and metrics.  
- This **Kanban Policy** defines *how* the MVP Foundry Lab applies that philosophy in its own Product Line.  
- [`docs/board-guidelines.md`](../docs/board-guidelines.md) explains **how each tool** (Jira, Azure Boards, Trello, GitHub, GitLab) maps its fields and statuses to this conceptual model.  

If there is ever a discrepancy, the GedozTech Lab overview remains the **strategic reference**, and this file is updated to stay consistent with it.
