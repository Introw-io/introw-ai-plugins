# Introw for Cursor and Gemini CLI

Ask about and act on your partner program from Cursor or Gemini CLI: partners, deals, commissions, goals.

[Introw](https://www.introw.io) is the agentic PRM and partner portal built into HubSpot and Salesforce.
This repository connects your AI assistant to the Introw MCP server, so your partner program becomes something you ask about and act on in plain language, with every answer read live from your CRM.

## What you can do

- Find partners by tier, region or activity, such as Gold partners with no deal registered this quarter.
- Prepare a partner business review with pipeline, goals, activity and commissions.
- Register a deal, submit or process a form, and approve a deal registration.
- Check commissions, MDF budgets and claims, goals and tier progress.
- Create or update a task, post a partner-facing comment, and update partner fields or CRM properties.
- Look up courses, certificates, form submissions and portal activity.

## Example prompts

- Which Gold partners haven't registered a deal this quarter?
- Prepare a QBR for Acme with pipeline, goals and commission status.
- Register a deal for Acme: contact john@acme.com, $40k, closing next quarter.
- Approve the deal registration Globex submitted yesterday.

## Install

You need an Introw account.
Plans are at [introw.io/pricing](https://www.introw.io/pricing).

### Cursor

Install **Introw** from the Cursor Marketplace, or add the server yourself in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "introw": { "url": "https://app.introw.io/api/mcp" }
  }
}
```

The first tool call opens the Introw sign-in in your browser.

### Gemini CLI

```bash
gemini extensions install https://github.com/Introw-io/introw-ai-plugins
```

Then run `/mcp auth introw` in Gemini CLI and sign in to Introw in the browser window that opens.

## How access works

You connect once through an OAuth sign-in, and the assistant acts only within your own Introw access.
Your Introw admin sets each action to read-only, allowed, approval required or blocked, and every change is logged and written back to your CRM.
You can disconnect at any time from **Settings > Integrations > MCP** in Introw.

Partners of an Introw customer use their own partner MCP server instead.
The server URL is on the **Integrations** page of their partner portal.

## Links

- Setup guide: [Connect an MCP client](https://docs.introw.com/features/developer/mcp/guides/connect-an-mcp-client)
- MCP overview: [docs.introw.com/features/developer/mcp](https://docs.introw.com/features/developer/mcp)
- Privacy policy: [introw.io/privacy-policy](https://www.introw.io/privacy-policy)
- Support: [support@introw.io](mailto:support@introw.io)

## License

MIT
