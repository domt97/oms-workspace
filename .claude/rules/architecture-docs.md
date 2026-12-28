---
paths:
  - "architecture/**"
---
# Writing the architecture docs

- **Describe the system as it is now.** No PR numbers, dates of change, "BREAKING (date)" or "live once merged" notes: git
  and the ADRs keep the history.
- **One fact, one place.** Structural facts (endpoints, events, tables, listeners) come from `architecture/generated/`.
  Facts that cross a repo boundary live here in `architecture/`. Facts about the inside of one repo live in that repo's
  `CLAUDE.md` or docs. Link to a fact; do not copy it.
- **Never edit `architecture/generated/` by hand.** `scripts/extract_facts.py` writes it. A "Contract check failed" or
  "No contract schema" note in it means the code, the contract or the script needs fixing first.
- **Same-PR rule.** A change that adds or changes a REST endpoint, event, table or aggregate updates `domain-map.md` and
  `integration.md` in the same piece of work.
- **A new event** gets a schema in `contracts/events/` whose `description` says "Published by <service>" (the contract
  check reads that line) and a row in `integration.md`.
- **Business rules** are decided by the user only. Do not add a rule or change a status (✅ 🟢 🟡 ❓) on your own.
- **`business-requirements.md` explains the needs in plain words and decides nothing.** A change that builds a feature or switches it
  on, or a new decision, updates the states it gives (sections 3 to 9) in the same PR.
- **`requirements/` describes each function for people** (steps, texts, limits, acceptance criteria). It repeats page texts and limits on purpose;
  rules are linked by id and decided only in `business-rules.md`. A change of a rule, a page's behaviour or texts, a service's behaviour without
  a page, or a function's state updates its function there in the same piece of work.
- **`design/` describes how each built function works inside** (steps, transaction, races, repeats, errors, messages, tests). It explains the code and
  decides nothing: code wins, and endpoint lists, rules and reasons stay in their documents. A change of a function's behaviour, limits, class names
  or tests updates its table there in the same piece of work.
- **`open-questions.md` holds open items only.** When one is resolved, delete it.
- **A `plans/` folder in `architecture/` holds working plans** (none now) for a decided rollout still in progress. ADRs, business rules and
  contracts win over a plan; update a plan when a step changes it, and delete it when its last step ships.
