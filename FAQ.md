## Does "minimum" mean it does less of what I ask?

No. It means less code for each thing you ask for. If it can't finish a part, it should say so on the **Not done / noticed** line instead of leaving a stub.

## What does it cost?

These are averages over our test tasks: 12 small Python tasks, 3 runs each, compared with no plugin.

| Model | Cost per task | Time per task | Steps per task |
|---|:---:|:---:|:---:|
| Claude Sonnet 5.5 | 12% more | about the same (1% less) | 23% more |
| Claude Haiku 5.5 | 19% more | 5% more | 24% more |
| Claude Opus 5.5 | 7% more | about the same (1% more) | 31% more |

Costs are list-price estimates from the test tool. A "step" is one turn the agent takes.

**Tiny tasks pay the most.** For a one-line rename, occam took noticeably longer:

| Model | Without occam | With occam |
|---|:---:|:---:|
| Claude Sonnet 5.5 | 11 seconds | 16 seconds |
| Claude Haiku 5.5 | 12 seconds | 14 seconds |
| Claude Opus 5.5 | 17 seconds | 30 seconds |

## How much context does it use?

Claude Code's own estimate is about **60 tokens** in every session and about **1,400 tokens** each time the skill loads. The startup hook also adds one short sentence to each session.

## Will it keep asking me questions?

It's meant to ask only when your request could mean different things in a way that changes what gets built. A small, clear change should just get done.

## Does it work without the startup hook?

It works less well. Copied in as a plain skill, it loads only when Claude decides to use it. In our Sonnet test that was half the time. The [test results](https://github.com/surajknanda10/occam/blob/main/docs/EVALS.md#without-the-hook-plain-skill-install) have the details.

## Does it work with other agents or languages?

We have only measured it with Claude Code, on Python tasks. See [Other tools](https://github.com/surajknanda10/occam/wiki/Other-tools) for what works where. The rules aren't tied to one language, but we haven't measured them on others.

## Can I skip reviewing the code now?

No. Review it as you normally would. occam made fewer mistakes in our tests, but it didn't reach zero.
