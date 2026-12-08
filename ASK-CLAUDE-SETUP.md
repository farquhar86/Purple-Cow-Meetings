# Ask Claude in Round Up — setup

Adds an **Ask Claude** button to the bottom right of every logged-in screen. It opens a side
panel where anyone with a Round Up login can ask things like:

- "Which priorities are off track?"
- "What's on my plate this week?"
- "How are my priorities doing?"
- "How did Breakage % trend this quarter?"

Each answer ends with a "Looked at:" line saying which parts of Round Up it read.

**Read-only.** Claude in the panel can look things up but can't change anything. It's only
given the connector's read tools, never the update ones.

**Same access as the person asking.** The panel sends the person's own login, and Claude
reads Round Up as them. A Team-role user only gets answers about the priorities and special
projects they PM or have a task on, the metrics they own, their own to-dos and the meetings
they're in, exactly as in the app.

The conversation lives only in that browser tab. It's gone on refresh, on **↺** (new
conversation) and on log out. Nothing is saved.

---

## How it fits together

```
Ask Claude panel (index.html)
   │  POST  …/functions/v1/claude-connector/ask   (the person's own session token)
   ▼
Supabase Edge Function "claude-connector"  ──►  Claude API (api.anthropic.com)
   │  runs Claude's read-tool calls as that person
   ▼
Round Up's Supabase tables (database rules apply as usual)
```

It's a new route on the existing `claude-connector` function, so it reuses the connector's
read tools and its Team-role rules. The Claude connector itself (the one people add in their
own Claude app) works exactly as before.

The API key lives only in Supabase's secrets. It's never in `index.html` (the repo is public).

---

## One-time setup

Do steps 1 to 3 **before** the new `index.html` goes live, so nobody clicks the button before
it's switched on. (If they do, the panel just says Ask Claude isn't switched on yet.)

### 1. Get a Claude API key

The API is billed per use, separately from the Claude Team seats.

1. Go to the Claude Console, <https://platform.claude.com/>, and sign in (or create the Purple
   Cow organization). If it asks for billing, add a payment method and credits.
2. **Set a monthly spend limit** so the bill can't surprise anyone:
   <https://platform.claude.com/spending/spend-limits>.
3. Open the API keys page, <https://platform.claude.com/keys/api-keys>, and click **Create key**.
   If it first offers other ways to connect, choose **Continue with an API key**.
   - **Name:** `Round Up Ask Claude`
   - **Expires:** your call. You can't change it later, so note the date somewhere; the panel
     stops answering the day it expires until a new key goes into step 2.
   - **Linked account:** a service account if you're offered one (so the key doesn't depend on
     one person's login), otherwise yourself.
   - **Scope:** one workspace (the default one is fine). Don't pick **Organization**: that kind
     of key needs extra settings this function doesn't send.
4. **Copy the key right away.** The Console only shows it once. Treat it like a password and
   don't paste it anywhere except step 2.

### 2. Add the secret in Supabase

Supabase ▸ Project Settings ▸ Edge Functions ▸ **Secrets**:

| Name | Value |
|---|---|
| `ANTHROPIC_API_KEY` | the key from step 1 |
| `ASK_CLAUDE_MODEL` | *(optional)* leave it out to use `claude-sonnet-5-5`. Set `claude-haiku-5-5` to make it cheaper and faster, or `claude-opus-5-5` for harder questions. |

### 3. Redeploy the connector function

1. Supabase ▸ Edge Functions ▸ `claude-connector` ▸ **Code**.
2. Paste in the whole of `claude-connector-function.ts` from this repo. **Deploy.**
3. **Check the "Last deployed" timestamp actually changed.** Deploys have silently failed before.
4. **Verify JWT stays OFF** (Settings). The function checks the login itself.

### 4. Put the new `index.html` live

Merge the pull request (or push `index.html`). GitHub Pages rebuilds in about a minute;
hard-refresh (Cmd+Shift+R).

### 5. Check it works

1. Log in, click **Ask Claude**, and ask "Which priorities are off track?". The answer should
   match the Priorities page, and end with "Looked at: Priorities".
2. Ask a Team-role person (or a Team-role test login) to ask the same question. They should
   only see their own priorities.
3. Supabase ▸ Edge Functions ▸ `claude-connector` ▸ **Logs**: each question writes one line,
   `ask <email> (<role>) rounds=… in=… cached=… out=… model=…`. That's who asked and how many
   tokens it used. The question and answer themselves are never logged.

---

## Day to day

- **Cost:** each question is a few Claude calls (one per lookup plus the answer). The log line
  above shows the tokens; the Console's usage page shows the spend. The spend limit from step 1
  is the hard stop.
- **Switch it off:** delete the `ANTHROPIC_API_KEY` secret. The button stays, and the panel
  says Ask Claude isn't switched on yet. Everything else in the app is unaffected.
- **Rotate the key:** make a new one (step 1), replace the secret (step 2), then delete the old
  key in the Console. No redeploy needed.

## Troubleshooting

| What you see in the panel | Why / fix |
|---|---|
| *"Ask Claude isn't switched on yet…"* | `ANTHROPIC_API_KEY` isn't set (step 2), or the function wasn't redeployed after (step 3). |
| *"Ask Claude's API key isn't working…"* | The key was mistyped, revoked or expired. Make a new one (step 1) and replace the secret. |
| *"Claude is busy right now…"* | The Claude API is rate limiting or overloaded. Try again in a minute. If it keeps happening, check the Console's rate limits. |
| *"Ask Claude isn't answering (status 404)…"* | The deployed `claude-connector` is the old version without the `/ask` route. Redeploy (step 3). |
| *"Please log in again."* | The person's login expired. Log out and back in. |
| An answer is missing something they can see in the app | Check their role in Manage users. Claude sees what the connector shows for that role, which mirrors the app. |
