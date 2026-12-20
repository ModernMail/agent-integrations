# Modern Mail for Claude

Write thoughtful personal letters with Claude and save them as Modern Mail drafts. The plugin combines a letter-writing workflow with Modern Mail's authenticated remote MCP connector.

## Install in Claude Code

```
/plugin marketplace add ModernMail/agent-integrations
/plugin install modern-mail@modern-mail
```

Then run `/mcp`, choose **modern-mail** and sign in to your Modern Mail account in the browser. Sign-in uses Modern Mail's public Claude Code OAuth client over a local callback on port 47823; no API key or secret belongs in this package. To update later, run `/plugin update modern-mail@modern-mail`.

## Setup on claude.ai

Connect Modern Mail from its Connectors tab and sign in to your Modern Mail account through OAuth. Ask Claude to write a thank-you note, browse stationery, or revise an existing draft. Choose a card when prompted and review the saved result in Modern Mail.

## Examples

- “Help me write a thank-you note to our hosts. Show me suitable stationery, then save a draft after I choose.”
- “Find my draft to Rowan and make it warmer without making it longer. Show me the change before you save it.”
- “Add a birthday letter for my sister to my Birthdays collection.”

## Troubleshooting

If the Modern Mail tools are unavailable or return an authorization error, sign in again: run `/mcp` in Claude Code, or reconnect Modern Mail from the Connectors tab on claude.ai. If sign-in cannot start in Claude Code, make sure nothing else is using local port 47823. If a save is uncertain, ask Claude to check the letter before retrying so a duplicate is not created. For anything else, contact [support](https://www.modernmailapp.com/pages/contact).

## Boundaries

The plugin prepares drafts; it does not purchase postage, submit orders, print, or send mail. Collections containing Cart or Sent letters cannot accept new members. Saving text does not generate handwriting. You can add pages of your own handwriting and give permission in the conversation where the client offers Modern Mail's setup step, or set up in the Modern Mail app. You can preview a saved draft in your handwriting; the image matches the app's preview, including the card's fold line, and on a folded card you can choose to use both inside panels. Previews are review copies: accepting handwriting, paying and sending happen only in Modern Mail.

## Data handling

The plugin sends requested letter copy, recipient details, card choices, and record identifiers to your Modern Mail account through https://mcp.modernmailapp.com. Handwriting pages you choose to add, and preview images of your drafts, pass through this conversation. The Markdown/JSON package itself has no independent storage or telemetry. Modern Mail and Claude handle service-side data under their respective policies. Do not include credentials in prompts or package files.

## Status

Version 0.2.0. Available from the `modern-mail` Claude Code marketplace in this repository. Listing in Anthropic's directory depends on Anthropic's review.

## Public links

- [Privacy policy](https://www.modernmailapp.com/policies/privacy-policy)
- [Support](https://www.modernmailapp.com/pages/contact)
- [Terms of service](https://www.modernmailapp.com/policies/terms-of-service)

For optional Claude handwriting previews, see the [write-letter skill](skills/write-letter/SKILL.md).
