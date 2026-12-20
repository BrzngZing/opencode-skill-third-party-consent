# third-party-consent

An OpenCode skill that makes the agent ask for your explicit approval **before** any external action that reaches a third party — email, contact forms, directory submissions or withdrawals, comments on someone else's repository, `npm publish`, and similar.

Actions inside your own GitHub repositories and releases stay frictionless, because you are in full control and can undo them.

## Install

```sh
git clone https://github.com/BrzngZing/opencode-skill-third-party-consent.git \
  ~/.config/opencode/skills/third-party-consent
```

On Windows (PowerShell):

```powershell
git clone https://github.com/BrzngZing/opencode-skill-third-party-consent.git "$env:USERPROFILE\.config\opencode\skills\third-party-consent"
```

Or simply copy `SKILL.md` into `~/.config/opencode/skills/third-party-consent/SKILL.md`. OpenCode discovers the skill automatically; run `opencode reload` or restart if it does not appear immediately.

## What it enforces

**Always ask first (show full content + recipient + reversibility, wait for explicit consent):**

- Emails, contact forms, support tickets
- Submitting, editing, or withdrawing an entry in a plugin directory, registry, or community list
- Issues, PRs, reviews, comments, posts, or messages toward third parties
- `npm publish` or publishing to any third-party registry/store
- Any non-read-only request that notifies a third party, creates a record you cannot delete, or cannot be undone unilaterally

**No per-action approval needed:**

- Local reads/writes, tests, builds, read-only public lookups
- Commit, push, branches, topics, releases, visibility changes on repositories you own

**Other rules:**

- A request to "withdraw" or "contact them" is not blanket permission to pick a third-party channel and send immediately
- Approval applies only to the exact recipient, channel, and content shown
- If something was sent by mistake, report it immediately and do not send a corrective external message without approval

## Files

- `SKILL.md` — the skill definition and full rules

## License

MIT
