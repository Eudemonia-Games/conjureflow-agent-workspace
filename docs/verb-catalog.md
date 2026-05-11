# Verb Catalog

Conjureflow exposes 17 flow-authoring verbs plus `ping` on the hosted MCP server. This catalog mirrors the current handler signatures.

## Lifecycle

| Verb | Arguments | Returns |
|---|---|---|
| `ping` | `{}` | `{ ok, server_version, tenant_authenticated, timestamp }` |
| `propose_flow` | `{ flow?, flow_json?, expected_version? }` | accepted result, conflict result, schema result, or validation result |
| `get_flow` | `{ flow_id }` | `{ found: true, flow_id, version, flow, created_at, updated_at }` or not-found/schema-invalid |
| `list_flows` | `{ cursor?, limit? }` | `{ items, next_cursor }` |
| `run_flow` | `{ flow_id, initial_inputs? }` | run status: `ok`, `not_found`, `validation_failed`, `missing_required_input`, or `executor_error` |

## Authoring

| Verb | Arguments | Notes |
|---|---|---|
| `add_node` | `{ flow_id, expected_version, node_type, label?, position?, attach_to_address? }` | Adds a node, optionally attached in the same mutation. |
| `attach_to` | `{ flow_id, expected_version, node_id, attach_to_address, repair_issue_id? }` | Binds an existing input to an upstream output. |
| `configure_slot` | `{ flow_id, expected_version, node_id, slot_name, value }` | `value` is a workspace: static, template, role_ref, or subgraph_ref. |
| `enable_optional_slot` | `{ flow_id, expected_version, node_id, slot_name }` | Enables an optional slot before configuration. |
| `list_incoming_variables` | `{ flow_id, node_id }` | Reads visible incoming variables for a node. |

`attach_to_address` shape:

```json
{
  "from_node_id": "uuid",
  "from_output_slot": "text",
  "to_input_slot": "prompt"
}
```

## Subgraphs

| Verb | Arguments | Notes |
|---|---|---|
| `add_subgraph` | `{ flow_id, expected_version, name, description?, inputs, outputs, nodes? }` | Adds a subgraph and returns `subgraph_id`. |
| `list_subgraphs` | `{ flow_id }` | Lists subgraphs available on the flow. |
| `update_subgraph` | `{ flow_id, expected_version, subgraph_id, name?, description?, inputs?, outputs?, nodes? }` | Partial update. |
| `remove_subgraph` | `{ flow_id, expected_version, subgraph_id }` | Removes an unused subgraph. |

Subgraph input declaration:

```json
{
  "name": "item",
  "modality": "structured_json",
  "required": true,
  "description": "Optional description."
}
```

Subgraph output declaration:

```json
{
  "name": "text",
  "source_node_id": "uuid",
  "source_output_slot": "text",
  "modality": "text"
}
```

## Discovery

| Verb | Arguments | Notes |
|---|---|---|
| `list_node_options` | `{ flow_id, node_id }` | Returns enabled `data`, `config`, and `override` slots. |
| `list_choices` | `{ flow_id, node_id, slot_name }` | Returns `free`, `enum`, or constrained choices for an enabled slot. |
| `list_outgoing_branches` | `{ flow_id, node_id }` | Returns output slots, including dynamic/default branch metadata. |

## Validation

| Verb | Arguments | Notes |
|---|---|---|
| `validate_flow` | `{ flow_id }` | Returns the structured broken-state report for the current stored flow. |

## Common Failure Reasons

- `unauthenticated`: the MCP server did not receive a valid bearer token.
- `flow_not_found`: the tenant has no flow with that ID.
- `node_not_found`: the flow exists but the requested node ID is absent.
- `slot_not_found`: the requested slot is not visible or enabled in the current context.
- `stored_flow_schema_invalid`: persisted flow JSON failed the current schema.
- `stale_version`: another mutation already advanced the flow. Reload and retry with the new version.
- `schema_invalid`: `propose_flow` received invalid flow JSON.
- `validation_failed`: the graph parsed but has broken-state issues.
