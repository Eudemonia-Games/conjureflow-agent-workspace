# Lifecycle

Conjureflow agents should author flows through an explicit loop:

```text
ping -> propose/load -> discover -> mutate -> validate -> run
```

## New Flow

1. Call `ping({})`.
2. Build a small valid flow JSON object.
3. Call `propose_flow({ "flow": <flow> })`.
4. Store the returned `flow_id` and `version`.
5. Call `get_flow({ "flow_id": <flow_id> })` if you need to confirm persisted state.
6. Call `validate_flow({ "flow_id": <flow_id> })`.
7. Run only if the user asks for execution.

## Existing Flow

1. Call `get_flow({ "flow_id": <flow_id> })`.
2. Use the returned `version` as `expected_version` for the next mutation.
3. Call `list_node_options` before configuring a node.
4. Call `list_choices` for constrained slots.
5. Mutate one step at a time.
6. Use the returned version from each mutation as the next `expected_version`.
7. Validate after structural changes.

## Stale Versions

Mutation verbs use optimistic concurrency. If the server returns `stale_version`, reload with `get_flow`, compare the current flow to the intended change, and retry only when the change still makes sense.

## Validation

`validate_flow` returns a structured broken-state report. Treat error-severity issues as blockers. Use issue IDs for repair when a mutation accepts `repair_issue_id`.

## Running Flows

Run flows only when the user asks. Credential-free nodes such as `compute.template-string` and simple allowlisted `http.request` flows are safe for smoke checks. Provider-backed nodes need tenant BYO credentials.
