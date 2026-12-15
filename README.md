# Luthor

![Luthor](assets/logo.png)

Luthor is an AI-assisted marketing compliance platform for registered investment advisers, wealth managers and the agencies that write for them. This plugin connects your AI assistant to your Luthor account so it can pre-review marketing content against the SEC Marketing Rule, FINRA communications rules and your firm's own policies, explain the findings, suggest approved disclosures, brief copywriters, and route content to your human compliance reviewers.

Luthor's AI output is a pre-review. Final approval always stays with your firm's compliance team.

## What's included

- **Luthor MCP server** (`https://app.luthorapp.com/api/v1/mcp`): tools to submit text or a URL for review, find existing reviews, check review status, list open findings, upload a revised draft, compare versions, fact-check claims, suggest disclosures, create a revision brief, request human review and export an audit packet, plus read-only resources for your workspaces, policies and approved disclosure language.
- **Skill `luthor-marketing-review`**: guides the assistant through the review workflow, keeps approved disclosure text verbatim, and only routes content to people when you ask.

## Requirements

- A Luthor account. Contributors and admins can connect; read-only users cannot.
- Sign-in uses OAuth. The first time a Luthor tool runs, your assistant opens a Luthor sign-in and consent page. You choose to allow or cancel. No API key is needed.

## Install

**Claude (claude.ai, Desktop, Cowork):** add Luthor AI from the directory under Customize → Plugins, then connect it from the plugin's Connectors tab.

**Claude Code:**

```bash
claude plugin marketplace add Luthor-Org/luthor-plugin
claude plugin install luthor-ai@luthor-ai
```

If you installed the plugin earlier as `luthor@luthor`, it was renamed to `luthor-ai` and that install no longer updates. Remove it with the commands below, then run the two install commands above:

```bash
claude plugin uninstall luthor@luthor
claude plugin marketplace remove luthor
```

**ChatGPT and Codex:** add Luthor from the ChatGPT plugin directory.

**Any MCP client:** add `https://app.luthorapp.com/api/v1/mcp` as a remote (Streamable HTTP) MCP server and complete the OAuth sign-in.

## Data and privacy

The plugin sends data only to Luthor at `app.luthorapp.com`:

- Content you ask the assistant to review (text or a URL) is sent to Luthor and stored as a review in your firm's Luthor account, where your colleagues and compliance reviewers can see it.
- Tool calls are recorded in your firm's integration audit log, including who made them and when.
- Luthor returns review results, findings and approved language from your account. The plugin does not read your files, chat history or memory, and it runs no local code.

You can disconnect at any time in Luthor under Settings → Connected apps; admins can disconnect any member's connection. See the [Luthor privacy policy](https://luthor.ai/privacy-policy) and [terms of service](https://luthor.ai/terms).

## License

Proprietary. Copyright (c) 2026 Luthor. All rights reserved. You may install and use this plugin with a Luthor account under the [Luthor terms of service](https://luthor.ai/terms); see [LICENSE](LICENSE).

## Support

Documentation: https://app.luthorapp.com/api-docs/index.html#mcp-connect
Contact: https://www.luthor.ai/contact
