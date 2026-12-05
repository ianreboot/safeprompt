# Zapier: check a contact form message before AI reads it

Add two steps right after your form trigger: a **Webhooks by Zapier** POST that sends the message to SafePrompt, and a **Filter** that only lets safe messages through. Every step after the filter (ChatGPT, an AI agent, Airtable, your CRM, a reply email) only sees checked messages.

```
Form trigger -> Webhooks by Zapier (POST to SafePrompt) -> Filter (Safe is true) -> your AI, CRM or email steps
```

Webhooks by Zapier is a premium app, so it needs a paid Zapier plan.

## Step 1: Webhooks by Zapier, event "POST"

| Field | Value |
|---|---|
| URL | `https://api.safeprompt.dev/api/v1/validate` |
| Payload Type | `json` |
| Data | `prompt` = the forms message field |
| Wrap Request In Array | No |
| Unflatten | Yes |
| Headers | `X-API-Key` = your SafePrompt API key (free at https://dashboard.safeprompt.dev) |
| | `X-User-IP` = the visitor IP from the form, or `0.0.0.0` (see below) |

Map the message into **Data**. Don't paste it into a hand-written JSON body: with Payload Type `json`, Zapier builds the body itself, so quotes and line breaks in the message can't break it.

Test the step. The response has `Safe` (true or false), `Reasoning` and `Threats`.

## Step 2: Filter by Zapier

Only continue if: **Safe** (from step 1) **(Boolean) Is true**.

Messages that fail the filter stop there. If you want to see them, use **Paths by Zapier** instead of a Filter: one path for `Safe` is true, and one for `Safe` is false that emails you the `Reasoning`.

## The visitor IP

The API needs an `X-User-IP` header on every request. It is the address of the person who filled in the form, not Zapier's.

- Some form apps pass the visitor IP into the Zap (Gravity Forms saves it with each entry). Map that field.
- If your form app doesn't, use `0.0.0.0`. The message is checked the same way, but no IP reputation is looked up for it. Leave automatic IP blocking off in that case.

## What happens when

- **Safe:** the Zap goes on to your steps.
- **Not safe:** the Filter stops the Zap. Nothing after it runs.
- **The check fails** (network error, bad key, monthly limit): the Webhooks step errors and the Zap stops, so nothing unchecked reaches your AI step. Zapier shows the error in the Zap history.

## Turn off the form's own email

If your form also emails each entry to you, that email is an unchecked copy, and an AI in your inbox (Gmail's Gemini, for example) may read it. Turn the form's notification off and have the Zap email you the checked copy after the Filter.
