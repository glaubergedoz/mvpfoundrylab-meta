# 🏁 Definition of Done — MVP Foundry Lab

> *“Done means usable, traceable and learnable.”*

This checklist defines what it means for an item in the **MVP Foundry Lab** Product Line to be considered **Done**.

Not all points apply to every item, but **nothing should be marked as Done** if there is doubt about its completeness or traceability.

---

## 1. General Completion (all items)

Before moving an item to **Done**:

- [ ] The **work described in the title and description** is actually completed.  
- [ ] The **board status** is updated to the appropriate “Done/Closed” state in the tool.  
- [ ] Any relevant **links** (PRs, commits, docs, spreadsheets, dashboards) are attached or referenced in the item.  
- [ ] Any known **follow-ups** are either captured as new items or documented.  
- [ ] If the item was **blocked** at some point, the root cause is briefly noted (for learning).  

---

## 2. Discovery Items — Done Criteria

For **Discovery** items, Done usually means we reached a **decision or clarity**, not code.

- [ ] The **outcome** of the Discovery is clearly documented in the item (comment or description update).  
- [ ] Relevant **artifacts** exist and are linked (e.g. notes, diagrams, sketches, decision records).  
- [ ] Scope, constraints or selected approach are **stated clearly enough** to feed Delivery.  
- [ ] If the Discovery invalidated or postponed an idea, this is explicitly documented.  
- [ ] Any **Delivery items** coming out of this Discovery were created or planned (when appropriate).

---

## 3. Delivery Items — Done Criteria

For **Delivery** items (feature, service, improvement, etc.), Done typically includes:

- [ ] Changes are **merged** into the main branch (or the agreed target branch).  
- [ ] There is at least a minimal level of **automated testing** relevant to the change (unit and/or integration).  
- [ ] Basic **security checks** or linters applicable to the repo have run (when available).  
- [ ] The change is **deployed** to the intended environment or the deployment path is clearly documented.  
- [ ] The **README** or related docs are updated if behavior, usage or architecture changed.  
- [ ] Any **feature flags / configuration** are documented and, if needed, toggled appropriately.  
- [ ] The item’s **acceptance criteria** are reviewed and confirmed as met.

> If a Delivery item cannot be deployed yet for good reason (e.g. waiting for another component), that reason should be documented, and the item may be split or re-scoped rather than forced into “Done”.

---

## 4. Applications / Mini-Products — Extra Done Criteria

When the item represents **the initial delivery or a major increment** of a mini-product:

- [ ] The application appears with correct status and classification in the **Global Application Index**.  
- [ ] The main repository has a **minimal but useful README** (what it is, how to run, how to deploy or at least how to test locally).  
- [ ] There is at least a **basic automation path** (Makefile, script or CI job) for running/building/testing.  
- [ ] A **tag or release note** is created when it makes sense (e.g. `v0.1.0`, `mvp-initial`).  

These are not hard requirements for every small change, but good practices for meaningful milestones.

---

## 5. Metrics & Learning

Whenever it makes sense (especially for larger items):

- [ ] Dates (start/end) are available or inferable for **lead time / cycle time** measurement.  
- [ ] If the work revealed interesting **insights or issues**, they are briefly logged in:
  - [`docs/process/kaizen-log.md`](../docs/process/kaizen-log.md), or  
  - [`docs/process/process-notes.md`](../docs/process/process-notes.md).

This keeps the Lab aligned with its purpose: **not only shipping, but learning from what is shipped**.

---

## 6. Check Before Closing

An item can safely be moved to **Done** when:

- it delivers what it promised;  
- it is visible and understandable for a future reader;  
- it contributes to a **coherent product and system**;  
- there is no ambiguity that more work is secretly expected under the same card.

If in doubt, keep it open, split it, or adjust the scope and document what changed.
