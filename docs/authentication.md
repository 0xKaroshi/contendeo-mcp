# Authentication

Contendeo uses **OAuth 2.0** (authorization code flow with PKCE) for MCP client authentication. Most MCP clients handle this automatically — you sign in once per client and the bearer token is cached.

## Sign-in options

Contendeo supports:

- **Google OAuth** (one-click)
- **Email + password** (magic-link sign-up, password on subsequent sign-ins)

Both route to the same account. Sign up at [contendeo.app](https://contendeo.app) or let the MCP flow trigger it on first use.

## OAuth 2.0 flow (what actually happens)

For MCP client developers or anyone debugging a connection:

```
1. MCP client → POST https://contendeo.app/mcp/
   (no Authorization header)

2. Contendeo → 401 Unauthorized
   WWW-Authenticate: Bearer realm="contendeo",
     resource_metadata="https://contendeo.app/.well-known/oauth-protected-resource"

3. MCP client → GET .well-known/oauth-protected-resource
   Receives: authorization_servers, scopes_supported, bearer_methods_supported

4. MCP client → GET .well-known/oauth-authorization-server
   (on the authorization_server URL from step 3)
   Receives: authorization_endpoint, token_endpoint, registration_endpoint, etc.

5. MCP client → POST registration_endpoint
   Dynamic Client Registration (RFC 7591)
   Receives: client_id

6. MCP client → opens browser to authorization_endpoint
   User signs in (Google or email), approves the client
   Browser redirects to client's redirect_uri with authorization code

7. MCP client → POST token_endpoint with the code
   Receives: access_token, refresh_token

8. MCP client → POST https://contendeo.app/mcp/
   Authorization: Bearer <access_token>
   Tool calls now succeed
```

## Discovery endpoints

| Endpoint | Purpose |
|---|---|
| [`/.well-known/oauth-protected-resource`](https://contendeo.app/.well-known/oauth-protected-resource) | Advertises which OAuth server protects this resource |
| [`/.well-known/oauth-authorization-server`](https://contendeo.app/.well-known/oauth-authorization-server) | Full OAuth server metadata per RFC 8414 |

Both return JSON. Both are publicly accessible (no auth required).

## Scopes

Currently one scope: `mcp`. Requesting this scope grants access to all four Contendeo tools. Future scopes may narrow this (e.g., `mcp:read` for transcription-only clients).

## Token lifetime

- **Access tokens:** short-lived
- **Refresh tokens:** long-lived — MCP clients that support refresh flows will cycle access tokens automatically without requiring re-authentication

When a token expires, most MCP clients handle refresh transparently. If a client doesn't support refresh, users will see a sign-in prompt again when the access token expires.

## Revoking access

To revoke a client's access:

1. Sign in to [contendeo.app/dashboard](https://contendeo.app/dashboard)
2. Connected Clients → find the client → Revoke

The client's tokens are invalidated immediately. Next tool call triggers a fresh OAuth flow.

## Multiple clients, one account

One Contendeo account can be connected to multiple MCP clients simultaneously (Claude Desktop + Claude Code + Cursor + etc.). Each client holds its own token. Credits are pooled at the account level — usage from any client draws from the same balance.

## Security notes

- Tokens are transmitted only over HTTPS
- Refresh tokens are bound to the client that issued them (no token reuse across clients)
- Dynamic Client Registration is rate-limited
- If you believe a token has been leaked, revoke immediately from the dashboard

## Troubleshooting

See [`faq.md`](faq.md) for common OAuth failure modes and fixes.
