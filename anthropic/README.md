# Modern Mail for Claude

Write thoughtful personal letters with Claude and save them as Modern Mail drafts. The plugin combines a letter-writing workflow with Modern Mail's authenticated remote MCP connector.

## Setup

Install the plugin, connect Modern Mail from its Connectors tab, and sign in to your Modern Mail account through OAuth. No API key belongs in this package. Ask Claude to write a thank-you note, browse stationery, or revise an existing draft. Choose a card when prompted and review the saved result in Modern Mail.

## Examples

- “Help me write a thank-you note to our hosts. Show me suitable stationery, then save a draft after I choose.”
- “Find my draft to Rowan and make it warmer without making it longer. Show me the change before you save it.”
- “Add a birthday letter for my sister to my Birthdays collection.”

## Troubleshooting

If the Modern Mail tools are unavailable or return an authorization error, reconnect Modern Mail from the Connectors tab and sign in again. If a save is uncertain, ask Claude to check the letter before retrying so a duplicate is not created. For anything else, contact [support](https://www.modernmailapp.com/pages/contact).

## Boundaries

The plugin prepares drafts; it does not purchase postage, submit orders, print, or send mail. Collections containing Cart or Sent letters cannot accept new members. Handwriting composition is distinct from saving text and requires human review in Modern Mail. You set up Your handwriting in Modern Mail by adding photos or scans of pages you wrote by hand; this connection does not offer in-chat handwriting setup, so the plugin does not collect handwriting images or permission.

## Data handling

The plugin sends requested letter copy, recipient details, card choices, and record identifiers to your Modern Mail account through https://mcp.modernmailapp.com. The Markdown/JSON package itself has no independent storage or telemetry. Modern Mail and Claude handle service-side data under their respective policies. Do not include credentials in prompts or package files.

## Status

Version 0.1.2, prepared for the Claude Directory. Listing availability depends on Anthropic's review. The plugin uses Modern Mail's remote MCP connector, which is listed separately.

## Public links

- [Privacy policy](https://www.modernmailapp.com/policies/privacy-policy)
- [Support](https://www.modernmailapp.com/pages/contact)
- [Terms of service](https://www.modernmailapp.com/policies/terms-of-service)

For optional Claude handwriting previews, see the [write-letter skill](skills/write-letter/SKILL.md).
