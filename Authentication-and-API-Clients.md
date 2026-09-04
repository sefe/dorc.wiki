# Authentication and API Clients

**Audience:** anyone calling the DOrc API directly — scripts,
CI pipelines, the PowerShell module, or your own integration — rather
than using the Web UI.

> **Source of truth.** Authentication is implemented in
> `Dorc.Api/Program.cs` and `Dorc.Core/Security/ConfigAuthScheme.cs`.
> The generated OpenAPI document (Swagger) is the authoritative
> endpoint/request/response contract; this page explains how to get a
> token and reach it, not every endpoint's shape.

## Supported authentication paths

DOrc's API can be configured for one of three schemes:

| Scheme            | What it means                                                                 | Guidance |
| ------------------ | -------------------------------------------------------------------------------- | -------- |
| **OAuth**          | Bearer-token authentication (JWT) validated against an OAuth authority.        | **Recommended** for both the Web UI and API/CLI callers. |
| **Windows authentication** | Negotiate/Kerberos authentication against the calling Windows identity. | Supported for **legacy compatibility**. New integrations should use OAuth. |
| **OAuth + Windows authentication** | Both schemes accepted; the API selects one per request.        | Used during a migration from Windows auth to OAuth. |

Which scheme an instance uses is an operator decision (see
[Installation and Configuration](Installation-and-Configuration)); it
is not something an API caller chooses.

## OAuth — the recommended path

DOrc's OAuth support is standard: a bearer token is validated against
a configured authority, audience/resource, and scope. Two common
client shapes:

### Interactive clients (users)

For a human running a script interactively (for example the DOrc
PowerShell module), the recommended flow is **Authorization Code with
PKCE** (RFC 7636): a browser window opens against your organisation's
identity provider, the user signs in, and the client exchanges the
returned code for a token without ever handling a client secret. See
[PowerShell and CLI Tools](PowerShell-and-CLI-Tools) for the concrete
cmdlet that does this (`Connect-DOrcIdentityServer`).

### Non-interactive clients (services, CI)

For a service-to-service caller (a CI pipeline, another system), the
standard shape is the **client-credentials grant** — the caller
authenticates with its own client ID and secret directly against the
token endpoint, with no user in the loop. Configure the confidential
client's credentials as secrets in your CI/CD system or secret
manager; never commit them to source control.

### Sending the access token and scopes

Every authenticated request carries an `Authorization` header whose
value starts with the word `Bearer`, followed by a space and the
access token. Tokens are typically short-lived, and the audience/scope
combination determines what the token is valid for. DOrc's API
distinguishes authentication (who you are) from authorization (what
you're allowed to do) — see
[Roles & Access Control](Roles-%26-Access-Control) for how identity
translates into what a caller can do once authenticated.

**Handling tokens safely:**

- Treat a bearer token like a password for the duration of its
  lifetime — never log it, paste it into a ticket, or commit it.
- Prefer short-lived tokens and re-authenticate rather than
  configuring a client to store a long-lived token indefinitely.
- If a token is compromised, revoke the underlying credential (or wait
  out its short expiry) rather than relying on the API to detect
  misuse.

## Windows authentication (legacy compatibility)

Windows authentication remains implemented for organisations that have
not migrated to OAuth. It authenticates the calling Windows identity
directly (Negotiate/Kerberos) with no bearer token involved. New
integrations, CLI usage, and CI pipelines should use OAuth instead —
Windows authentication does not work for callers outside the Windows
domain trust boundary and is not expected to gain new capabilities.

## Discovering the API contract

DOrc's API publishes a Swagger UI and the underlying OpenAPI document
it's generated from (the API serves this at its `/swagger` path off
the API host's own base URL — ask your operator for that URL if
you're not sure of it). Use it to:

- Browse every endpoint, request, and response model as currently
  implemented.
- Try a call interactively — Swagger UI supports the same OAuth
  Authorization Code + PKCE flow described above.
- Confirm a field name or endpoint shape before scripting against it,
  rather than relying on a static example that can drift.

## Generated clients

DOrc does not hand-maintain HTTP client code. Clients are generated
from the OpenAPI document:

- **TypeScript client**, used by the Web UI, generated into
  `src/dorc-web/src/apis/dorc-api`.
- **C# client for Azure DevOps's build API** (used by `Dorc.Core`, the
  Monitor, and the Terraform Runner), generated into
  `src/Dorc.AzureDevOps`.

CI regenerates both clients on every build and fails if the committed
output differs from the generator's output, so the generated trees and
the specs they come from are always committed together. **Never
hand-edit a generated client file** — regenerate it with the `npm run
api-gen` family of scripts described in
[Development and Build](Development-and-Build) instead.

## A minimal example (fictional values)

```http
GET /RefDataProjects HTTP/1.1
Host: dorc.example.com
Authorization: <see above for the header value>
```

Set the `Authorization` header to the word `Bearer` followed by a
single space and your access token, exactly as described above.

Replace `dorc.example.com` and the token with your own instance's
values — never reuse example values against a real instance.

## Related

- [Roles & Access Control](Roles-%26-Access-Control)
- [REST API Reference](REST-API-Reference)
- [PowerShell and CLI Tools](PowerShell-and-CLI-Tools)
- [Installation and Configuration](Installation-and-Configuration)
