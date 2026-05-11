# Common Prompts

Use these as starting points.

## Make Me A Flow That...

- "Build me a Conjureflow flow that takes a URL, fetches the page, and summarizes it in three sentences using GPT-5."
- "Build me a flow that takes a text prompt and generates an image using flux-dev."
- "Build me a flow that takes a list of topics and generates a haiku for each one using foreach."
- "Build me a flow like `examples/03-template-chained.json`, but use the first node to prepare a product description prompt."
- "Build me a flow that routes items into `approve` and `reject` branches based on a selector."

## Help Me With An Existing Flow

- "Call `get_flow` for flow_id `<id>`, summarize the current nodes, and validate it."
- "Run `validate_flow` on flow_id `<id>` and fix any broken-state issues."
- "Add a translation step after my LLM call that translates the output to French using GPT-5."
- "List node options for node `<id>` and explain which slots are data versus config."
- "Run flow_id `<id>` with input `{ \"topic\": \"sky islands\" }`."

## Safety Prompts

- "Before mutating this flow, load it and tell me the current version you will use as `expected_version`."
- "Do not run provider-backed nodes. Only validate the flow."
- "Do not print or save my bearer token."
