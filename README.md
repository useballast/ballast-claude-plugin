# Ballast for Claude

Connect your [Ballast](https://ballast.to) cold email workspace to Claude Code, Claude Chat, and Cowork over MCP. Review campaign stats, read and answer Unibox replies, check sending domain DNS health, and build draft campaigns directly from Claude.

## What is included

- **Remote MCP server (`https://ballast.to/api/mcp`)**: Streamable HTTP with OAuth 2.1 + PKCE and workspace selection on consent.
- **Core outreach tools (`29` tools)**:
  - **Workspace**: `whoami`, `get_billing`, `get_overview`
  - **Domains and mailboxes**: `check_domain`, `list_domains`, `add_domain`, `list_mailboxes`
  - **Leads**: `import_leads`, `list_leads`, `list_lead_lists`, `add_suppressions`
  - **Campaigns**: `list_campaigns`, `create_campaign`, `get_campaign`, `update_campaign`, `set_sequence`, `write_sequence`, `add_leads_to_campaign`, `preview_campaign`, `get_launch_checklist`, `launch_campaign`, `pause_campaign`, `get_campaign_stats`, `get_campaign_analytics`
  - **Replies (Unibox)**: `get_inbox_filters`, `list_threads`, `get_thread`, `send_reply`, `label_thread`
- **Outreach skill (`/ballast-outreach`)**: Guides domain DNS diagnostics, draft campaign building, and Unibox replies while enforcing Ballast's two-step confirmation flow.

## Opt-outs and safety

- Every campaign email includes a one-click unsubscribe header, and unsubscribed or suppressed contacts are automatically skipped across the entire workspace. You can also add addresses or domains to the workspace suppression list with `add_suppressions`.
- Launching a campaign, sending a reply, importing leads, and adding suppressions use a two-step confirmation flow: Ballast returns an exact preview and waits for explicit user confirmation before executing.
- You sign in with your Ballast account and pick a single workspace on the OAuth consent page. Client (view-only) members cannot run MCP actions.
- Revoke access anytime under **Settings -> API keys -> Connected apps** in the Ballast dashboard.

## Links

- Documentation: [ballast.to/docs/mcp](https://ballast.to/docs/mcp)
- Support: [ballast.to/contact](https://ballast.to/contact)
- Privacy Policy: [ballast.to/legal/privacy](https://ballast.to/legal/privacy)
- Terms of Service: [ballast.to/legal/terms](https://ballast.to/legal/terms)
