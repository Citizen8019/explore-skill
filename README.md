# explore

A skill for AI agents that checks a big decision before you commit to it: a design, a build, a purchase, or any
"what is the best way to do this?" question, in software or in the physical world.

## What it prevents

- **Stopping at the first answer.** The agent writes down its own answer first, then looks for what would overturn it.
- **Missing what you already have.** It reads the release notes, manuals and datasheets of the tools and devices
  involved before it suggests something new.
- **Second opinions that echo the first.** In a full round every designer gets the same facts, without the agent's own
  diagnosis or preference.

## Two depths

| | When | What you get |
|---|---|---|
| **Default** (Steps 1 and 2) | A choice that is costly or hard to reverse, or you type the command | The agent's first answer, a check against primary sources, and what changed. Ends with "Stopped after Step 2." |
| **Full round** (Steps 3 to 5) | A foundational choice, a new project phase, or you ask for a full round | Up to three independent plans, marked Pass, Fail or Unknown on the evidence, then a revised plan |

A full round costs several research-length agent runs. The skill tells the agent to show you the exact text and wait for
your OK before anything goes to another vendor's model, and to buy and change nothing itself. These are instructions to
an agent, not a technical lock.

## Install

**Claude Code, as a plugin.** Type these in a session:

```text
/plugin marketplace add Citizen8019/explore-skill
/plugin install explore-skill@Citizen8019
```

**By hand.** Copy the folder `skills/explore/` from this repository to the place your agent reads:

| Agent | Copy it to | Run it with |
|---|---|---|
| Claude Code | `~/.claude/skills/explore/`, or `.claude/skills/explore/` in one project | `/explore` |
| Codex | `~/.agents/skills/explore/` | `$explore` |
| GitHub Copilot | `~/.copilot/skills/explore/` or `~/.agents/skills/explore/` | Ask for the explore skill |

**With a skill installer.** Either of these, if you already use the tool:

```text
npx skills add Citizen8019/explore-skill
gh skill install Citizen8019/explore-skill explore
```

`npx skills` needs Node.js 22.20 or later and sends anonymous usage data unless you set `DISABLE_TELEMETRY=1`.

**What was tested,** with Claude Code 2.1.358 on Windows, in December 2026, before this repository was published:

- **How the skill behaves:** test questions were run against a local clone, loaded with `--plugin-dir`.
- **Copying by hand:** with the folder copied into one project, `/explore` loaded.
- **Plugin packaging:** `claude plugin validate --strict` passed. With a local folder added as the marketplace, the
  plugin installed and was listed as enabled.

Not run at that point: Step 4's blind judge, the skill from a marketplace-installed copy, and the two `/plugin` commands
above against GitHub. The Codex, Copilot, `npx skills` and `gh skill` lines come from their official documentation
(December 2026) and were not run.

## Use

With the plugin, the command is `/explore-skill:explore`:

```text
/explore-skill:explore We need to add search to our documentation site. Should we host a search engine ourselves?
```

You can also just ask. In Claude Code the skill is written to start by itself on a consequential question and to stay
out of routine ones. Codex CLI 0.176.0 and later does not show skill descriptions to the model by default, so name the
skill there. For the longer version, ask for "a full round".

## License

[MIT](LICENSE)
