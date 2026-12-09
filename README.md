# Co-Signal for Claude

Co-Signal shows a company where its accounts and leads overlap with its partners' records, so its team can plan co-sell work. This plugin brings Co-Signal into Claude. It carries the Co-Signal connector and the co-sell skills that use it, so one install gives you both with nothing to fill in.

## What is in version 0.1.0

- The Co-Signal connector, so Claude can read what your partners share with you.
- The account brief skill. Name an account and Claude briefs you on it in one call: which partners overlap it, what they share and the play to run next.
- The ecosystem prospecting skill. Claude ranks your own accounts by partner overlap and says the next move for each. A workspace admin also gets net new accounts by partner.
- The co-sell copilot skill. Claude asks a partner for an introduction or context on one of your accounts. It sends the request only after your clear yes, and then adds an internal note to the account in Co-Signal.

More skills are added to this list as they ship, and each release is noted in the changelog.

## Install in Claude Code

Add the marketplace, then install the plugin:

```
/plugin marketplace add co-signal/claude-plugin
/plugin install co-signal@co-signal
```

If the repository is private, sign in to GitHub first with `gh auth login` and then `gh auth setup-git`, or use an SSH key. Without an SSH key, set `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`.

## Sign in

Open `/mcp`, pick `co-signal` and sign in with your work account. On the consent screen, leave the boxes that start ticked as they are. Tick "Create co-sell drafts" to let the co-sell copilot prepare a draft, and "Requests" to let it send the draft after you say yes, once sending from the chat is switched on for your workspace. Without "Requests", or when sending is not switched on, it gives you a link to approve the draft in Co-Signal. If a skill says a permission is missing, connect Co-Signal again and tick it.

If you already added a Co-Signal connector by hand, under any name, remove it so you see one set of tools. In Claude Code, run `claude mcp remove` with the name of the connector, and add `-s user` if you added it for your user. On claude.ai or Claude Desktop, remove it under Settings, then Connectors.

## What data is sent

Only what the Co-Signal tools return to your assistant. Each partner chooses what it shares, and a workspace member sees only the accounts they own. Nothing else leaves your workspace, and you can revoke the connection at any time in Co-Signal.

## Skills

- `account-brief`: a brief costs 1 company MCP credit, and 2 when a name matches several accounts and you pick one.
- `ecosystem-prospecting`: for a rep this costs 1 company MCP credit, 2 if it calls `get_me` first to learn your role. An admin's net new view adds 2 per partner, and 2 more when a partner has to be looked up by name, up to 8 in all.
- `co-sell-copilot`: with sending on, a full run costs 11 to 15 company MCP credits. With sending off, it costs 6 to 8, and you open the draft in Co-Signal to send it yourself.

## Credits

Each skill states its cost. A brief costs 1 company MCP credit, and 2 when a name matches several accounts and you pick one.

## claude.ai, Claude Desktop and Cowork

Upload the plugin zip, or the zip of a single skill folder, and add the Co-Signal connector from the setup guide, at the path `/developers/connect-ai-assistant` on co-signal.com. A skill uploaded on its own does not bring the connector with it.

## Privacy

Read the [Co-Signal privacy policy](https://co-signal.com/legal/privacy).

## Licence

MIT. See the LICENSE file.
