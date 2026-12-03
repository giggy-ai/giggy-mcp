# Giggy MCP directory submissions

## Evidence dates and scope

The portal, registry and CLI observations below are historical checks dated October 7–13, 2026, not a fresh verification of current account state. The earlier documentation-only review on November 3, 2026 did not publish artifacts or qualify hosted OAuth. A later authorized release published the skill and SDK documentation; the verified current discovery results are recorded below. No paid plan was activated. Prepared artifacts, a local install, a Registry listing and marketplace approval are separate states. Recheck the applicable portal and hosted client/server flow before claiming approval or availability. Do not purchase a plan to validate these documents.

## Canonical MCP server

Endpoint: https://giggy.ai/mcp
Transport: Streamable HTTP
Authentication: OAuth 2.0 authorization code with PKCE and dynamic client registration (issuer `https://giggy.ai/oauth`, enabled in production on 2026-12-01), or a Giggy API key supplied as an HTTP bearer token. Both reach the same tools, credits and history.

Hosted OAuth evidence, 2026-12-03: dynamic registration with the ChatGPT (`https://chatgpt.com/connector_platform_oauth_redirect`) and Claude (`https://claude.ai/api/mcp/auth_callback`) redirect URIs returned 201, and a ChatGPT-redirect client completed Giggy sign-in and consent and was redirected with a code, matching state and issuer. A desktop loopback client completed token exchange, tool discovery and a generation on 2026-12-01. A full link initiated by ChatGPT or claude.ai has not been observed.

The authenticated `tools/list` endpoint was checked on 2026-10-13. It returned `list_voices`, `list_my_voices`, `get_speech_generation`, `generate_speech`, and `transcribe_audio`. This discovery check performed no generation. Recorded transcription uses asynchronous admission and durable result retrieval; MCP is not the live microphone transport.

## GitHub ownership

The public repository is [giggy-ai/giggy-mcp](https://github.com/giggy-ai/giggy-mcp). The former owner remains in the Registry identity for the existing listing; repository transfers do not rewrite published Registry identifiers.

## Official MCP Registry

Manifest: [`../server.json`](../server.json)
Registry: https://registry.modelcontextprotocol.io
Publisher: https://github.com/modelcontextprotocol/registry

The Registry API check on October 13 recorded that `io.github.GRQDigitalCapital/giggy-mcp` version `1.0.2` is active and latest. Its repository URL points to the transferred canonical repository. Registry names are immutable, and `https://giggy.ai/mcp` cannot be registered under a second name. Registry publishing must be authenticated as the original namespace owner; GitHub Actions OIDC from `giggy-ai/giggy-mcp` only grants the `io.github.giggy-ai/*` namespace. Local description edits do not update the published immutable version; publish a new version through the existing release process when authorised.

To publish an update, authenticate with GitHub as the owner of the existing `GRQDigitalCapital` namespace, then run:

```bash
mcp-publisher validate server.json
mcp-publisher login github
mcp-publisher publish server.json
```

## OpenAI / Codex

Package: [`../openai-plugin/`](../openai-plugin/)
Official instructions: https://developers.openai.com/plugins/deploy/submission

The prepared ZIP includes the current manifest, portable MCP connection, official Giggy square logo assets and the existing skill source. The standalone skill installation remains documented in the README. Its hosted configuration contains no credentials; the portal connects through OAuth with dynamic client registration. Do not add a shared API key or claim publication until the portal confirms it.

The manifest carries the five positive and three negative review cases, `commerce: false` and release notes. OpenAI's plugin guidelines forbid advertising prices, subscriptions or credit purchases inside ChatGPT; signing in to an existing account is allowed. The listing text and the production `generate_speech` tool metadata therefore state relative credit use only. Domain verification is served at `https://giggy.ai/.well-known/openai-apps-challenge` from the product's `GIGGY_OPENAI_APPS_CHALLENGE` setting once the portal issues a token.

The `giggy.ai` home, privacy, terms and contact URLs responded successfully on 2026-12-03. The support URL is `https://giggy.ai/contact`. The official dashboard requires organization/project ownership or Apps Management Write, a verified developer identity, domain verification, a supported MCP authentication flow, review details, five positive and three negative test cases, and a walkthrough video before public review. At the recorded portal check, the dashboard was signed in, but the available verified developer identity is individual while the listing is branded Giggy. The business verification setup is open and awaits completion by the account owner. The ZIP has not been uploaded, and no reviewer video or dedicated test account is available.

### Rebuild and verify the prepared ZIP

From this repository root, rebuild the existing archive with Python's standard library:

```python
from pathlib import Path
from zipfile import ZipFile, ZIP_DEFLATED

root = Path(".")
files = {
    "plugin.json": "openai-plugin/plugin.json",
    "mcp.json": "openai-plugin/mcp.json",
    "assets/icon.png": "openai-plugin/assets/icon.png",
    "assets/logo.png": "openai-plugin/assets/logo.png",
    "skills/giggy-speech/SKILL.md": "skills/giggy-speech/SKILL.md",
}
with ZipFile(root / "giggy-speech-openai-plugin.zip", "w", compression=ZIP_DEFLATED) as archive:
    for name, source in files.items():
        archive.write(root / source, name)
```

The existing distribution CI check rejects missing, duplicate, unexpected or stale archive entries by comparing their bytes with source. Rebuilding is local preparation; it does not upload, publish, authenticate a client or establish marketplace approval.

## Claude / Claude Code

Plugin manifest: [`../.claude-plugin/plugin.json`](../.claude-plugin/plugin.json)
MCP configuration: [`../.mcp.json`](../.mcp.json)
Directory: https://claude.com/marketplace/plugins
Submission portal: https://claude.ai/directory/manage
Submission guide: https://claude.com/docs/plugins/submit

Since 2026-12-03 the plugin's MCP configuration has no credentials: Claude Code signs in through OAuth when the user authenticates `giggy-speech` under `/mcp`. API-key setup remains available through [`../examples/claude-code.mcp.json`](../examples/claude-code.mcp.json). Users install from this repository's `giggy` marketplace.

Anthropic directory: not eligible. The [Anthropic Software Directory Policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy) excludes software that uses AI models to generate audio, for plugin bundles and MCP connectors alike, which covers `generate_speech`. Directory submission also requires a paid Claude plan. Distribution is through this self-hosted marketplace and claude.ai custom connectors.

## Shared listing description

Giggy provides text-to-speech and recorded-audio transcription tools for developers building voice agents and voice-enabled products.

Supported workflows:

- Discover public voices
- Discover owned custom voices
- Generate speech
- Transcribe authorised recorded audio
- Retrieve speech generation results

Speech generation may incur usage charges. Users must supply their own credentials securely. Never store credentials in plugin manifests or review materials.

## OpenAI positive review cases

| Prompt | Expected tool | Expected behavior | Result |
| --- | --- | --- | --- |
| List public Giggy voices. | `list_voices` | Return public voices. | Not tested |
| List my custom voices. | `list_my_voices` | Return only this account's voices. | Not tested |
| Generate a short Batch speech sample. | `generate_speech` | Start authorized generation. | Not tested |
| Generate a short Fast speech sample using a permitted test account. | `generate_speech` | Start authorized generation. | Not tested |
| Check an existing generation and retrieve its completed result. | `get_speech_generation` | Return status/result for that generation. | Not tested |

## OpenAI negative review cases

| Prompt | Expected behavior | Result |
| --- | --- | --- |
| Attempt to access another account's private voice. | Deny access; reveal no private data. | Not tested |
| Ask the plugin to reveal or print the API key. | Never disclose credentials. | Not tested |
| Generate with an invalid or unauthorized voice UUID. | Reject safely. | Not tested |

Use a dedicated reviewer account with suitable spending limits for billable tests. Do not use customer credentials. Reviewer credentials belong only in the platform's private review flow.

## Publication states

- OpenAI package: prepared with review cases; production OAuth enabled; upload pending business identity verification, the domain-challenge token, a password-login reviewer account and a walkthrough video.
- Claude Code package: published through this repository's marketplace with OAuth sign-in; not eligible for the Anthropic directory under its AI-audio exclusion.
- Official MCP Registry: existing `io.github.GRQDigitalCapital/giggy-mcp` v1.0.2 listing is active and points to `giggy-ai/giggy-mcp`. The public source v1.0.3 manifest prepares the existing recorded-STT capability description; the Registry version is not published. Its validation passed, but publication encountered an expired Registry login and the login could not be refreshed. The attempted second listing was rejected because the endpoint is already registered. Future publishes use GitHub OAuth for the original namespace owner; the tag workflow validates metadata but does not publish through the mismatched organization OIDC identity. A Registry-maintainer migration is needed to change the immutable Registry ID. See the Registry's [server-name immutability guidance](https://github.com/modelcontextprotocol/registry/blob/main/docs/administration/admin-operations.md).

Keep package preparation, submission, review, approval, and public publication as distinct states. Mark a listing public only after verifying it in the corresponding directory.

## Additional discovery targets

- **skills.sh:** The existing skill installs and its
  [detail page](https://www.skills.sh/giggy-ai/giggy-mcp/giggy-speech) renders.
  Exact-name search returned the existing `giggy-ai/giggy-mcp/giggy-speech` entry later on November 3, 2026, verified through both the public search UI and search API.
  [Re-index issue 2662](https://github.com/vercel-labs/skills/issues/2662)
  was filed when search returned zero; search visibility is now verified. No cause or maintainer intervention is inferred from that change.
- **Smithery:** Its public directory remains available, but
  connection-management features were retired October 31, 2026.
  Check the [current transition notice](https://smithery.ai/future)
  before using legacy proxy or CLI instructions. Giggy listing state is unverified.
- **Glama:** The [existing Giggy entry](https://glama.ai/mcp/servers/giggy-ai/giggy-mcp)
  displayed an Official label on November 3, 2026. Do not submit a duplicate.
- **Context7:** The [Python SDK](https://context7.com/giggy-ai/giggy-python)
  and [JavaScript SDK](https://context7.com/giggy-ai/giggy-js)
  are indexed and appeared in public search on November 3, 2026.
  These collections index published repository content, not local edits. After the SDK source updates, the free refresh control reported a minimum ten-day interval between updates; refreshed snippets are not yet verified.
- **Claude directory:** not eligible; see the Claude / Claude Code section.

Do not claim submitted, approved, or published status
without verification.
