# OIDC Token (`CUSTOM.oidcToken`)

Fetches an OAuth2 access token from an OIDC identity provider (Keycloak is the usual case), then optionally decodes or verifies the JWT. Credential: `oidcToken` (display name "OIDC"). Type version 1. `usableAsTool` is true, so the AI tool variant is `CUSTOM.oidcTokenTool` (confirm with `get_node_types`).

## Credential (`oidcToken`)

| Field | Required | Notes |
|---|---|---|
| OIDC Issuer | one of Issuer or Token Endpoint | Base URL, for example `https://<host>/realms/<realm>`. Endpoints come from `/.well-known/openid-configuration`. |
| OIDC Token Endpoint | one of Issuer or Token Endpoint | Used only when Issuer is empty. |
| OIDC JWKS URI | no | Overrides the discovered `jwks_uri`. Needed for Verify when there is no Issuer. |
| OIDC Client ID | yes | |
| OIDC Client Secret | grant-dependent | Required for Client Credentials. Optional for Password (public clients). |
| Resource Owner Username | grant-dependent | Password grant only. |
| Resource Owner Password | grant-dependent | Password grant only. |

If both Issuer and Token Endpoint are set, Issuer wins and discovery runs.

Grant requirements:

| Node Grant Type | Required credential fields |
|---|---|
| Client Credentials (`client_credentials`) | Client ID, Client Secret |
| Password (`password`) | Client ID, Username, Password. Client Secret is sent if set. |

The credential accepts both grants, so one credential can serve both. Requirements are checked at run time.

## Node parameters

| Parameter | Values | Default | Notes |
|---|---|---|---|
| `grantType` | `client_credentials`, `password` | `client_credentials` | Execution-wide, not per item. |
| `processingMode` | `none`, `decode`, `verify` | `none` | Execution-wide. |
| `scope` | space-separated string | blank | Evaluated per input item. Blank sends no scope. |
| `clockTolerance` | number, >= 0 | `0` | Verify only. Seconds of leeway for `exp`, `nbf`, `iat`. |
| `expectedIssuer` | string | blank | Verify only. Must equal `iss` exactly. |
| `expectedAudience` | string | blank | Verify only. Must appear in `aud`. |

## Token request

- Client Secret set: `Authorization: Basic base64(form_encode(client_id):form_encode(secret))`. `client_id` is not in the body.
- Client Secret blank: `client_id` goes in the body (public client, Password grant only in practice).
- Body: `grant_type`, `scope` (if any), and for Password `username` and `password`.
- `Accept: application/json`.

The password grant is deprecated in OAuth 2.1 (docs). Use it only for legacy integrations.

## Output

The raw token response is the output. Common fields: `access_token`, `token_type`, `expires_in`, `scope`. Any other field the IdP returns (for example `refresh_token`) passes through.

Decode and Verify add:

| Field | Content |
|---|---|
| `tokenClaims` | Decoded payload |
| `decodedToken` | `{ header, payload, signature }` |

Decoding does not check the signature, `exp` or any claim. Use it only for inspection.

## Processing modes

| Mode | What runs |
|---|---|
| `none` | Nothing after the token request. |
| `decode` | Base64url decode of header and payload. No checks. |
| `verify` | Everything below. |

Verify checks, in order:

1. Clock tolerance is a finite number >= 0.
2. Header `alg` is supported: RS256/384/512, PS256/384/512, ES256/384/512. There is no `none` or HS fallback. The JWK's `alg` is never used.
3. Key selection. If the header has a `kid`, the JWKS must contain that `kid`. Without a `kid`, the JWKS must hold exactly one signing key. The key's `use` must be `sig` or absent.
4. Key type matches the algorithm family (RS and PS need RSA, ES needs EC).
5. `exp` is required and must be a finite number. Expired when `now >= exp + tolerance`.
6. `nbf` and `iat`, when present, must be finite numbers. Reject `nbf > now + tolerance` and `iat > now + tolerance`.
7. `iss` equals `expectedIssuer`, when set.
8. `aud` contains `expectedAudience`, when set.
9. The signature verifies with `crypto.createVerify`.

Verify needs a JWKS URI. Setup fails before any token request if none resolves.

## Caching and batching

- No token cache. Every input item triggers its own token POST. There is no global token cache.
- Discovery runs once per execution.
- JWKS keys are cached for one execution. A batch costs one JWKS GET. An unknown `kid` allows one refresh, so at most two GETs. Failures are cached for the run too.
- A new execution starts with an empty key cache.

When one token is enough, feed one item into the node (for example after an Aggregate, or from a single-item trigger). Read the token later with `$('OIDC Token').first().json.access_token`. Per-item token requests can hit the IdP's rate limits.

## Feeding the token to an HTTP Request

Put the token in an `Authorization` header with an expression:

| HTTP Request field | Value |
|---|---|
| Method, URL | As needed |
| Send Headers | On |
| Header name | `Authorization` |
| Header value | `={{ 'Bearer ' + $json.access_token }}` |

From a later node, use `$('OIDC Token').first().json.access_token`. The access token is part of the node output, so it is stored in execution data when executions are saved. Do not paste it into a parameter or a Code node string.

Full example: `references/examples/oidc-token-then-http.json`.

## Recipes

Machine-to-machine, verified (Keycloak):

| Field | Value |
|---|---|
| OIDC Issuer | `https://<host>/realms/<realm>` |
| OIDC Client ID, Secret | Confidential client with the service account or client credentials enabled |
| Grant Type | Client Credentials |
| Processing Mode | Verify |
| Expected Issuer | The same issuer string, exactly |
| Expected Audience | The downstream API's audience, when the token carries it |

Password grant (legacy only): set Username and Password on the credential, Grant Type Password, Processing Mode Decode, or Verify if a JWKS is available.

## Errors

| Message (from source) | Cause | Fix |
|---|---|---|
| `Either OIDC Issuer or OIDC Token Endpoint must be provided` | Neither set | Set one. |
| `OIDC Client ID is required` | Missing client ID | Set it. |
| `OIDC Client Secret is required for the Client Credentials grant` | Missing secret | Set it, or use a client with a secret. |
| `Resource Owner Username and Password are required for the Password grant ...` | Missing user credentials | Set both on the credential. |
| `Discovery document did not contain a token_endpoint` | Issuer URL wrong or non-standard | Use the Token Endpoint field. |
| `Token Processing Mode is "Verify" but no JWKS URI could be resolved` | No JWKS URI | Set OIDC JWKS URI on the credential. |
| `JWKS does not contain a key with kid "..."` | Key rotated, or wrong issuer | Check the IdP's JWKS. A new run refetches it. |
| `Unsupported JWT algorithm` | Algorithm not in the supported list | Configure the IdP to sign with a supported algorithm. |
| `JWT must contain a finite numeric "exp" claim` | No `exp` | Verify requires `exp`. |
| `JWT has expired` | Expired, or clock skew | Use the clock tolerance (for example 30 seconds), and check host clocks. |
| `JWT is not yet valid (nbf)` or `issued in the future (iat)` | Clock skew | Use the clock tolerance. |
| `JWT issuer mismatch` | Expected Issuer differs from `iss` | Match exactly, including any trailing slash. |
| `JWT audience mismatch` | Expected Audience not in `aud` | Set the audience the IdP puts in the token. |
| `JWT signature verification failed` | Wrong key, or altered token | Check the JWKS URI and Issuer. |

Continue On Fail emits `{ "error": "<message>" }` for each failed item. Setup errors emit one per item and make no token request.

Full docs:
- https://bcgov.github.io/common-hosted-workflow/community-nodes/oidc-token
- https://bcgov.github.io/common-hosted-workflow/community-nodes/oidc-token/node-operations
- https://bcgov.github.io/common-hosted-workflow/community-nodes/oidc-token/credentials
- https://bcgov.github.io/common-hosted-workflow/community-nodes/oidc-token/architecture

Source: https://github.com/bcgov/common-hosted-workflow/tree/main/community-nodes/nodes/OidcToken
