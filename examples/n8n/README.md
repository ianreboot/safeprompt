# n8n: check a contact form message before AI reads it

[`contact-form-check.json`](contact-form-check.json) is an n8n workflow you can import. A form posts to a webhook, SafePrompt checks the message, and only safe messages go on to the step where your AI, CRM or email tool reads them.

```
Contact form (webhook) -> SafePrompt check -> Safe? -> true:  your AI, CRM or email step
                                                    -> false: blocked, kept away from AI
```

## Set it up

1. In n8n, create a credential of type **Header Auth**. Name: `X-API-Key`. Value: your SafePrompt API key (free at https://dashboard.safeprompt.dev).
2. Import the workflow: **Workflows > Import from File**, and pick `contact-form-check.json`.
3. Open the **SafePrompt check** node and select the credential from step 1.
4. Point your form at the webhook URL from the **Contact form** node. The workflow expects JSON or form fields named `name`, `email`, `message` and, if your form has it, `ip`.
5. Connect your own steps after **Safe message** (an AI agent, Airtable, your CRM, a reply email). Connect a notification after **Blocked** if you want to see what was stopped.

If your form uses different field names, change `$json.body.message` and `$json.body.ip` in the **SafePrompt check** node, and the field names in the two Set nodes.

## The visitor IP

The API needs an `X-User-IP` header on every request. It is the address of the person who filled in the form, not your server or n8n.

- If your form tool saves the visitor IP with each entry (Gravity Forms does), send it in the `ip` field.
- If you post to the webhook from your own website code, read the visitor IP there and add it.
- If you have no IP, the workflow sends `0.0.0.0`. The message is checked the same way, but no IP reputation is looked up for it. Leave automatic IP blocking off in that case.

## What happens when

- **Safe:** the message goes on to your steps.
- **Not safe:** the message goes to the Blocked branch with SafePrompt's reason and threat names.
- **The check fails** (network error, bad key, monthly limit): n8n retries once, then the run stops with an error and the message goes nowhere. Nothing unchecked reaches your AI step.

Quotes, line breaks and emoji in the message are fine: n8n builds the JSON body itself, so nothing needs escaping.

## Turn off the form's own email

If your form also emails each entry to you, that email is an unchecked copy, and an AI in your inbox (Gmail's Gemini, for example) may read it. Turn the form's notification off and send yourself the checked copy from the Safe message branch instead.
