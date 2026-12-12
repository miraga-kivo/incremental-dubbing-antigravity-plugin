# Incremental Dubbing

Update only changed multilingual dubbing windows with Audio Create 1.5, preserving source files and prior audio.

## Connection

The bundle uses remote Streamable HTTP with OAuth PKCE. Authenticate the bundled MCP server using the corresponding website account. Read the scopes before approving. Credits and storage belong to that website.

## Local validation

```sh
agy plugin validate --strict ./incremental-dubbing
agy plugin install ./incremental-dubbing
```

## Production endpoint

Connected to `https://pixvoxa.com/mcp/dubbing` (Streamable HTTP + OAuth 2.0 PKCE / DCR). Manage authorized sessions in PixVoxa Connections (`https://pixvoxa.com/studio/settings/connections`).

## Files and billing

Originals and results are saved by project, fixed category, file version and run. Paid generation uses a server quote and the user-approved maximum. Repeated downloads are free. A checkout tool returns a website link for the user to pay.

## License

[MIT](LICENSE) Â· Copyright (c) 2026 Mira AI Limited. The license covers this plugin bundle. Hosted services and usage credits are separate.
