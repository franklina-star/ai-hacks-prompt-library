# Free Follow-Ups That Send Themselves with Activepieces - AIhack 17

**Tool:** Activepieces (free cloud plan, or free self-hosted, MIT). Power Automate at work.

## The short prompt (from the reel)
> Write a short thank-you email in my voice, and suggest a time to talk.

## Setup guide
1. Sign up at activepieces.com (free cloud plan, no card), or self-host from github.com/activepieces/activepieces (MIT).
2. Click New flow. Trigger: your form app (Google Forms, Typeform, Tally, or a webhook).
3. Add a step: an AI piece (OpenAI, Claude or the built-in AI utility). Paste the full prompt below.
4. Add a step: Gmail or Outlook, Send email, using the AI step's text.
5. Add a step: Google Sheets, Add row (name, email, date, status).
6. Test with a fake form entry, then Publish.
7. Only download from the official page, and ask IT before installing anything on a work laptop.

## The full prompt
Copy this, and replace everything in [brackets]:

```
You write follow-up emails for [your name], a [role/business]. A new person just filled in my contact form. Their name: {{name}}. Their message: {{message}}. Write a reply under 90 words, warm and direct, in my voice (plain words, no hype, no exclamation marks). Thank them for the specific thing they mentioned, answer one obvious question if there is one, and suggest a 20-minute call using this link: [booking link]. Sign off as [your name].
```

**At work?** Only use work files and tools your company allows.
