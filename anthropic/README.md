# Modern Mail for Claude

Write thoughtful personal letters with Claude and save them as Modern Mail drafts. The plugin combines a letter-writing workflow with Modern Mail's authenticated remote MCP connector.

## Setup

Connect Modern Mail through Claude’s directory. In the browser, sign in or choose **Create Account** where offered during Connect, then review the access request. In Claude Code, run `/mcp`, choose **modern-mail** and sign in through the browser. No API key is needed.

Ask Claude to write a thank-you note, browse stationery, or revise an existing draft. Choose a card when prompted and review the saved result in Modern Mail.

## Examples

- “Help me write a thank-you note to our hosts. Show me suitable stationery, then save a draft after I choose.”
- “Find my draft to Rowan and make it warmer without making it longer. Show me the change before you save it.”
- “Add a birthday letter for my sister to my Birthdays collection.”

## Troubleshooting

If the Modern Mail tools are unavailable or return an authorization error, sign in again: run `/mcp` in Claude Code, or reconnect Modern Mail from Claude's Connectors settings. If a save is uncertain, ask Claude to check the letter before retrying so a duplicate is not created. For anything else, contact [support](https://www.modernmailapp.com/pages/contact).

## Reviewing and buying letters

Choose stationery, create a collection or save a standalone draft. Claude can change a collection’s name and writing brief while all its letters are Drafts. Saving text does not create handwriting. If you need to set up your handwriting, follow the Modern Mail setup link. Only share pages through a supported setup flow with your permission.

1. Ask for a handwriting preview. On a supported Modern Mail card, choose **Approve Handwriting** yourself. Using both inside panels only changes the layout. Replacing hand-drawn ink requires a second confirmation.
2. Review the **Final Product**: stationery, handwriting, US envelope and itemized price. Only you can choose **Proceed to Checkout** for the selected letters or whole collection. Other Cart items stay out of that checkout.
3. Pay in **Shopify Hosted Checkout**, outside Claude. Opening checkout does not pay for, print or mail anything. Claude cannot approve handwriting, start checkout or pay for you.

Without interactive cards, including in a text-only Claude Code session, use the summary and Modern Mail links to review and continue. Check the selection in Cart before paying. If you leave without paying, you can ask Claude to return unpaid Cart letters or a whole collection to Drafts for edits. Sent letters stay locked.

## Data handling

The plugin sends requested letter copy, recipient details, card choices, and record identifiers to your Modern Mail account through https://mcp.modernmailapp.com. Handwriting pages you choose to add, and preview images of your drafts, pass through this conversation. The Markdown/JSON package itself has no independent storage or telemetry. Modern Mail and Claude handle service-side data under their respective policies. Do not include credentials in prompts or package files.

## Status

Version 0.2.4. This source snapshot does not establish which features your client offers.

## Public links

- [Privacy policy](https://www.modernmailapp.com/policies/privacy-policy)
- [Support](https://www.modernmailapp.com/pages/contact)
- [Terms of service](https://www.modernmailapp.com/policies/terms-of-service)

For optional Claude handwriting previews, see the [write-letter skill](skills/write-letter/SKILL.md).
