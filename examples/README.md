# Examples

These JSON files are shape references for agents. They are not local runnable workflows. To create a real server-side flow, ask your agent to read an example, adapt it, and call `propose_flow` through the Conjureflow MCP server.

| File | Demonstrates |
|---|---|
| `01-empty-flow.json` | Smallest valid flow. |
| `02-single-llm-call.json` | One `openai/gpt-5` node with a static prompt. |
| `03-template-chained.json` | Template-token edge from one node output to another node input. |
| `04-foreach-subgraph.json` | `control.foreach` with a `subgraph_ref` body. |
| `05-conditional-routing.json` | `control.router` with dynamic branch outputs. |

Replace IDs and tenant IDs when creating real flows.
