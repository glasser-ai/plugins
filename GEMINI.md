# Glasser

Use Glasser's hosted MCP tools when a task needs external business, web, SEO,
social, company or market data. Glasser provides licensed third-party data
endpoints through a single Workspace account and charges per request.

- Use existing user-authorized sources first when they already meet the request.
- Search the data sources, inspect each selected Endpoint's current input
  schema and pricing, and quote the inputs, call count and price per call.
- Obtain the user's agreement to the scope and budget before running paid
  requests. Use a fresh idempotency key for each logical request, and reuse
  the same key and arguments after an uncertain response.
- Poll an existing Run with runs_get instead of executing it again. Do not
  treat pending, empty or unavailable data as a confirmed result.
- Report actual charges, scope, limitations and the authenticated Run or Task
  links. Do not claim information from data that was not returned.
- Do not request credentials in chat. Gemini CLI can discover the OAuth
  authorization flow from the MCP server; use the browser sign-in prompt.

## Check the connection and start a task

For setup, call Glasser's free `balance` tool. If sign-in is required, wait for
browser approval and retry the check. If it fails, report the error and stop.
On success, confirm the connection and report the available balance, even if
it is zero. Relay `first_run_reward.description` in the user's language when
present. Otherwise, omit rewards. Never call `balance` just to check for rewards.

Continue any task the user already requested. For setup alone, suggest one
relevant task, such as looking up a company by domain, checking US search
volume for one keyword, or checking monthly traffic for one site. Wait for
the user to choose. Respect requests to check the connection only.

Use `search` and `inspect` to prepare the quote. Wait for approval of the
scope and price before a paid `run`.

Documentation: https://glasser.ai/docs/mcp-server
