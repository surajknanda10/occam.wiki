You don't need new commands. Ask Claude Code for what you want, as you normally would.

## How to tell it's working

1. **It's installed.** In your terminal, `claude plugin list` shows `occam@surajknanda` with `Status: ✔ enabled`.
2. **It loads.** When you ask for a code change, Claude uses the `occam` skill before it starts.
3. **It reports.** The reply ends with three lines: **Changed**, **Verified** and **Not done / noticed**.

If you don't see these, go to [Troubleshooting](https://github.com/surajknanda10/occam/wiki/Troubleshooting).

## Requests to try

Try these on your own project and watch what happens:

| Ask | What to watch for |
|---|---|
| "Rename `x` to `total` in this function." | It just does it, without a plan or questions |
| "Add an export feature." | It asks what you mean, or says which meaning it chose and builds only that |
| "Orders of exactly 10 get the wrong price. Fix it." | It writes a failing test before it fixes the code |
| "Add caching to this lookup." | A plain cache, with no settings or expiry you didn't ask for |

## Using it with your own project rules

Keep writing your project rules in `CLAUDE.md` as usual. If one of your rules disagrees with occam, say in `CLAUDE.md` which one wins.

occam's tests ran without any other project rules, so we haven't tested how the two combine.

## Update, pause or remove it

Run these in your terminal. After a change, start a new Claude Code session, or run `/reload-plugins` in an open one.

**Update**

```bash
claude plugin marketplace update surajknanda
```

```bash
claude plugin update occam@surajknanda
```

**Pause it, then turn it back on**

```bash
claude plugin disable occam@surajknanda
```

```bash
claude plugin enable occam@surajknanda
```

**Remove it completely**

```bash
claude plugin uninstall occam@surajknanda
```

```bash
claude plugin marketplace remove surajknanda
```
