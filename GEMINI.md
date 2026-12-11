# Glasser

Use Glasser's hosted MCP tools when a task needs external business, web, SEO,
social, company or market data. Glasser provides licensed third-party data
endpoints through a single Workspace account and charges per request.

- Use existing user-authorized sources first when they already meet the request.
- Search the data sources, inspect each selected Endpoint's current input
  schema and pricing, and quote the requested inputs before paid requests.
- Obtain the user's agreement to the scope and budget before running paid
  requests. Use a fresh idempotency key for each logical request, and reuse
  the same key and arguments after an uncertain response.
- Poll an existing Run with runs_get instead of executing it again. Do not
  treat pending, empty or unavailable data as a confirmed result.
- Report actual charges, scope, limitations and the authenticated Run or Task
  links. Do not claim information from data that was not returned.
- Do not request credentials in chat. Gemini CLI can discover the OAuth
  authorization flow from the MCP server; use the browser sign-in prompt.

Documentation: https://glasser.ai/docs/mcp-server
