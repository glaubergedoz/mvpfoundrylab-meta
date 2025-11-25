# 🗺️ Board Guidelines — MVP Foundry Lab

> *“Same flow, different tools.”*

These guidelines describe **how the conceptual Kanban model** of the **MVP Foundry Lab** is implemented across different management tools:

- Jira  
- Azure Boards  
- Trello  
- GitHub Projects & Issues  
- GitLab Boards & Issues  

They complement the **Kanban Policy** ([`docs/kanban-policy.md`](kanban-policy.md)) and are intentionally lightweight for the initial launch.

---

## 🎯 Conceptual States

All boards must map to these **conceptual states**:

1. **Backlog / Planned**  
2. **Ready**  
3. **In Progress**  
4. **Review**  
5. **Testing / Deploy** (Delivery-only, when applicable)  
6. **Done / Closed**  
7. **Blocked** (flag/label, not necessarily a separate column)

The **exact column names** differ by tool, but they should always represent this same flow.

---

## 🧭 Discovery vs Delivery (Lanes / Phases)

The MVP Foundry Lab uses a **dual-lane model**:

- **Discovery (Upstream)**  
- **Delivery (Downstream)**  

Each tool uses a slightly different mechanism to mark the lane/phase:

- **Jira**  
  - Field: **Components**  
  - Values: `Discovery`, `Delivery`  

- **Azure Boards**  
  - Field: **Area Path**  
  - Values: `Discovery`, `Delivery`  

- **GitHub Projects & Issues**  
  - Field: **Phase** 
  - Values: `Discovery`, `Delivery`  

- **Trello**  
  - Marker: **Labels**  
  - Values: `Discovery`, `Delivery`  

- **GitLab Boards & Issues**  
  - Marker: **Labels**  
  - Values: `Discovery`, `Delivery`  

Every item **must** be identifiable as Discovery or Delivery by at least one of those mechanisms.

---

## 🔁 Status Mapping by Tool

Below is the recommended mapping from **conceptual states** to **tool-specific columns/statuses**.  
You don’t need to memorize this; use it as a reference when adjusting boards.

### Jira

Conceptual → Jira Status / Column:

- **Backlog / Planned** → `Backlog`  
- **Ready** → `Ready`  
- **In Progress** → `In Progress`  
- **Review** → `Review`  
- **Testing / Deploy** → `Testing` / `Deploy`  
- **Done / Closed** → `Done`  
- **Blocked** → `Blocked` (status or label, when available)

### Azure Boards

Conceptual → Azure State / Column:

- **Backlog / Planned** → `Backlog`  
- **Ready** → `Ready`  
- **In Progress** → `In Progress`  
- **Review** → `Review`  
- **Testing / Deploy** → `Testing` / `Deploy`  
- **Done / Closed** → `Done`  
- **Blocked** → tag/flag `Blocked` when relevant

### Trello

Conceptual → Trello List:

- **Backlog / Planned** → `Backlog`  
- **Ready** → `Ready`  
- **In Progress** → `In Progress`  
- **Review** → `Review`  
- **Testing / Deploy** → `Testing` / `Deploy`  
- **Done / Closed** → `Done`  
- **Blocked** → label `Blocked` or dedicated `Blocked` list

### GitHub Projects & Issues

Conceptual → GitHub Project Column:

- **Backlog / Planned** → `Backlog`  
- **Ready** → `Ready`  
- **In Progress** → `In Progress`  
- **Review** → `In Review`  
- **Testing / Deploy** → `Testing` / `Deploy`  
- **Done / Closed** → `Done`  
- **Blocked** → label `blocked` (or equivalent)

### GitLab Boards & Issues

Conceptual → GitLab Column / State:

- **Backlog / Planned** → `Open` (initial column)  
- **Ready** → `Open` (with an explicit label/flag like `Ready`)  
- **In Progress** → `In Progress`  
- **Review** → `Review`  
- **Testing / Deploy** → `Testing` / `Deploy`  
- **Done / Closed** → `Closed`  
- **Blocked** → label `Blocked`  

---

## 🧾 Minimum Fields per Item

For the **MVP Foundry Lab**, try to keep at least these fields filled whenever they make sense:

- Application  
- Product Category  
- Product Type  
- Platform  
- Layer  
- OS  
- Language  
- Stack  
- Complexity  
- Priority  
- Labels/Tags  
- Discovery/Delivery Indicator (`Component`, `Area`, `Phase` or `Label` depending on the tool)

These fields support the **Global Application Index**, metrics and future analytics.

---

## 📌 Simple Rules of Thumb

- If a board feels **different** from this model, it should be a conscious experiment, not an accident.  
- If a status/column is added, ask: *“Which conceptual state does this represent?”*  
- If confusion appears often (e.g. people don’t know where a card belongs), log it in:
  - [`docs/process/process-notes.md`](process/process-notes.md), or  
  - [`docs/process/kaizen-log.md`](process/kaizen-log.md).

The goal is not rigid uniformity — it is a **coherent system** that supports learning, traceability and realistic practice across heterogeneous tools.
