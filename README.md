# 💠 MVP Foundry Lab — Meta Repository

> *“A real-product engineering track inside the GedozTech Lab.”*

This repository is the **meta-hub** for the **MVP Foundry Lab** Product Line of the [**GedozTech Lab**](https://gedoz.tech).

While the GedozTech Lab describes the **overall ecosystem** (product lines, governance, processes, metrics and philosophy), this meta-repo focuses on:

- how the **MVP Foundry Lab** is organized;
- where to find its **boards, dashboards and repos**;
- which **process artifacts** apply to this Product Line.

For the full context of the Lab as a whole (mission, vision, governance, product lines, metrics), see the main [**GedozTech Lab**](https://gedoz.tech) overview.
  

---

## 🔗 Quick Links (MVP Foundry Lab)

**Global Application Index (all Product Lines)**  
- [Spreadsheet](https://docs.google.com/spreadsheets/d/1dyFXvGS-rbODOxoDIiyk9cxLhO9ioEQgI2s4JlchYO4)  

**Dashboards (MVP Foundry Lab)**  
- [Jira Dashboard](https://gedoztech.atlassian.net/jira/dashboards/10034)  
- [Azure DevOps Dashboard](https://dev.azure.com/gedoztech/mvp-foundry-lab/_dashboards/dashboard/826466b7-ee31-4434-b538-91d7942ffb09)  

**Boards — Task Management**  
Each mini-product is tracked in **one** management platform (no mirroring):

- [Jira](https://gedoztech.atlassian.net/jira/software/c/projects/MFL/issues)  
- [Azure Boards](https://dev.azure.com/gedoztech/mvp-foundry-lab/_workitems)  
- [Trello](https://trello.com/b/IJFaWr8m/mvp-foundry-lab)  
- [GitHub Projects & Issues](https://github.com/users/glaubergedoz/projects/2)  
- [GitLab Boards & Issues](https://gitlab.com/users/glaubergedoz/projects)  


**Product Repositories — Source Code**  
Each application lives in **one** code-hosting provider:

- [GitHub](https://github.com/glaubergedoz?tab=repositories&q=mfl-)  
- [Azure Repos](https://dev.azure.com/gedoztech/mvp-foundry-lab/_git/mvp-foundry-lab-meta)  
- [GitLab](https://gitlab.com/users/glaubergedoz/projects)  
- [Bitbucket](https://bitbucket.org/gedoztech/workspace/projects/MVPFOUNDRYLAB)  

**Process & Kanban Artifacts (this repo)**  
- Kanban Policy: [`docs/kanban-policy.md`](./docs/kanban-policy.md)  
- Board Guidelines: [`docs/board-guidelines.md`](./docs/board-guidelines.md)  
- Definition of Ready: [`docs/definition-of-ready.md`](./docs/definition-of-ready.md)  
- Definition of Done: [`docs/definition-of-done.md`](./docs/definition-of-done.md)  
- Kaizen Log: [`docs/process/kaizen-log.md`](./docs/process/kaizen-log.md)  
- Metrics History: [`docs/process/metrics-history.md`](./docs/process/metrics-history.md)  
- Process Notes: [`docs/process/process-notes.md`](./docs/process/process-notes.md)  


---

## 🧩 What is the MVP Foundry Lab?

The **MVP Foundry Lab** is the Product Line dedicated to:

- building **small, real, deployable MVPs**;  
- exercising **end-to-end product delivery** (Discovery → Delivery → Deployment → Evolution);  
- applying the GedozTech Lab’s principles to **fewer, deeper, more realistic** products.

Each mini-product aims to look and behave like a **real product in a real company**:

- realistic feature scope;  
- production-grade stacks;  
- tests and security baselines;  
- CI/CD and deployment to realistic environments;  
- traceable work in Kanban boards.

This meta-repo centralizes the **shared standards** for this Product Line; each mini-product lives in its own repository and links back here when needed.


---

## 📁 Repository Structure (Minimal Initial Layout)

```text
mvpfoundrylab-meta/
├── README.md                      # this file (entry point for the Product Line)
├── manifest.md                    # identity, purpose and principles of MVP Foundry Lab
├── LICENSE
├── docs/
│   ├── architecture-guidelines.md # high-level conventions for solution design
│   ├── board-guidelines.md        # how boards map Discovery/Delivery + statuses
│   ├── definition-of-done.md      # Definition of Done
│   ├── definition-of-ready.md      # Definition of Ready
│   └── kanban-policy.md           # Kanban policy for this Product Line
├── docs/process/
│   ├── kaizen-log.md              # log of process improvements
│   ├── metrics-history.md         # historical notes on metrics & experiments
│   └── process-notes.md           # free-form notes about how we work
└── docs/templates/
    └── retrospective-template.md  # lightweight retrospective format
````

This structure is intentionally **minimal** for the initial launch and will evolve over time.

---

## 🚀 How to Use this Meta-Repo (for now)

* **New to the Lab?**
  Read the [**GedozTech Lab**](https://gedoz.tech) overview first to understand the bigger picture (mission, product lines, governance, metrics).

* **Interested in MVP Foundry Lab specifically?**

  * Start with [`manifest.md`](./manifest.md) for the Product Line identity.
  * Check [`docs/kanban-policy.md`](./docs/kanban-policy.md) for how flow is managed.
  * Explore the boards and dashboards (links above) to see the work in motion.
  * Use the global spreadsheet (link above) to locate concrete applications.

* **Contributions**
  This Product Line is currently **maintained by its creator** as part of a public learning and demonstration initiative.
  External contributions may be opened in the future, together with `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` guidelines.

