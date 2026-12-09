<img src="plugins/codex/assets/last-slide.png" width="48" height="48" alt="">

# Last Slide

Turn notes into a private presentation, edit one slide, add a live poll, or rehearse with speaker notes. Open the result in [Last Slide Studio](https://last-slide.com).

These integrations use **Create and edit** access. Your assistant can read presentations you can edit, change existing drafts and create new ones. Changes to shared drafts can be visible to collaborators. This connection cannot publish, change sharing, delete a presentation, or read session reports.

For read-only access, reports, or a different assistant, choose your permissions in [Connect](https://last-slide.com/connect).

You can verify the hosted server in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.last-slide%2Flast-slide/versions/latest) under `com.last-slide/last-slide`. Each assistant manages its own directory and workspace permissions.

## Install

Choose one method per assistant. If you already installed the downloaded `last-slide-edit` marketplace, you can keep it. To switch to this repository, remove the old registration first using the commands below.

### Claude Desktop, Claude on the web and ChatGPT

If your workspace allows custom connections, follow the [Claude connector guide](https://last-slide.com/connect?preset=edit&client=claude-web) or [ChatGPT setup guide](https://last-slide.com/connect?preset=edit&client=chatgpt). Name the connection **Last Slide** and use the full server URL, including the permission choice.

```text
https://last-slide.com/api/mcp?preset=edit
```

Choose OAuth if asked. Sign in to Last Slide and review access. If you cannot add a connection, your workspace owner may need to enable it. See the [Claude instructions](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) or [ChatGPT instructions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) for account requirements.

### Claude Code

```sh
claude plugin marketplace add Anas-Lees/last-slide-plugins --scope user
claude plugin install last-slide-edit@last-slide-edit --scope user
```

Restart Claude Code and open `/mcp`. Select the Last Slide server and authenticate.

### Codex

```sh
codex plugin marketplace add Anas-Lees/last-slide-plugins
codex plugin add last-slide-edit@last-slide-edit
```

Open Plugins in Codex and authorize Last Slide when prompted. Restart the app if the plugin list is stale. In the CLI you can inspect the installation with `codex plugin list`.

### Gemini CLI

```sh
gemini extensions install https://github.com/Anas-Lees/last-slide-plugins
```

Review the extension before approving it. Restart Gemini CLI and run `/mcp auth last-slide-edit` if prompted.

### Google Antigravity

Clone this repository and install the plugin from its root directory.

```sh
git clone https://github.com/Anas-Lees/last-slide-plugins.git
agy plugin validate --strict ./last-slide-plugins
agy plugin install ./last-slide-plugins
```

Sign in to Last Slide when prompted. Ask the assistant to check the connection before opening a deck.

### Cursor and VS Code

- [Install in Cursor](https://cursor.com/install-mcp?name=last-slide-edit&config=eyJ1cmwiOiJodHRwczovL2xhc3Qtc2xpZGUuY29tL2FwaS9tY3A%2FcHJlc2V0PWVkaXQifQ%3D%3D) or use the [Cursor setup guide](https://last-slide.com/connect?preset=edit&client=cursor).
- [Open the VS Code installer](https://last-slide.com/connect?preset=edit&client=vscode) and choose **Add to VS Code**.

For the full Cursor plugin with workflow skills, follow the [local plugin instructions](plugins/cursor/README.md). These editor links connect directly to the hosted MCP server. If the browser blocks handoff, use the native link below in your browser address bar or add an HTTP server manually. In VS Code, run **MCP: Add Server**, select **HTTP**, and choose where to save it.

```text
https://last-slide.com/api/mcp?preset=edit
```

<details>
<summary>Direct editor links to copy</summary>

**VS Code**

```text
vscode:mcp/install?%7B%22name%22%3A%22last-slide-edit%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Flast-slide.com%2Fapi%2Fmcp%3Fpreset%3Dedit%22%7D
```

**Cursor**

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=last-slide-edit&config=eyJ1cmwiOiJodHRwczovL2xhc3Qtc2xpZGUuY29tL2FwaS9tY3A%2FcHJlc2V0PWVkaXQifQ%3D%3D
```

</details>

## Verify your connection

Sign in on **last-slide.com**, review the account and approve the requested access. The server requests `decks:read` and `decks:write`. Keep passwords and tokens out of chat.

In a fresh conversation, ask the assistant to check access before making changes.

> Call check_connection and tell me which Last Slide actions I can use. Leave my library unchanged.

Then try a first draft.

> Turn my notes into five private slides with speaker notes. Put a two-choice audience poll on slide four. Check the saved deck and send me its Studio link.

The assistant can receive content it reads, including speaker notes. Share only material you can use with that assistant. See [Privacy](https://last-slide.com/privacy) and [Terms](https://last-slide.com/terms).

## Remove access

Revoke the grant under Connected apps in [Last Slide settings](https://last-slide.com/settings/ai/connect). Remove the matching editor entry or run the commands for your client.

**Claude Code**

```sh
claude plugin uninstall last-slide-edit@last-slide-edit --scope user
claude plugin marketplace remove last-slide-edit
```

**Codex**

```sh
codex plugin remove last-slide-edit@last-slide-edit
codex plugin marketplace remove last-slide-edit
```

**Gemini CLI**

```sh
gemini extensions uninstall last-slide-edit
```

## Package contents

Version **1.0.1** contains manifests, workflow instructions and the Last Slide icon. Claude Code, Codex and Cursor use separate plugin folders because their MCP configuration formats differ. Gemini CLI reads the extension and skills at the repository root. All four connect to the same [permission-specific service](https://last-slide.com/.well-known/oauth-protected-resource?preset=edit).

## License

Published by Murhaf Abulees. The [MIT license](LICENSE) covers these integration files and their documentation. The Last Slide application and hosted service are excluded. No trademark rights are granted in the Last Slide name or logo.
