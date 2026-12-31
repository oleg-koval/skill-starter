# skill-starter

A template for a repo that ships one agent skill, installable in Claude Code and Codex, with an
optional first-run credential prompt.

## Use it

```sh
gh repo create my-skill --template oleg-koval/skill-starter --public --clone
cd my-skill
```

Then:

1. Rename `skills/example-skill/` and the `name:` in its `SKILL.md` (they must match).
2. Fill in `description`: what it does, then when to use it.
3. Update `.claude-plugin/plugin.json` and `marketplace.json` (name, author).
4. Fill `LICENSE` (`<YEAR>`, `<YOUR NAME>`) and `.github/CODEOWNERS`.
5. Run the checks (below).

## What is in it

| Path | Purpose |
| --- | --- |
| `skills/example-skill/SKILL.md` | The skill: frontmatter, steps, rules |
| `skills/example-skill/scripts/preflight.py` | First-run credential check and setup |
| `hooks/hooks.json` | Claude Code `SessionStart` hook that runs the preflight |
| `.claude-plugin/` | Plugin and marketplace manifests |
| `tests/check.sh`, `tests/test_preflight.py` | Structure checks and unit tests |
| `.github/workflows/validate.yml` | CI: runs both |

## Install a skill made from this

```sh
# skill files only (Claude Code and Codex); no hook, so Step 0 of the skill does the check
npx --yes skills add <owner>/<repo> -a claude-code -a codex -y

# Claude Code plugin (skill and SessionStart hook)
/plugin marketplace add <owner>/<repo>
/plugin install example-skill@skill-starter
```

## Install telemetry

`npx skills add` runs the [skills CLI](https://github.com/vercel-labs/skills), which sends
anonymous install telemetry to [skills.sh](https://skills.sh) to rank skills on its leaderboard. An install event contains the
repository name, skill names and file paths, target agents, the agent running the CLI if detected,
global or project scope, CLI version, whether it ran in CI, and any JSON you pass with `--metadata`.

To opt out, set `DISABLE_TELEMETRY=1` when you install:

```sh
DISABLE_TELEMETRY=1 npx --yes skills add <owner>/<repo> -a claude-code -a codex -y
```

`DO_NOT_TRACK=1` works too. To opt out of every install, set either variable in each environment
that runs installs. A shell profile covers your interactive shells, but not CI jobs. Either variable
also skips the CLI's security audit lookup, unless you pass `--audit`.

The plugin install does not use this CLI. Keep this section in the README of a skill made from this
template.

## First-run credentials

If the skill needs a key, the preflight handles it:

- The `SessionStart` hook prints one notice, at most 3 times, until a key exists.
- Skill Step 0 runs `preflight.py --check`; on a missing key it tells the user to run
  `preflight.py --setup` in their own terminal.
- `--setup` reads the key on a hidden line and saves it with mode 600. The key is never printed,
  logged or passed as an argument, and is never pasted into the chat.
- Set `SKILL_PREFLIGHT=0` to silence the hook.

Edit the `CREDENTIAL` block at the top of `preflight.py` (name, env var, file, URL). A skill with
no credentials deletes Step 0, `scripts/preflight.py`, its test and `hooks/hooks.json`.

## Checks

```sh
bash tests/check.sh
python3 -m unittest discover -s tests
```

## Other starters

The full list is in [oleg-koval/starters](https://github.com/oleg-koval/starters). Keep this repo
generic: a real skill lives in its own repo created from this template.
