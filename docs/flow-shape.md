# Flow Shape

This page explains the JSON shape agents can use for examples and whole-flow proposals.

## Flow

```json
{
  "id": "11111111-1111-4111-8111-111111111111",
  "tenant_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "name": "Flow name",
  "nodes": [],
  "subgraphs": {},
  "version": 1
}
```

Fields:

- `id`: UUID.
- `tenant_id`: UUID for the tenant that owns the flow.
- `name`: non-empty display name.
- `nodes`: array of flow nodes.
- `subgraphs`: object keyed by subgraph UUID.
- `version`: positive integer.

## Node

```json
{
  "id": "22222222-2222-4222-8222-222222222222",
  "type": "openai/gpt-5",
  "label": "Draft response",
  "position": { "x": 0, "y": 0 },
  "workspaces": {
    "prompt": { "kind": "static", "value": "Say hello." }
  },
  "enabled_optional_slots": []
}
```

Fields:

- `id`: UUID.
- `type`: registered node type ID.
- `label`: non-empty display label.
- `position`: canvas position.
- `workspaces`: object keyed by input slot name.
- `enabled_optional_slots`: optional slot names that have been enabled.

## Workspace Values

Static:

```json
{ "kind": "static", "value": "Any JSON-compatible value" }
```

Template:

```json
{ "kind": "template", "template": "{{ nodes.<node_id>.outputs.<slot_name> }}" }
```

Role reference:

```json
{ "kind": "role_ref", "role_name": "topic" }
```

Subgraph reference:

```json
{ "kind": "subgraph_ref", "subgraph_id": "33333333-3333-4333-8333-333333333333" }
```

## Subgraph

```json
{
  "id": "33333333-3333-4333-8333-333333333333",
  "name": "Loop body",
  "description": "Optional description.",
  "inputs": [],
  "outputs": [],
  "nodes": []
}
```

Subgraphs are referenced by `control.foreach` through a `subgraph_ref` workspace.

## Node Types Used In Examples

`compute.template-string`

- Input: `template`
- Output: `text`

`http.request`

- Inputs: `url`, `method`, optional `body`
- Output: `response`
- Method enum: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`

`openai/gpt-5`

- Input: `prompt`
- Optional config: `system_prompt`, `max_tokens`, `temperature`
- Output: `text`

`control.foreach`

- Inputs: `collection`, `body`
- Optional config: `max_iterations`, `concurrency`, `on_iteration_failure`
- Dynamic outputs come from the referenced subgraph body.

`control.router`

- Inputs: `selector`, `branches`
- Optional config: `strict`
- Dynamic outputs are named by branch values.
