# Conjureflow Agent Instructions

Use these instructions when authoring Conjureflow flows from this workspace.

## Activation

If the user asks about Conjureflow flows, load this file before doing work. The configured Conjureflow MCP server is the only safe mutation surface. Do not persist flow changes by editing example JSON files unless the user explicitly asks to update examples or documentation.

## Mental Model

Conjureflow flows are procedural. There is no separate edge list. Nodes expose input slots and output slots. Edges emerge from template tokens such as:

```text
{{ nodes.<node_id>.outputs.<slot_name> }}
```

Use discovery before mutation:

1. Create or load a flow.
2. List node options.
3. Inspect choices for constrained slots.
4. Configure slots with static, template, role_ref, or subgraph_ref workspaces.
5. Validate.
6. Run only when the user wants execution and required credentials are available.

## Core Flow Shape

```json
{
  "id": "uuid",
  "tenant_id": "uuid",
  "name": "Flow name",
  "version": 1,
  "nodes": [],
  "subgraphs": {}
}
```

Every node has:

```json
{
  "id": "uuid",
  "type": "node.type",
  "label": "Readable label",
  "position": { "x": 0, "y": 0 },
  "workspaces": {},
  "enabled_optional_slots": []
}
```

Workspace kinds:

- `static`: `{ "kind": "static", "value": <json-value> }`
- `template`: `{ "kind": "template", "template": "{{ nodes.<id>.outputs.<slot> }}" }`
- `role_ref`: `{ "kind": "role_ref", "role_name": "..." }`
- `subgraph_ref`: `{ "kind": "subgraph_ref", "subgraph_id": "uuid" }`

## Verb Catalog

Lifecycle:

- `ping({})`
  - Returns `{ ok, server_version, tenant_authenticated, timestamp }`.
- `propose_flow({ flow, expected_version? })` or `propose_flow({ flow_json, expected_version? })`
  - Validates and persists a new flow or version.
  - Returns accepted status, flow id, and version, or an accepted-false reason.
- `get_flow({ flow_id })`
  - Returns `{ found: true, flow_id, version, flow, created_at, updated_at }` or `{ found: false, ... }`.
- `list_flows({ cursor?, limit? })`
  - Returns flow summaries and `next_cursor`.
- `run_flow({ flow_id, initial_inputs? })`
  - Runs the current stored version synchronously.
  - Returns `status: "ok"`, `missing_required_input`, `validation_failed`, `not_found`, or `executor_error`.

Authoring:

- `add_node({ flow_id, expected_version, node_type, label?, position?, attach_to_address? })`
  - Adds a node and optionally attaches one of its inputs in the same mutation.
- `attach_to({ flow_id, expected_version, node_id, attach_to_address, repair_issue_id? })`
  - Connects an existing node input to an upstream output.
- `configure_slot({ flow_id, expected_version, node_id, slot_name, value })`
  - Sets a workspace value on an enabled slot.
- `enable_optional_slot({ flow_id, expected_version, node_id, slot_name })`
  - Enables an optional slot before configuring it.
- `list_incoming_variables({ flow_id, node_id })`
  - Returns the variables visible at a node.

Subgraphs:

- `add_subgraph({ flow_id, expected_version, name, description?, inputs, outputs, nodes? })`
  - Adds a reusable subgraph definition.
- `list_subgraphs({ flow_id })`
  - Lists subgraphs available on a flow.
- `update_subgraph({ flow_id, expected_version, subgraph_id, name?, description?, inputs?, outputs?, nodes? })`
  - Partially updates a subgraph definition.
- `remove_subgraph({ flow_id, expected_version, subgraph_id })`
  - Removes an unused subgraph.

Discovery:

- `list_node_options({ flow_id, node_id })`
  - Returns enabled `data`, `config`, and `override` slots with binding state.
- `list_choices({ flow_id, node_id, slot_name })`
  - Returns accepted values for an enabled slot, usually `free` or `enum`.
- `list_outgoing_branches({ flow_id, node_id })`
  - Returns output slots and dynamic/default branch metadata.

Validation:

- `validate_flow({ flow_id })`
  - Returns `{ ok: true, report }` or a not-found/schema-invalid result.
  - Issue IDs are stable for a given issue context and can feed `attach_to(repair_issue_id)`.

All mutation verbs except `propose_flow` require `expected_version`. On `stale_version`, reload the flow, explain that another write won the race, and retry with the current version if the requested change still applies.

## Standard Authoring Loop

Use this loop for most requests:

1. `ping({})`
2. `propose_flow({ flow })` for a new flow, or `get_flow({ flow_id })` for an existing one.
3. `list_node_options({ flow_id, node_id })`
4. `list_choices({ flow_id, node_id, slot_name })` for enum or constrained slots.
5. `configure_slot(...)`, `add_node(...)`, `attach_to(...)`, or subgraph verbs with the current version.
6. `validate_flow({ flow_id })`
7. `run_flow({ flow_id, initial_inputs })` only when execution is requested.

## Mutation Safety

- Never guess `expected_version`; read the current version first.
- Never inline tenant API keys in files or reports.
- Use placeholders in docs and examples.
- Treat broken-state reports as repair instructions. Do not hide validation issues.
- Prefer `attach_to(repair_issue_id)` when the report identifies a repairable relationship issue.
- If a marketplace, billing, ownership, publishing, or account-level action is requested, explain that it belongs in the dashboard, not MCP.

## Common Node Types

- `compute.template-string`: input `template`, output `text`.
- `http.request`: inputs `url`, `method`, optional `body`; output `response`. `method` enum: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`. `body` is hidden when method is `GET`.
- `openai/gpt-5`: input `prompt`; optional config `system_prompt`, `max_tokens`, `temperature`; output `text`.
- `control.router`: inputs `selector`, `branches`, optional `strict`; dynamic outputs named by branches.
- `control.foreach`: inputs `collection`, `body`; optional `max_iterations`, `concurrency`, `on_iteration_failure`; body uses `subgraph_ref`.

## Anti-Patterns

- Do not edit example JSON and claim the server flow changed.
- Do not create marketplace, billing, transfer, or publish verbs.
- Do not read or expose secrets.
- Do not run provider-backed flows unless the user has explicitly configured required BYO credentials.
- Do not skip validation after mutations.
