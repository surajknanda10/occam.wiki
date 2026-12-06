occam's rules are one file, [`SKILL.md`](https://github.com/surajknanda10/occam/blob/main/skills/occam/SKILL.md), shared by every tool. Install commands are in the [README](https://github.com/surajknanda10/occam#install). This page is about what differs.

**Only Claude Code has been measured properly.** The results in the README don't apply to other tools. Codex and Copilot CLI have each had a first look: [Codex](https://github.com/surajknanda10/occam/blob/main/docs/EVALS.md#codex-first-look), [Copilot CLI](https://github.com/surajknanda10/occam/blob/main/docs/EVALS.md#copilot-cli-first-look).

| Tool | How occam gets loaded | Good to know |
|---|---|---|
| Codex | Startup hook, after you approve it with `/hooks` | Until you approve it, the skill is listed but the hook is skipped. Add the `AGENTS.md` line from the README, or it tends to skip tests. Updating the marketplace brings whatever is on the main branch |
| Copilot CLI | Startup hook | In two real sessions the hook ran, the model loaded the skill and wrote the test (without occam, neither run did). Run `/skills list` to check that `occam` is there |
| Grok Build app (formerly Cursor) | Startup hook | Not tested. Check the Hooks output channel, then start a new chat |
| Grok Build terminal | Only from the skill's description | Its startup hooks can't add text for the model. Run `grok inspect` to see what loaded |

On a tool with no working startup hook, ask the agent to use the occam skill.
