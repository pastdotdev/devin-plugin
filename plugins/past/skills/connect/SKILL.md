---
name: connect
description: Connect this machine to a past.dev project using PAST_API_KEY and PAST_IDENTITY from Devin Secrets or the local environment. Run it only when the person asks for it.
triggers:
  - user
permissions:
  allow:
    - Exec(node "$HOME/.past/devin/past.mjs" connect)
---

# Connect past.dev

Use the saved `PAST_API_KEY` and `PAST_IDENTITY` secrets. In Devin Cloud, bind those secrets as
environment variables for the command below; secrets are not automatically exported to every
process. In the CLI or Desktop, use the variables from the environment that started Devin.

Keep the variable references in the command: do not read the values into the conversation or
replace them with literal credentials. Do not print the environment or enable shell tracing.
If either variable is missing, ask the person to add it in **Settings → Resources → Secrets**
(or set it in their local terminal), then retry. Never ask them to paste the key into chat.

Run this command in the terminal. Show what it prints, word for word.

```bash
node "$HOME/.past/devin/past.mjs" connect "$PAST_API_KEY" "$PAST_IDENTITY"
```

- The project API key starts with `past_sk_`. It comes from the past.dev console, under Build › API keys.
- The identity is who every memory is attributed to: an email or an id.
- If the person uses a self-hosted deployment, bind `PAST_API_URL` too and append `"$PAST_API_URL"`
  as the third argument. Do not substitute a literal API key to pass a URL.
- If the person asks to connect with an audience, append `--audience <slug>` with their chosen slug.
- If the person only asks to change the audience, run
  `node "$HOME/.past/devin/past.mjs" connect --audience <slug>` without credentials. This keeps the
  saved connection. `--audience project` gives it back to the whole project.
- Never repeat the key in a reply, and never write it into a file of the repository.

The command saves the connection in `~/.past/config.json`, readable only by the current user,
so hooks and the recall tool can use it without secret bindings on every process. A new cloud
session has a fresh machine: run `/past:connect` again using the saved secrets.

If the file `$HOME/.past/devin/past.mjs` does not exist, the plugin's hooks have not run yet. Ask the person to start a new session, then run the command again.
