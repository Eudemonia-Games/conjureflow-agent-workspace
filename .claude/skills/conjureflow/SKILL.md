---
name: conjureflow
description: Build, modify, validate, and run multimedia AI flows on Conjureflow via MCP. Use whenever the user asks to author, inspect, repair, or execute a Conjureflow flow.
---

# Conjureflow Skill

## 1. Activation Rule

Load this skill whenever the user asks anything about Conjureflow flows, flow nodes, Conjureflow MCP tools, hosted workflow authoring, flow validation, or flow execution.

The Conjureflow MCP tools are the only mutation surface. Do not treat JSON files in this workspace as a live database. The examples are references only. To create or change a flow, call the configured `conjureflow` MCP server.

If the user asks for billing, marketplace publishing, account settings, ownership transfer, visibility changes, or tenant administration, do not invent MCP verbs. Those actions are dashboard-only.

## 2. Mental Model

Conjureflow is a procedural flow authoring system. A flow is a list of nodes plus optional subgraphs. Nodes have input slots, output slots, workspace values, and optional slots. There is no first-class edge array in the flow JSON.

Relationships are created through workspace values:

- `static`: literal JSON data.
- `template`: references upstream outputs with canonical tokens.
- `role_ref`: runtime-resolved role input.
- `subgraph_ref`: points a control node at a subgraph body.

Canonical token form:

```text
{{ nodes.<node_id>.outputs.<slot_name> }}
```

The usual authoring path is:

```text
propose or load -> discover options -> inspect choices -> mutate -> validate -> run
```

Agents should discover what is currently valid instead of guessing parameter names or enum values from memory.

## 3. Flow Shape

Minimum flow:

```json
{
  "id": "11111111-1111-4111-8111-111111111111",
  "tenant_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "name": "Example flow",
  "version": 1,
  "nodes": [],
  "subgraphs": {}
}
```

Node shape:

```json
{
  "id": "22222222-2222-4222-8222-222222222222",
  "type": "compute.template-string",
  "label": "Template",
  "position": { "x": 0, "y": 0 },
  "workspaces": {
    "template": { "kind": "static", "value": "Hello" }
  },
  "enabled_optional_slots": []
}
```

Subgraph shape:

```json
{
  "id": "33333333-3333-4333-8333-333333333333",
  "name": "Loop body",
  "description": "Body executed for each item.",
  "inputs": [],
  "outputs": [],
  "nodes": []
}
```

Slot names are snake_case. IDs are UUIDs. Node positions are numeric `{ "x": number, "y": number }`.

## 4. Verb Catalog

### ping

Signature:

```json
{}
```

Use it to verify the MCP transport and bearer authentication.

Returns:

```json
{
  "ok": true,
  "server_version": "0.0.0",
  "tenant_authenticated": true,
  "timestamp": "..."
}
```

If `tenant_authenticated` is false, stop and ask the user to check their agent MCP config and bearer token environment.

### propose_flow

Signature:

```json
{
  "flow": {},
  "expected_version": 1
}
```

Alternative:

```json
{
  "flow_json": {},
  "expected_version": 1
}
```

`flow` or `flow_json` is required. `expected_version` is optional and positive integer when present.

Use it to create a new flow or persist a complete new version. The server parses `FlowSchema`, runs graph validation, and persists atomically.

Common returns:

- `{ "accepted": true, "flow_id": "...", "version": 1 }`
- `{ "accepted": false, "reason": "schema_invalid", "issues": [...] }`
- `{ "accepted": false, "reason": "validation_failed", "report": ... }`
- `{ "accepted": false, "reason": "name_conflict", "message": "..." }`
- `{ "accepted": false, "reason": "flow_id_conflict", "message": "..." }`

On schema errors, surface the issues directly and fix the shape. On validation errors, repair the graph and retry.

### get_flow

Signature:

```json
{
  "flow_id": "uuid"
}
```

Loads the current version of a tenant flow.

Returns either:

```json
{
  "found": true,
  "flow_id": "uuid",
  "version": 1,
  "flow": {},
  "created_at": "...",
  "updated_at": "..."
}
```

or:

```json
{
  "found": false,
  "flow_id": "uuid"
}
```

If the stored JSON no longer parses, the return includes `reason: "stored_flow_schema_invalid"` and Zod issues.

### list_flows

Signature:

```json
{
  "cursor": "optional-cursor",
  "limit": 50
}
```

Both fields are optional. `limit` is a positive integer capped at 200.

Returns:

```json
{
  "items": [
    {
      "id": "uuid",
      "name": "Flow name",
      "current_version": 1,
      "created_at": "...",
      "updated_at": "..."
    }
  ],
  "next_cursor": null
}
```

Use this when the user refers to a flow by name or asks what exists.

### run_flow

Signature:

```json
{
  "flow_id": "uuid",
  "initial_inputs": {}
}
```

`initial_inputs` is optional and is a JSON object.

Common returns:

- `{ "status": "ok", "outputs": ..., "run_log": [...] }`
- `{ "status": "not_found", "flow_id": "uuid" }`
- `{ "status": "validation_failed", "report": ... }`
- `{ "status": "missing_required_input", "node_id": "...", "slot_name": "...", "run_log": [...] }`
- `{ "status": "executor_error", "node_id": "...", "code": "...", "message": "...", "run_log": [...] }`

Run only when the user asks for execution and the flow avoids unavailable provider credentials or has the required BYO credentials configured.

### add_node

Signature:

```json
{
  "flow_id": "uuid",
  "expected_version": 1,
  "node_type": "compute.template-string",
  "label": "Optional label",
  "position": { "x": 0, "y": 0 },
  "attach_to_address": {
    "from_node_id": "uuid",
    "from_output_slot": "text",
    "to_input_slot": "prompt"
  }
}
```

Required: `flow_id`, `expected_version`, `node_type`.

Optional: `label`, `position`, `attach_to_address`.

Returns:

```json
{
  "ok": true,
  "flow_id": "uuid",
  "version": 2,
  "node": {}
}
```

Mutation failures include `stale_version`, `flow_not_found`, `stored_flow_schema_invalid`, validation failure, or authoring errors.

### attach_to

Signature:

```json
{
  "flow_id": "uuid",
  "expected_version": 2,
  "node_id": "uuid",
  "attach_to_address": {
    "from_node_id": "uuid",
    "from_output_slot": "text",
    "to_input_slot": "prompt"
  },
  "repair_issue_id": "optional-stable-issue-id"
}
```

Use it to bind an existing node input to an upstream output. The mutation writes a canonical template workspace. Use `repair_issue_id` when `validate_flow` reported a repairable broken-state issue.

Returns `{ ok: true, flow_id, version, node }` on success.

### configure_slot

Signature:

```json
{
  "flow_id": "uuid",
  "expected_version": 3,
  "node_id": "uuid",
  "slot_name": "prompt",
  "value": {
    "kind": "static",
    "value": "Write a haiku."
  }
}
```

The `value` must be one workspace:

```json
{ "kind": "static", "value": "json-compatible" }
```

```json
{ "kind": "template", "template": "{{ nodes.<id>.outputs.<slot> }}" }
```

```json
{ "kind": "role_ref", "role_name": "topic" }
```

```json
{ "kind": "subgraph_ref", "subgraph_id": "uuid" }
```

Returns `{ ok: true, flow_id, version, node }` on success.

### enable_optional_slot

Signature:

```json
{
  "flow_id": "uuid",
  "expected_version": 4,
  "node_id": "uuid",
  "slot_name": "body"
}
```

Use this before configuring optional slots. Returns `{ ok: true, flow_id, version, node }`.

### list_incoming_variables

Signature:

```json
{
  "flow_id": "uuid",
  "node_id": "uuid"
}
```

Returns `{ ok: true, flow_id, version, variables }` or a false reason:

- `unauthenticated`
- `flow_not_found`
- `node_not_found`
- `stored_flow_schema_invalid`
- `authoring_error`

Use it to explain what a downstream node can reference.

### add_subgraph

Signature:

```json
{
  "flow_id": "uuid",
  "expected_version": 1,
  "name": "Loop body",
  "description": "Optional description",
  "inputs": [],
  "outputs": [],
  "nodes": []
}
```

Required: `flow_id`, `expected_version`, `name`, `inputs`, `outputs`.

Optional: `description`, `nodes`.

Returns `{ ok: true, flow_id, version, subgraph_id, mutated }`.

### list_subgraphs

Signature:

```json
{
  "flow_id": "uuid"
}
```

Returns `{ ok: true, subgraphs }` or a false reason. Use it before configuring `control.foreach.body`.

### update_subgraph

Signature:

```json
{
  "flow_id": "uuid",
  "expected_version": 2,
  "subgraph_id": "uuid",
  "name": "Updated name",
  "description": "Optional",
  "inputs": [],
  "outputs": [],
  "nodes": []
}
```

All subgraph fields after `subgraph_id` are optional. Returns `{ ok: true, flow_id, version, subgraph }`.

### remove_subgraph

Signature:

```json
{
  "flow_id": "uuid",
  "expected_version": 3,
  "subgraph_id": "uuid"
}
```

Removes an unused subgraph. Returns `{ ok: true, flow_id, version, mutated }` on success. This is marked destructive; validate after removal.

### list_node_options

Signature:

```json
{
  "flow_id": "uuid",
  "node_id": "uuid"
}
```

Returns:

```json
{
  "ok": true,
  "options": {
    "data": [],
    "config": [],
    "override": []
  }
}
```

Each option includes slot metadata, binding state, and allowed values when available. Use this before `configure_slot`.

### list_choices

Signature:

```json
{
  "flow_id": "uuid",
  "node_id": "uuid",
  "slot_name": "method"
}
```

Returns accepted values for an enabled slot. Common shape:

```json
{
  "ok": true,
  "choices": {
    "kind": "enum",
    "values": ["GET", "POST", "PUT", "DELETE", "PATCH"]
  }
}
```

If the slot is hidden or not enabled in the current context, the reason is `slot_not_found`.

### list_outgoing_branches

Signature:

```json
{
  "flow_id": "uuid",
  "node_id": "uuid"
}
```

Returns:

```json
{
  "ok": true,
  "branches": {
    "outputs": []
  }
}
```

For dynamic control-flow nodes, outputs can be generated from branch config or subgraph outputs.

### validate_flow

Signature:

```json
{
  "flow_id": "uuid"
}
```

Returns:

```json
{
  "ok": true,
  "report": {
    "total": 0,
    "issues": []
  }
}
```

The exact report shape comes from Conjureflow core. Treat error-severity issues as blockers. Issue IDs are stable for the same issue context and can be used with `attach_to(repair_issue_id)`.

## 5. Standard Authoring Loop

For a new flow:

1. `ping({})`
2. Build a small initial flow object.
3. `propose_flow({ flow })`
4. `get_flow({ flow_id })`
5. For each node, `list_node_options({ flow_id, node_id })`
6. For enum/constrained slots, `list_choices({ flow_id, node_id, slot_name })`
7. Mutate with `add_node`, `attach_to`, `enable_optional_slot`, `configure_slot`, or subgraph verbs.
8. `validate_flow({ flow_id })`
9. `run_flow({ flow_id, initial_inputs })` only when requested.

For an existing flow:

1. `get_flow({ flow_id })`
2. Record the current `version`.
3. Discover options and choices.
4. Apply one mutation with the current `expected_version`.
5. Use the returned `version` for the next mutation.
6. Validate.

## 6. Mutation Safety

Every mutation except `propose_flow` requires `expected_version`. A `stale_version` result is normal optimistic concurrency. Reload the flow and retry only if the requested change still applies.

Never expose or store API keys. In Codex, use `bearer_token_env_var = "CONJUREFLOW_MCP_TOKEN"`. In Claude Code, placeholders in `.claude/mcp.json` must be replaced locally by the user and not committed.

Run `validate_flow` after any structural change. Do not claim a flow is ready if validation reports error-severity issues.

## 7. Common Patterns

### Single LLM call

Use `openai/gpt-5` with required `prompt`:

```json
{
  "kind": "static",
  "value": "Summarize this in three sentences."
}
```

Optional config slots: `system_prompt`, `max_tokens`, `temperature`.

### Template chaining

Use `compute.template-string` to produce text and wire it into another node:

```json
{
  "kind": "template",
  "template": "{{ nodes.<template-node-id>.outputs.text }}"
}
```

### HTTP request

Use `http.request` with `url` and `method`. `method` must be one of:

```text
GET, POST, PUT, DELETE, PATCH
```

The optional `body` slot is hidden when method is `GET`.

### Foreach loop

Use a `control.foreach` node:

- `collection`: static or templated structured JSON array.
- `body`: `subgraph_ref` pointing to an existing subgraph.
- Optional config: `max_iterations`, `concurrency`, `on_iteration_failure`.

### Conditional routing

Use a `control.router` node:

- `selector`: the branch selector.
- `branches`: static array of branch names.
- `strict`: optional static `"true"` or `"false"`.

Call `list_outgoing_branches` after configuring branches so you know the dynamic output names.

## 8. What You Cannot Do Here

The MCP is for flow authoring and execution. It is not for:

- Publishing to marketplace.
- Forking marketplace flows.
- Setting visibility.
- Transferring ownership.
- Billing or tier changes.
- Account-level commerce settings.
- Reading tenant secrets.

For those requests, point the user to the dashboard once their tenant dashboard is available.

## 9. Anti-Patterns

- Do not paste a complete flow JSON into a local file and say the flow is deployed.
- Do not mutate without `expected_version`.
- Do not guess enum values; call `list_choices`.
- Do not ask the server for tenant secret values.
- Do not use provider-backed nodes in a run unless the tenant has configured the matching BYO credential.
- Do not link users to the root marketing site until it exists. The live endpoint is `https://api.conjureflow.ai/api/mcp`.

## 10. Real Session Example

This is the credential-free pattern verified against the live endpoint during Phase 4.5. The IDs below are examples; generate new UUIDs for real work.

Start with a flow containing a template node and an HTTP node:

```json
{
  "id": "11111111-1111-4111-8111-111111119001",
  "tenant_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "name": "Health check flow",
  "version": 1,
  "nodes": [
    {
      "id": "22222222-2222-4222-8222-222222229001",
      "type": "compute.template-string",
      "label": "Health URL",
      "position": { "x": 0, "y": 0 },
      "workspaces": {
        "template": {
          "kind": "static",
          "value": "https://api.conjureflow.ai/health"
        }
      },
      "enabled_optional_slots": []
    },
    {
      "id": "22222222-2222-4222-8222-222222229002",
      "type": "http.request",
      "label": "HTTP request",
      "position": { "x": 300, "y": 0 },
      "workspaces": {
        "url": {
          "kind": "template",
          "template": "{{ nodes.22222222-2222-4222-8222-222222229001.outputs.text }}"
        },
        "method": {
          "kind": "static",
          "value": "GET"
        }
      },
      "enabled_optional_slots": []
    }
  ],
  "subgraphs": {}
}
```

Call sequence:

```text
ping({})
propose_flow({ flow: <flow above> })
get_flow({ flow_id })
list_node_options({ flow_id, node_id: "<http-node-id>" })
list_choices({ flow_id, node_id: "<http-node-id>", slot_name: "method" })
list_outgoing_branches({ flow_id, node_id: "<template-node-id>" })
validate_flow({ flow_id })
run_flow({ flow_id, initial_inputs: {} })
```

Expected high-level outcomes:

- `ping` reports `tenant_authenticated: true`.
- `propose_flow` accepts and returns `version: 1`.
- `list_node_options` shows `http.request.url` as data and `http.request.method` as config.
- `list_choices` for `method` returns the HTTP method enum.
- `validate_flow` reports no error-severity issues.
- `run_flow` can succeed without AI provider credentials because both nodes are credential-free.

## 11. Node Quick Reference

### compute.template-string

Use when the flow needs to produce text from static text, a role reference, or upstream templates.

Inputs:

- `template` - required data slot, allows static/template/role_ref.

Outputs:

- `text` - rendered text.

### http.request

Use for outbound HTTP requests through the allowlist-gated proxy.

Inputs:

- `url` - required data slot, allows static/template/role_ref.
- `method` - required config slot, static enum only.
- `body` - optional data slot, hidden when method is `GET`.

Outputs:

- `response` - structured JSON response metadata and body.

### openai/gpt-5

Use for frontier text generation through a tenant BYO OpenAI credential.

Inputs:

- `prompt` - required data slot.
- `system_prompt` - optional config slot.
- `max_tokens` - optional config enum: `256`, `512`, `1024`, `2048`, `4096`, `8192`.
- `temperature` - optional config enum: `0.0`, `0.1`, `0.3`, `0.5`, `0.7`, `1.0`, `1.2`.

Outputs:

- `text` - generated text.

### control.foreach

Use for iteration over a JSON collection.

Inputs:

- `collection` - required structured JSON data slot.
- `body` - required config slot that accepts only `subgraph_ref`.
- `max_iterations` - optional config.
- `concurrency` - optional config.
- `on_iteration_failure` - optional config enum: `halt`, `skip`, `collect`.

Outputs are dynamic and come from the referenced subgraph body.

### control.router

Use for conditional routing.

Inputs:

- `selector` - required data slot.
- `branches` - required structured JSON config array.
- `strict` - optional config enum: `true`, `false`.

Outputs are dynamic and named by branch values.

## 12. Troubleshooting

### The server is missing from the agent

Restart the agent after editing MCP configuration. For Codex, confirm the config block lives in `~/.codex/config.toml` and run `codex mcp list` from a shell where `CONJUREFLOW_MCP_TOKEN` is set.

### Authentication fails

Do not print the bearer token. Ask the user to confirm that the token is present in the launching shell and belongs to the intended tenant.

### `propose_flow` returns `schema_invalid`

Check UUIDs, required node fields, workspace discriminators, and `subgraphs` object shape. Validate against examples in this repo.

### `validate_flow` reports broken references

Find the issue IDs and use normal mutation verbs to repair the graph. If the issue is an attach relationship and the tool accepts it, pass `repair_issue_id` to `attach_to`.

### `run_flow` fails with provider errors

Credential-free flows should run with only the Conjureflow API key. Provider-backed AI nodes require tenant BYO credentials configured in Conjureflow. Do not ask for or store those credential values in this workspace.
