# Gravel Host for Cursor, Grok Build, Kiro, Gemini CLI and VS Code

Check which game servers are online, diagnose a Minecraft crash or manage backups from your editor. Sign in with your [Gravel Host](https://gravelhost.com/) panel account and choose which servers and permissions to share.

All clients connect directly to the hosted [Gravel Host MCP server](https://gravelhost.com/ai-connector). Panel sign-in requires no local server or API key.

[Cursor and Grok Build](#cursor-and-grok-build) · [Kiro](#kiro) · [Gemini CLI](#gemini-cli) · [VS Code](#vs-code) · [Example requests](#first-request)

## Cursor and Grok Build

Choose one of the following methods to avoid duplicate connections.

### Install the full plugin locally

The [plugin](.cursor-plugin/plugin.json) includes the MCP connection and a [troubleshooting guide](cursor-skills/gravelhost-diagnose/SKILL.md) for crashes, startup failures and lag.

1. Clone this repository into the local plugins folder using the command below, or [download the ZIP](https://github.com/mikewazowskiXD/gravelhost/archive/refs/heads/main.zip) and extract it there. Rename the extracted folder to `gravelhost`. On Windows the destination is `%USERPROFILE%\.cursor\plugins\local\gravelhost`.
2. Check that `~/.cursor/plugins/local/gravelhost/.cursor-plugin/plugin.json` exists. Restart the editor or run **Developer: Reload Window**.
3. Open **Customize** and check that **Gravel Host**, the `gravelhost` MCP server and the `gravelhost-diagnose` skill appear. Managed workspaces may restrict local plugin imports.

```sh
git clone https://github.com/mikewazowskiXD/gravelhost.git "$HOME/.cursor/plugins/local/gravelhost"
```

### Connect just the MCP server

[Add Gravel Host to Cursor](https://cursor.com/install-mcp?name=gravelhost&config=eyJ1cmwiOiJodHRwczovL21jcC5ncmF2ZWxob3N0LmNvbS9tY3AifQ%3D%3D) and review the installation prompt. If the editor does not open, copy the `gravelhost` entry from [mcp.json](mcp.json) into `mcpServers` in your Cursor MCP settings. Keep your other entries.

### Sign in and verify the connection

1. Enable the connection. When prompted, sign in through the Gravel Host panel and select one server. Grant only the access you need.
2. In a new chat, try the [first request](#first-request) and check the result against your panel.
3. If you installed the full plugin, try “Use gravelhost-diagnose to investigate the last crash on my Survival server. Leave the server unchanged.” Substitute the name of a server you approved.

The troubleshooting guide directs the agent to use read-only checks. The panel permissions you grant determine which actions are available to the client, including any changes to a server.

## Kiro

[Add Gravel Host to Kiro IDE](https://kiro.dev/launch/mcp/add/?name=gravelhost&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.gravelhost.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D). Review the endpoint, confirm the installation and sign in through the Gravel Host panel. Select one server and grant only the permissions you need.

For manual setup in Kiro IDE or Kiro CLI, add the `gravelhost` entry under `mcpServers` in `~/.kiro/settings/mcp.json`. Preserve any existing servers. Use either the install link or the manual setup to avoid duplicate connections.

```json
{
  "mcpServers": {
    "gravelhost": {
      "url": "https://mcp.gravelhost.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Once connected, ask “Which of my Gravel Host servers are online? Leave them unchanged.” Check the result against your panel. For troubleshooting, ask “What caused the last Minecraft startup failure on Survival?” Replace Survival with a server you selected.

This configuration leaves automatic approvals off. To disconnect, remove the server entry and revoke its access in [AI Apps](https://panel.gravelhost.com/ai-connections). See [Kiro’s MCP configuration guide](https://kiro.dev/docs/mcp/configuration/) for browser sign-in and troubleshooting.

## Gemini CLI

Install with [Gemini CLI](https://geminicli.com/docs/extensions/releasing/) and Git available on your machine.

```sh
gemini extensions install https://github.com/mikewazowskiXD/gravelhost
```

If you have a downloaded copy, extract it and run `gemini extensions install ./gravelhost` from the folder containing `gravelhost` instead.

1. Review the extension details and confirm installation. Restart Gemini CLI.
2. Run `/mcp list` and look for `gravelhost`. If it needs authentication, run `/mcp auth gravelhost`.
3. Sign in through the Gravel Host panel. Select the servers and permissions you want to share. For a first check, grant view access to one server.
4. Try the read-only request below.

## VS Code

[Open the Gravel Host configuration in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522gravelhost%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.gravelhost.com%252Fmcp%2522%257D) and review it before installing. In the Command Palette, choose **MCP: List Servers**, select **gravelhost** and start it. Complete the browser sign-in when prompted.

For manual setup, run **MCP: Add Server** in the Command Palette, choose **HTTP**, enter `https://mcp.gravelhost.com/mcp`, and name the server `gravelhost`. If you edit an existing `mcp.json` instead, add the `gravelhost` entry under `servers` and keep your other entries.

```json
{
  "servers": {
    "gravelhost": {
      "type": "http",
      "url": "https://mcp.gravelhost.com/mcp"
    }
  }
}
```

## First request

> List the servers I approved and show their current status. Do not make any changes.

To investigate a crash, use the name of a server you selected.

> Read the latest crash report for my Survival server. Explain the likely cause and suggest a fix. Wait for approval before changing anything.

## Access and privacy

Each configuration connects to `https://mcp.gravelhost.com/mcp` over Streamable HTTP. These files include no credentials, executable scripts or automatic approvals. Information returned by a tool, such as server logs or configuration details, is shared with the AI client you use. Never paste panel credentials into a chat.

If a server is missing, check the connected account, selected servers and permissions. Review activity or revoke access in [AI Apps](https://panel.gravelhost.com/ai-connections).

To uninstall the local plugin, remove the `gravelhost` folder from the local plugins directory and reload the editor. For Gemini CLI, run `gemini extensions uninstall gravelhost`. For a direct MCP connection in Cursor or VS Code, remove the server entry from your MCP configuration.

[Setup and troubleshooting](https://gravelhost.com/ai-connector) · [Support](https://gravelhost.com/contact) · [Privacy](https://gravelhost.com/legal#privacy)

## Plugin license

The [MIT license](LICENSE) applies to the Cursor and Grok Build plugin manifest, MCP configuration, troubleshooting skill and plugin documentation. Gravel Host retains its brand and trademark rights. Use of the hosted service is subject to [Gravel Host’s terms](https://gravelhost.com/legal).
