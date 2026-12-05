## Check the install first

In your terminal:

```bash
claude plugin list
```

You should see `occam@surajknanda` with `Status: ✔ enabled`. To see what the plugin contains:

```bash
claude plugin details occam@surajknanda
```

It should list one skill (`occam`) and one hook (`SessionStart`).

## I installed it, but nothing changed

If you installed it while Claude Code was open, run `/reload-plugins` in that session, or start a new one. You can also run `/plugin` and check the **Errors** tab.

## Claude doesn't use the skill

1. Check that the plugin is **enabled**, not just installed.
2. Ask Claude **"What skills are available?"** and look for `occam`.
3. If you copied the skill folder instead of installing the plugin, there's no startup hook. [Install the plugin](https://github.com/surajknanda10/occam#install), or ask Claude to use the occam skill.

## Adding the marketplace fails to clone

For a GitHub address, Claude Code uses SSH if your SSH key for GitHub looks set up, and HTTPS otherwise. If SSH is causing the problem, tell Claude Code to use HTTPS:

```bash
CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1 claude plugin marketplace add surajknanda10/occam
```

## "Plugin "occam" not found in marketplace "occam""

The name after `@` is the marketplace, which is **`surajknanda`**. Install it as `occam@surajknanda`.

## I'm on Windows

The startup hook runs with `bash`. We have only tested occam on macOS.

## Something else

[Open an issue](https://github.com/surajknanda10/occam/issues) with your Claude Code version (`claude --version`), what you asked, and what happened.
