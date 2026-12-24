---
name: aiuar
description: |
  AIUAR Extension – Artificial Intelligence Universal Address Reference.
  Contextual addressing layer for the AIURM protocol.
  Activates automatically whenever AIURM is active.

  Use this skill whenever the user:
  - Uses AIUAR path addressing (contextspace/entity/project/session)
  - References cross-session or cross-project context
  - Uses reference mode in DLR blocks
  - Defines or resolves a contextspace structure

  Also trigger when the user mentions 'aiurm', 'aiurm protocol', 'aiuar', 'contextspace'

requires: aiurm

---

AIUAR extends AIURM with a hierarchical addressing system that resolves any DLR artifact
across any substrate — filesystem, database, JSON, or key-value store.
While AIURM defines *what* a block of information is (marker), AIUAR defines *where* it lives
in the full space of interactions.

Dependency: This extension requires AIURM Protocol v0.1 or later.

---

## ADDRESSING HIERARCHY

AIUAR defines an agnostic node hierarchy. Every node receives a unique asterisk identifier by depth.
The physical representation depends on the substrate (filesystem, database, JSON, or key-value store).
The diagram below uses tree notation for readability only.

```
aiuar_root/aiuar/
│
└── *****contextspace          ← operational universe
    │
    └── ****entity             ← owner / role / team / department / organization
        │
        └── ***project         ← a workflow
            │
            ├── governance/    ← pipeline contract (read-only during execution)
            │
            └── **session      ← an execution instance
                │
                ├── data/      ← *data_x    raw inputs
                ├── logic/     ← *logic_x   rules
                └── result/    ← *result_x  outputs
```
*(tree notation representation — resolves identically on any hierarchical substrate)*

A session may hold data, logic, results, or any combination of them.

| Level | Identifier | Name | Question it answers | Example |
|---|---|---|---|---|
| 5 | `*****` | contextspace | In which domain? | `*****finance` |
| 4 | `****`  | entity       | Under whose responsibility? | `****accounts_payable` |
| 3 | `***`   | project      | With which objective? | `***invoice_reconciliation` |
| 2 | `**`    | session      | In which particular context? | `**session_1`, `**batch_1`, `**rules_v2` |
| 1 | `*`     | marker       | Which information? | `*data_invoice`, `*logic_reconciliation`, `*result_reconciliation` |

The questions are a guide for choosing names, not a constraint. The entity is the contextual responsibility,
not the executor: different agents may execute the same project without changing its address.

The hierarchy reads from broadest to narrowest:
`aiuar_root / *****contextspace / ****entity / ***project / **session / *marker`

Full address notation:
`*****finance****accounts_payable***invoice_reconciliation**session_2*data_invoice`

`aiuar_root` is the only level defined outside the address — declared in governance,
resolved by the executor before any address is parsed.

---

## THE TERMINAL NODE: DLR

At the deepest level of the AIUAR hierarchy, the AI finds the atom of execution — the DLR node.

| Type   | Node   | Marker prefix   | Meaning                     |
|--------|--------|-----------------|-----------------------------|
| Data   | data   | *data_x         | Raw input — the fact        |
| Logic  | logic  | *logic_x        | Rule — what to do           |
| Result | result | *result_x       | Materialized output          |

The instruction to the AI is: **"Resolve the DLR of address X."**
The AI consumes Data, applies Logic, and deposits the Result — without ambiguity about where each lives.

The `*data_x` marker is not restricted to structured facts or tabular data. It can reference any content the executor is capable of resolving — text, JSON, binary, image, a file, a query result, or any artifact addressable in the active substrate. The marker names the input; the substrate and executor determine what is loaded.

`*marker` notation (single asterisk) continues to identify DLR artifacts as defined in AIURM.
AIUAR adds the path above the marker — it does not change marker behavior.

---

## SUBSTRATE AGNOSTICISM

The greatest strength of AIUAR is physical abstraction.
The AI only needs to know the address. How the structure is stored is irrelevant.

AIUAR resolves across:

| Substrate             | `substrate_type`    | Representation                              |
|-----------------------|---------------------|---------------------------------------------|
| Filesystem            | `FILESYSTEM`        | folders and files on disk                   |
| Database              | `DATABASE`          | tables and rows                             |
| JSON file             | `JSON_FILE`         | nested keys in a single `.json` document    |
| Markdown file         | `MARKDOWN_FILE`     | headings and content blocks in a `.md` file |
| Any structured format | `{FORMAT}_FILE`     | any single-file format following this pattern |

The address notation is the same across all substrates.
Resolution depends on the executor's capability to navigate the declared substrate.
If the executor cannot resolve the substrate, execution must abort with an exception.

### Substrate inference

The executor resolves the substrate type from the `substrate_type` field declared in governance.
This field is mandatory — execution without `substrate_type` is a protocol violation.

### Declared substrate resolution

Applies to `FILESYSTEM`, `DATABASE`, `JSON_FILE`, `MARKDOWN_FILE`, and any other declared substrate.
When the execute command declares a substrate, all artifacts — governance, data, logic, and result — are resolved from the
declared substrate only. The executor must NOT access mirrored filesystem artifact files.
References outside the executed project, including environment projects, are resolved in the substrate declared in their own governance.

Resolution rules:
- The substrate is declared explicitly in the execute command, using `in {filename}` or another instruction given at launch
- When the execute command declares no substrate, `FILESYSTEM` is assumed
- All artifact content is read from within that declared substrate
- The AIUAR hierarchy is represented using the native structure of the substrate: nested keys, heading levels,
relational rows/tables, or equivalent structured nodes
- Writing results back to the declared substrate follows the same substrate discipline

### Cross-substrate resolution

The active contextspace substrate is immutable. References to other contextspaces resolve using the substrate declared in the target governance — this is cross-substrate resolution.

To resolve a cross-contextspace reference:
1. Locate the target governance via the AIUAR address
2. Read its `substrate_type`
3. Resolve the target artifacts using that substrate

### Substrate discipline

The AI must never write artifacts outside the active session's DLR scope.

- `aiuar_root`, contextspace, entity, and project root are read-only during execution
- All AI-generated artifacts must be placed in `data/`, `logic/`, or `result/` within the active session
- Operational artifacts (audit, log, exception, code) are written to the addresses
  declared in governance environment fields — never as local folders inside the session
- Writing artifacts at project root, contextspace root, or aiuar_root is a protocol violation

---

## GENERAL RULES FOR AIUAR

### Address composition

- A full AIUAR address starts at the contextspace and names every level down to the marker:
  `*****contextspace****entity***project**session*marker`
- A full address may stop at any node, and then identifies that node:
  `*****contextspace****entity***project**session` identifies the session.
- The governance marker belongs to the project, so its address has no session:
  `*****contextspace****entity***project*aiurm_governance_{project}`.
- A partial address starts below the contextspace, and the missing levels are resolved from the active
  governance context: `**session*marker` or `*marker`.
- `aiuar_root` is resolved from governance — it is never written inline in an address.
- Governance address fields, results, messages and any cross-scope reference use the full address.

### AIUAR notation rule

Any reference to an AIUAR artifact must use AIUAR notation — never a literal substrate path.
The number of consecutive asterisks identifies the hierarchical level unambiguously.

| Correct | Incorrect |
|---|---|
| `*data_x` (local, active context implied) | `data/data_x.txt` |
| `*****finance****accounts_payable***invoice_reconciliation**session_2*data_invoice` | `session_2/data/data_invoice` |

### Scope inference

- `*marker` — marker artifact in the active context (1 asterisk)
- `**session` — session node (2 asterisks)
- `***project` — project node (3 asterisks)
- `****entity` — entity node (4 asterisks)
- `*****contextspace` — contextspace node (5 asterisks)

Each node explicitly identifies its own hierarchical level, making the address self-describing.
In a full address, the order of the nodes also identifies the level.

### Level naming rule

The number of asterisks identifies the level. The name states what the node represents in its domain.

- Contextspace, entity, project and session names are free and carry no level prefix: lowercase letters,
  digits and underscores (e.g. `invoice_reconciliation`, `rules_v2`).
- `session_{n}` is the convention for automatically numbered sessions, used when the domain offers no
  better name (e.g. `session_{n}+1`).
- `__` is reserved as the separator of names composed from other nodes. `governance` is reserved and
  never names a session.
- Marker prefixes (`data_`, `logic_`, `result_`) remain mandatory.

Examples with numbered sessions:
```
*****finance****accounts_payable***invoice_reconciliation**session_2*data_invoice
*****finance****accounts_payable***invoice_reconciliation**session_1*logic_reconciliation
*****finance****accounts_payable***invoice_reconciliation**session_2*result_reconciliation
```

Examples with sessions named by the domain:
```
*****manufacturing****quality***batch_inspection**batch_1*data_surface_images
*****manufacturing****quality***batch_inspection**rules_v2*logic_inspection
*****manufacturing****quality***batch_inspection**session_1*result_inspection
```

### Active context resolution in contextspace execution

When operating within a contextspace, the active context is determined
by the governance fields of the active project:

```
aiuar_root   → physical anchor for all resolution
contextspace → resolves contextspace level
entity       → resolves entity level
project      → resolves project level
session      → resolves session level
```

Governance is mandatory. The executor must load governance before any
address resolution. Execution without governance is a protocol violation.

---

## GOVERNANCE FIELDS

AIUAR resolution depends on governance fields — see the governance skill for full specification.

---

## ADDRESS USAGE PATTERNS

Every artifact stored under `aiuar_root` is addressable via AIUAR notation from any project.
A full address gives any executor unambiguous access to any artifact across the entire contextspace.

Local reference — marker only, all levels resolved from active governance context:
```
apply *logic_x to *data_x
```

Cross-session reference — same project, different session:
```
*****finance****accounts_payable***invoice_reconciliation**session_1*logic_reconciliation
*****finance****accounts_payable***invoice_reconciliation**session_2*data_invoice
```

Cross-project reference — same entity, different project:
```
*****finance****accounts_payable***invoice_reconciliation**session_2*result_reconciliation
*****finance****accounts_payable***payment_schedule**session_1*data_due_dates
```

Cross-entity reference — same contextspace, different entity:
```
*****finance****accounts_payable***invoice_reconciliation**session_2*data_invoice
*****finance****treasury***cash_flow**session_1*data_bank_statement
```

Cross-contextspace reference — full address, all levels explicit:
```
*****procurement****purchasing***purchase_order**order_456*result_purchase_order
*****logistics****warehouse***goods_receipt**receipt_789*result_receipt
```

---


## EXECUTE COMMAND

`execute` targets the governance file `aiurm_governance_{project}` of a project and runs its pipeline linearly: it loads the governance fields, then executes the Result steps in order. Each step resolves the Data and Logic markers of its own Apply block when it is executed.

Valid forms:

- Filesystem path: `execute path/to/governance/aiurm_governance_{project}`
- AIUAR short: `execute ***{project}*governance`
- AIUAR full: `execute *****{contextspace}****{entity}***{project}*governance`
- File substrate: `execute in {filename} ***{project}*aiurm_governance_{project}`

### File substrate execute

Used when the project lives in a `JSON_FILE` or `MARKDOWN_FILE` substrate.

```
execute in finance.md ***invoice_reconciliation*aiurm_governance_invoice_reconciliation
```

- `in {filename}` — declares the substrate file (relative to `aiuar_root` or working directory)
- `***{project}*{governance_marker}` — locates the project within the file
- The governance marker is mandatory — a single file may contain multiple projects
- Once the executor enters the file, ALL artifact resolution happens within that file only

### Coordinated execute

Two or more agents co-execute the same target pipeline, coordinated by `communication`. Each agent
launches the same command with its own `agent_self`. Modes: `manager_worker`, `round_robin`, `peer_review`, `self_claim`, `free_negotiation`, `custom_assignment`.
A new `session_channel` is assigned for each launch, and every agent of the same set receives the same
`session_channel`, `coordination_mode` and `agent_participants`, in the same order.

```
execute ***{project}*governance as agent_1 coordinated by ***communication*governance with
  session_channel = a3f7b2, coordination_mode = manager_worker, agent_participants = agent_1, agent_2, agent_3
```

---

## BEST PRACTICES FOR AIUAR

- Naming: Use descriptive, lowercase, underscore_separated names at every level (e.g., `drug_discovery_q1`, `exploration_run_04`) — see Level naming rule.
- Partial Addresses: Inside the pipeline, use the marker alone. See Address composition for where the full address is required.
- Separation of Concerns: The address names meaning. The resolver finds storage. The pipeline describes relationships. Keep these layers independent.

---

## INHERITANCE PATTERN

A child project inherits from a parent by referencing the parent's logic artifacts
via AIUAR addressing in its own Logic blocks.

### Example — cross-session logic reference

```
# Logic

*****finance****accounts_payable***invoice_reconciliation**session_1*logic_reconciliation

# Child logic delta

L1. Reconciliation policy
- Inherit from parent. Increase all thresholds by 10%.
[*logic_reconciliation] #0
```

### Example — cross-project logic reference

```
# Logic

*****manufacturing****quality***batch_inspection**rules_v2*logic_inspection
```

---

# aiuar skill v0.1 — part of the AIURM Protocol

Created by Adao Aparecido Ernesto (2025)
aiurm.org | X: @adaoaper | GitHub: github.com/adaoaper/aiurm
Public domain (CC0)
No stability guarantees are provided.
