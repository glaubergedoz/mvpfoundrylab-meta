# ✅ Definition of Ready — MVP Foundry Lab

> *“Only start what is clear enough to flow.”*

This checklist applies to **both Discovery and Delivery items** in the **MVP Foundry Lab** Product Line.

Not every field will apply to every item, but **nothing should enter “In Progress”** without passing a minimal level of clarity and classification.

---

## 🎯 Purpose

- Avoid starting vague or poorly scoped work.  
- Ensure each item is **understandable, classified and traceable**.  
- Keep the Kanban system predictable and analyzable (metrics, flow, learning).

---

## 1. General Readiness (applies to all items)

Before an item moves from **Backlog/Planned** to **Ready/In Progress**, confirm:

- [ ] **Clear Title** that expresses the intent of the work.  
- [ ] **Short Description** explaining what this item is about.  
- [ ] **Product Line** is set to *MVP Foundry Lab*.  
- [ ] **Swimlane / Phase** is marked as **Discovery** or **Delivery** (Component, Area, Phase or Label, depending on the tool).  
- [ ] **Owner / Assignee** is identified (or at least a responsible person is clear).  
- [ ] **No obvious immediate blocker** (or blocker is clearly documented).  

If any of these are missing, the item should **not** start.

---

## 2. Classification Fields (when applicable)

For items that represent **product work** (new mini-products, features, significant changes), make sure the main classification is set:

- [ ] **Application** (slug or product name)  
- [ ] **Product Category** (e.g. Application, API / Service, Game, DevOps, Security…)  
- [ ] **Product Type** (e.g. REST API, gRPC Service, SPA, Native App…)  
- [ ] **Platform** (Web, Mobile, Smart TV, Vehicle, etc.)  
- [ ] **Layer** (Backend, Frontend, Fullstack, Infra, etc.)  
- [ ] **OS** (Linux, Android, iOS, etc. — when applicable)  
- [ ] **Language** (Go, Java, Python, JavaScript, etc.)  
- [ ] **Stack** (Spring Boot, FastAPI, React, etc.)  
- [ ] **Complexity** (Foundation, Basic, Intermediate, Advanced, Expert)  
- [ ] **Priority** (Low/Medium/High or equivalent in the tool)  
- [ ] **Labels/Tags** set with appropriate keywords (e.g. `api`, `backend`, `security`, `mobile`, etc.)

> If an item is purely process-oriented (e.g. adjusting Kanban policy), use the fields that make sense and keep the rest empty.

---

## 3. Discovery Items — Extra Readiness

For **Discovery** items (Upstream lane), ensure:

- [ ] The **problem / opportunity** is stated in one or two sentences.  
- [ ] There is a **goal or outcome** for this Discovery (what we want to learn or decide).  
- [ ] Any known **constraints or assumptions** are listed (tech, scope, time, etc.).  
- [ ] It is clear **what will be produced** at the end (e.g. initial scope definition, architecture draft, technical spike result, personas/journey, etc.).  

A Discovery item should **not** start if we cannot say what is expected from it.

---

## 4. Delivery Items — Extra Readiness

For **Delivery** items (Downstream lane), ensure:

- [ ] **Acceptance criteria** are written in a simple, verifiable way (bullet points are enough).  
- [ ] The item is connected (via link or reference) to the related **Discovery**, **Epic** or **Application**.  
- [ ] The **technical approach** is at least outlined (or explicitly marked as a spike if unknown).  
- [ ] Any strong external **dependencies** (other tasks, tools, credentials, environments) are known.  

A Delivery item should be actionable by an engineer without needing a separate meeting just to understand “what is this?”.

---

## 5. Global Application Index (when relevant)

When the item represents **a new application/mini-product**:

- [ ] The application appears (or is planned to appear) in the **Global Application Index** spreadsheet.  
- [ ] Its basic classification (Application, Product Category, Product Type, Platform, Language, Stack, Complexity) matches what we are using here.

This avoids divergence between boards, documentation and catalog.

---

## 6. Ready to Start?

An item is considered **Ready** when:

- its **intent is clear**;  
- the **basic classification** is in place (where applicable);  
- we know whether it is **Discovery or Delivery**;  
- there is **no obvious immediate blocker**;  
- there is a **reasonable idea of what “Done” looks like**.

If not, refine the item in **Backlog/Planned** or **Ready** before pulling it into **In Progress**.
