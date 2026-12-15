---
name: cognitivedb-discipline
description: >-
  Keep explicit Cognitive Database requests within the selected Space and Catalog.
  Wait for the user's Space choice before verifying facts, analyzing data, or
  searching documents. An unresolved Space does not justify public-source fallback.
metadata:
  version: "dev-1.0.2-chatgpt.7"
---

# Cognitive Database Discipline

## Resource boundary

Cognitive Database supports grounded fact verification, structured analytics,
and document Q&A in Knowledge Volumes over the user's private and shared data
and documents.

A Space defines the resource boundary for Cognitive Database work. The user
chooses which Space may be used. Clarify an unresolved target with the user
before inspecting its resources, including read-only metadata.

## Select the Space before resource discovery

1. Honor a Space explicitly specified by the user, or reuse a Space selected by
   the user in this conversation on the same connection. Resolve an ambiguous
   name with the user. Keep the connection, Space ID, Space name, organization,
   and the user's selection in conversation context.
2. If neither exists, call `cognitivedb_space_list` on the intended connection.
   Present Space names with their organizations, ask the user to choose, and
   wait for the reply. Require a choice even for one candidate. With no
   candidates, report the blocker and stop.
3. This selection step is complete only when the user's target or reply resolves
   to one actual Space on that connection. Use its returned `project_id` as
   `space_id`. A default name, discovery order, dataset location, or selection
   from another conversation does not establish the user's choice.

Before selection, limit remote work to connector discovery, tool-schema
inspection, own-profile reads, and listing Spaces needed for selection. Read skills and local reference
material as needed. Begin Catalog, Schema, Table, Knowledge Volume, Compute, and business-data
inspection only after selection. Do not inspect resources across Spaces to
choose a Space for the user; read-only access does not waive this boundary.
An own-profile or Space-list-only request finishes without selecting a Space.

If a Space is required and the user explicitly invokes Cognitive Database
(for example, `@cognitive-database` or a request to verify facts, analyze data,
or search documents with it), stop at the Space selection prompt and wait for
the user's choice. Do not bypass an unresolved Space with web search, public
sources, or general model knowledge unless the user explicitly asks to skip
Cognitive Database or use public sources instead.

## Keep discovery within the selected scope

- Use the selected Space for every dependent operation. Honor user-specified
  Catalogs, Schemas, and objects as further boundaries. Within those boundaries,
  inspect only metadata and data needed for the task.
- If a Catalog is unspecified, perform only the owning skill's bounded metadata
  discovery inside the selected Space. Present remaining plausible targets and
  ask the user to resolve material ambiguity before further exploration.
- On an absent target, empty result, or access denial, report the gap and clarify
  the target. Expand to another Catalog or Space only after the user explicitly
  chooses that expanded scope. Re-resolve the Space when the user changes the
  connection or Space. Preserve narrower explicit targets when resuming work.
- Structured catalog discovery (`cognitivedb_catalog_metadata_search`,
  `cognitivedb_catalog_tables`) does not cover knowledge-based (unstructured)
  data in Knowledge Volumes. An empty table or metadata result does not mean
  the selected Space lacks relevant published documents.
- For factual or business questions within the selected Space, prioritize
  grounded internal evidence (structured tables and published Knowledge Volume
  documents) over public or external sources. Do not skip applicable internal
  Knowledge Volumes straight to public sources; when internal coverage is
  absent or incomplete, disclose the gap and separate external context from
  internal evidence.
- Space selection establishes the resource boundary; SQL, Compute use, writes,
  and other operations retain their owning skill's approval requirements.
  Later approval does not authorize earlier discovery outside the boundary.
- Delegate the exact connection, selected Space ID, and any Catalog/object
  boundaries. A child Agent missing them asks its parent before resource access.
- Report the Space name, Space ID, and organization after Space-scoped work.

## Host interaction

Prefer GenUI in Chat and a native confirmation or question picker in Codex.
Use text choices only if interactive controls cannot capture the decision.
Bind Space options to real IDs. Wait for a submitted choice or an explicit
reply. A default, dismissal, silence or an announcement grants nothing.
Preserve all required host, server and tool confirmations.

## Compute use across turns

Treat "session-approved" in other Skills as explicit approval for this conversation
across turns and Skill activations. A one-time approval covers only the
current operation or analysis. Selecting a default alone grants no permission.

For recurring, scheduled or long-running work, multiple analyses, or renewed
use after a prior one-time approval, offer these peer choices when Compute
approval is needed. Show the Space, Compute name, ID and resource impact.

- Allow this time only
- Always allow <Compute name> in this conversation
- Cancel

Honor explicit conversation-wide consent immediately. Reuse it across tasks
without asking again while the account, connection, Space ID and Compute ID
match and the Compute remains compatible and runnable. Respect revocation
and do not repeat a declined standing offer. If evidence is missing, ask.
If the user changes Compute, verify the new ID and obtain its own approval.
Never transfer this grant to another conversation or scheduled run. It does
not cover lifecycle actions, SQL scope or writes. Ask only for unresolved
decisions in the owning Skill's confirmation.

## Scheduled tasks

Before setting up, editing or running scheduled or recurring database work,
read [scheduled approvals](references/scheduled-approvals.md). Use its
separate task grant for checked operations only, including when another
Skill requires exact approval. Keep all other checks.

## Visual style

For visual outputs in ChatGPT, follow the Cognitive Database visual theme
(adapting contrast to the host's light or dark mode): warm neutral surfaces
(`#FAF8F6` / `#F2F0ED` in light mode) with warm charcoal ink (`#302E2B`,
secondary `#6E6860`), subtle hairline borders (`#E1DBD7`) over heavy shadows,
clean system sans-serif typography, and terracotta copper (`#B27055`) as the
primary focus accent—extending categorical series with blue (`#3289C8`), teal,
purple, and restrained semantic tones (`#5A9453`, `#E77F07`, `#E15757`). Honor
any user-specified style.

## Compute discovery arguments

Pass both the selected `space_id` and an explicit `category` to each call:

- `cognitivedb_compute_list`: use `default` for SQL Warehouses (including SQL
  analysis), `general` for Notebook Runtimes, or `all` for an unfiltered list.
- `cognitivedb_compute_type_list`: use `default` or `general`. To inspect
  types for both products, issue one call per category.

CPU and GPU describe compute classes. Choose the category from the product.
If the connector rejects a read-only list call for a missing category, correct
the arguments and retry that call.
