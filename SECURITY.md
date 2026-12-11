# Security policy

## Reporting a vulnerability

Please do not open a public issue for a security problem.

Report it through the [DCAST contact form](https://dcast.pro/contact) and choose the **Security vulnerability** topic,
so the report is routed for triage rather than queued as a general enquiry. You can also write to
[support@dcast.pro](mailto:support@dcast.pro), the contact published in
[dcast.pro/.well-known/security.txt](https://dcast.pro/.well-known/security.txt).

Include enough detail for us to reproduce the issue: the request or tool call, what you expected and what happened.

## Scope

- The DCAST MCP server at `https://api.dcast.pro/mcp`, its OAuth sign-in and its protected resource metadata
  (`https://api.dcast.pro/.well-known/oauth-protected-resource/mcp`)
- The DCAST Partner API it calls (`https://api.dcast.pro/api/v1`)
- The files in this repository: the plugin package in `dcast/`, its skills and the server configuration they point at

Particularly relevant to an MCP server: a tool reaching data outside the access the user granted, a stream key or
another secret appearing in a tool answer without `reveal_stream_key`, a delete succeeding without the delete
permission, and tool descriptions or answers that could steer an agent against its user.

## Testing rules

- Give us a reasonable opportunity to fix a report before making it public.
- Test only with your own DCAST account and content; do not touch other people's accounts or content.
- Do not degrade the service for other users.

DCAST does not currently run a paid vulnerability reward programme or publish a target response time for security
reports. How the platform protects content and accounts is described at
[dcast.pro/security](https://dcast.pro/security).
