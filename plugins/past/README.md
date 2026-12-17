# past.dev for Devin

Your Devin sessions become memory, each session opens with the project's brief, and every prompt
reaches the model with what past.dev recalls for it. The full guide is the repository's
[README](https://github.com/pastdotdev/devin-plugin#readme).

## Connect with Devin Secrets

In Devin Cloud, add two Key-value secrets under **Settings → Resources → Secrets**:
`PAST_API_KEY` for your past.dev project API key and `PAST_IDENTITY` for the email or id to attribute
memories to. Use Personal scope for your own sessions; use organization scope only for a project
and identity meant for every member. See [Devin's secrets guide](https://docs.devin.ai/product-guides/secrets).

Start a session and run `/past:connect` with no credential values. The skill binds the stored
secrets to the connect command using shell variable references and saves `~/.past/config.json`
(mode `600`) for the hooks and recall tool. Devin does not export secrets to every process.
Run `/past:status` to check the connection. Repeat `/past:connect` in each new cloud session,
reusing the saved secrets.

For the CLI or Desktop, set `PAST_API_KEY` and `PAST_IDENTITY` in the terminal that starts Devin,
then run `/past:connect`. Keep the key out of chat and repository files.

**Cloud reply capture is limited.** In a fresh Devin Cloud session tested on 17 December 2026,
the `Stop` hook supplied an empty assistant message. Automatic capture included user prompts only;
assistant replies were not captured. Prompt recall, the `past_recall` tool and `/past:ingest`
worked in that test. The plugin does not read Devin's internal transcript store.

## Configuration

`~/.past/config.json`, shared with every past.dev plugin on the machine:

| Key | Default | What it does |
|---|---|---|
| `apiKey` | none | the project API key, `past_sk_…`; `/past:connect` writes it |
| `identity` | none | who every memory is attributed to, and who recall reads as; recall is off without it |
| `apiUrl` | `https://api.past.dev` | a self-hosted deployment's address |
| `audience` | the whole project | the audience slug what is sent is kept to |
| `recall` | `true` | `false` turns off every recall: the brief, the prompt's and `past_recall` |
| `promptRecall` | `true` | `false` turns off the recall beside every prompt alone |
| `ingest` | `true` | `false` keeps sessions on this machine |
| `sittingMinutes` | `30` | a pause this long starts a new sitting; 5 at least |
| `sittingKilobytes` | `50` | this much conversation starts a new sitting; 10 at least |
| `idleMinutes` | `720` | how long a turn that never finished holds its session |
| `deny` | `[]` | paths whose sessions are never read, matched as substrings of the folder |

`PAST_API_KEY`, `PAST_IDENTITY` and `PAST_API_URL` override the file.

## Files

- `~/.past/devin/<session>.jsonl`: one journal per session, prompts, available replies and turn timestamps.
- `~/.past/devin/past.mjs`: the launcher the skills run.
- `~/.past/state.json`: what was sent, under `hosts.devin`.
- `~/.past/hosts/devin.json`: when the hooks last ran.

Every file is readable only by you.
