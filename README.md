# Gravel Host for Gemini CLI and VS Code

Connect to your [Gravel Host](https://gravelhost.com/) game servers from Gemini CLI or GitHub Copilot in VS Code. Check server status, investigate a crash, and manage backups with the access you approve.

This repository contains the Gemini CLI extension manifest and VS Code setup instructions. Both clients connect directly to the hosted [Gravel Host MCP server](https://gravelhost.com/ai-connector). No local server or API key is required for panel sign-in.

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

The extension contains a single Streamable HTTP connection to `https://mcp.gravelhost.com/mcp`. It includes no credentials, executable scripts or automatic approvals. Available tools depend on the server, service and permissions you grant. Information returned by a tool, such as server logs or configuration details, is shared with the AI client you use.

Review activity or revoke access in [AI Apps](https://panel.gravelhost.com/ai-connections). To remove the Gemini extension locally, run `gemini extensions uninstall gravelhost`. In VS Code, remove the server from your MCP configuration. If you previously added the same server manually, keep only one configuration per client.

[Setup and troubleshooting](https://gravelhost.com/ai-connector) · [Support](https://gravelhost.com/contact) · [Privacy](https://gravelhost.com/legal#privacy)
