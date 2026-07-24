---
name: servicenow
description: Answering questions about a ServiceNow instance — its scripts, business rules, flows, workflows, tables, records, SLAs, events, or configuration — and about ServiceNow the product (APIs, docs, known errors, community solutions). Use when the question mentions ServiceNow, GlideRecord, a sys_ table, an instance, or a ServiceNow artifact type.
---

# ServiceNow

The `servicenow` MCP server backs this skill. Four search corpora plus live-instance
reads. Picking the right corpus first matters more than query phrasing — they hold
disjoint content, and searching the wrong one returns confidently irrelevant results.

## Which tool

**Search — pick by where the answer lives, not by topic.**

| Question shape | Tool | Holds |
|---|---|---|
| "what does *our* code do", "do we have a rule for X" | `search_instance` | Application files indexed from the instance: Script Includes, Business Rules, Flows, Playbooks, legacy Workflows |
| "how do I use GlideRecord", "what does this API do" | `search_docs` | Official product docs (Australia + Zurich releases) |
| "how should we implement X", "is this a known bug" | `search_knowledge` | Inkling ebooks, MyNow best-practice assets, Known-Error (KB) articles |
| "how did others solve this", "why am I seeing this error" | `search_community` | community.servicenow.com threads |

Instance code search is instance-aware and takes an `instance` param; the other three
are global. If unsure which instance, `list_instances` first.

**Navigate code** — `search_instance` finds *a* chunk; these traverse from it:

- `find_symbol` — go-to-definition. Scoped artifacts use ServiceNow's own FQN
  (`sn_hr_core.hr_Case.canEditCase`); global scope omits the prefix.
- `find_callers` — the inverse: who depends on this symbol.
- `find_related` — semantic neighbours + ref-graph traversal from a record.
- `find_table_references` — everything touching a table, both GlideRecord queries
  and record-table fields (e.g. Business Rules *on* `incident`).
- `get_chunk` — full text of a chunk. **Pass `chunk_id` values from other tools
  verbatim; never construct one.** They look like `<sys_id>:<field>:<symbol>` but
  carry `:N` suffixes when the AST chunker splits oversize chunks.

**Live instance** — reads straight from ServiceNow, not the index:

- `get_record` — one record by sys_id, dot-walking supported.
- `list_records` — query any table. Note: system properties are *records* in
  `sys_properties`, so a property name goes through `list_records` with
  `query='name=<prop>'`, not `get_record`.
- `get_table_schema` — fields, types, choices, reference qualifiers, and the
  inheritance chain.
- `list_record_versions` / `diff_record` — version history for `sys_metadata`
  descendants. Does **not** cover operational tables (incident, change_request) —
  those use `sys_audit`, unsupported.
- `trace_event` — producers (`gs.eventQueue` callers) and consumers of an event.

Full argument schemas: `reference/mcp-tools.md`.

## Workflows

**"Why did this fire?"** — start at the artifact, not the symptom. `find_table_references`
on the table to get every rule touching it, then `get_chunk` the candidates to read
conditions. For event-driven behaviour, `trace_event` instead — it resolves both ends
in one call.

**"What changed?"** — `list_record_versions` for the history, then `diff_record` between
two versions. For a record that has drifted over many updates, pass `history: true` to
get a snapshot of the older end plus one diff per transition, rather than diffing
pairwise. Encoded-query fields (condition, filter) render a decoded line alongside
the raw value.

**"Is this a platform bug or ours?"** — `search_knowledge` first (Known-Error articles
carry Description / Steps to Reproduce / Workaround and a linked PRB), then
`search_community` for whether others hit it. Only then dig into instance code.

**Cite sources.** Every search tool returns a URL per hit. Quote it — the instance ones
are deep links to the record, and they're how a claim gets verified.
