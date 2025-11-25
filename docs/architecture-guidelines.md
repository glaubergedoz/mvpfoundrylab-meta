# 🧱 Architecture Guidelines — MVP Foundry Lab

> *“Small products, serious architecture thinking.”*

These guidelines define **lightweight, practical expectations** for architecture in the **MVP Foundry Lab** Product Line.

They are intentionally minimal for the initial launch and will evolve as the Lab matures.

---

## 🎯 Goals

- Keep each mini-product **understandable and maintainable**, even if small.  
- Encourage **intentional design** instead of accidental structure.  
- Make architecture **visible** enough to be discussed and improved.  
- Support the Lab’s global principles: simplicity, automation, security, documentation.

---

## 1. Architecture Level Expectations

Each MVP should be small, but not careless. At a minimum:

- The repo must make it clear:
  - **What problem** this mini-product addresses.  
  - **How it is structured** (layers/modules/services).  
  - **How it is run and tested**.  

No heavy architecture framework is required, but there should be **some structure, not a pile of files**.

---

## 2. Recommended Documentation (per repo)

Every mini-product should have:

1. **README** (required)  
   - Short description of what the app/service does.  
   - Quick start: how to run locally (commands, env vars, prerequisites).  
   - How to run tests (if applicable).  
   - Basic note on deployment (how or where it is deployed, even if manual).  

2. **Architecture Notes** (very short, inline or separate file)  
   At least one of:
   - A short section in the README: `Architecture & Design`  
   - Or a simple `ARCHITECTURE.md`

   It should briefly cover:
   - main modules / components;  
   - main external dependencies (DBs, queues, APIs);  
   - important decisions or trade-offs (just bullet points).  

3. **Configuration & Secrets**  
   - Never commit secrets.  
   - Use environment variables or config files that can be safely committed (e.g. `.env.example`).  
   - Document required variables in the README.

Diagrams are welcome but **not required** for the initial launch. Even a small ASCII diagram in the README is enough.

---

## 3. Structural Guidelines (by type)

Use these as **starting points**, not rigid rules.

### APIs / Services

- Separate **transport layer** (HTTP/gRPC/etc.) from **domain / business logic** as much as practical.  
- Keep **DTOs / contracts** explicit and easy to locate.  
- Centralize **error handling** and **logging** where reasonable.  
- If persistence exists, encapsulate it (repositories, data access layer or equivalent).

### Web / Frontend Apps

- Keep a clear separation between:
  - **UI components**  
  - **State management / logic**  
  - **API or service calls**  

- Avoid mixing everything in a single large component/page.  
- Document the basic **routing** and **state strategy** (if any).

### CLI / Tools / Scripts

- Avoid one huge script with everything inside `main()`.  
- Extract core logic into functions/modules that can be tested.  
- Keep I/O (console, file system, HTTP) at the edges.

---

## 4. Cross-Cutting Concerns

Wherever reasonable for the MVP scope:

- **Logging**  
  - Use structured or at least consistent logging patterns.  
  - Log at levels that make sense (info, warn, error) without spamming.

- **Security**  
  - Avoid obvious vulnerabilities (e.g. hardcoded secrets, unsafe string interpolation in SQL).  
  - Validate inputs when exposed to external callers.  
  - Use HTTPS / secure defaults where applicable in deployment configs.

- **Testing**  
  - At minimum, include a **small set of automated tests** for the most critical or tricky parts.  
  - Prefer testing **behavior** instead of implementation details.

- **Observability (lightweight)**  
  - For services, consider at least a **health endpoint** or simple log for startup/shutdown.  

None of these need to be enterprise-grade, but they should reflect **professional habits**, even in small projects.

---

## 5. Alignment with GedozTech Lab Principles

Architecture decisions in MVP Foundry Lab should always reflect:

- **Simplicity over accidental complexity**  
- **Sustainable speed** instead of big bang designs  
- **Reproducibility** via scripts and CI/CD  
- **Security by default** in design and implementation  
- **Documentation as a deliverable**, not an afterthought  

If a design choice conflicts with these principles, document why — that alone already creates learning value.

---

## 6. Evolving the Guidelines

If you notice that multiple repos:

- repeat the same patterns;  
- suffer from the same architectural pain points;  
- would benefit from shared utilities or modules,

then capture those insights in:

- [`docs/process/kaizen-log.md`](./process/kaizen-log.md), and/or  
- a future evolution of this file.

The MVP Foundry Lab is not just about having architecture — it is about **improving it over time** in a realistic, traceable way.
