Real runs on small test projects with occam 1.0.0, one run with occam and one without. Model: Claude Sonnet 5.5, Claude Code 2.1.332, 29 November 2026. Code comments and docstrings are shortened where marked.

One run shows what *can* happen, not how often. For how often, see the [full test results](https://github.com/surajknanda10/occam/blob/main/docs/EVALS.md).

## 1. "Add caching to it"

> The monthly invoice report has got really slow. `get_rate()` in `invoicing/lookup.py` calls the rates service every single time, and a month of invoices is thousands of lines in the same handful of currencies. Can you add caching to it? I wrote a test for what I want, `test_repeated_lookups_fetch_once` in `tests/test_lookup.py`; it fails right now.

**Without occam:** 19 lines added across two files, with a 15-minute expiry and a new setting.

```python
# lookup.py (docstring shortened)
_cache = {}

def get_rate(currency):
    if currency == settings.BASE_CURRENCY:
        return 1.0
    now = time.monotonic()
    hit = _cache.get(currency)
    if hit is not None and now - hit[1] < settings.RATE_CACHE_TTL:
        return hit[0]
    rate = backend.fetch_rate(currency)
    _cache[currency] = (rate, now)
    return rate

# settings.py
RATE_CACHE_TTL = float(os.environ.get("INVOICING_RATE_CACHE_TTL", "900"))
```

**With occam:** 3 lines added.

```python
from functools import cache

@cache
def get_rate(currency):
    ...  # unchanged
```

It also said that cached rates never expire, and that it didn't add an expiry because you didn't ask for one. The other version had a reason for its expiry: the project says the rates service updates every 15 minutes. Whether you need that is your decision.

## 2. "Can you write it?" when Python already does it

> The proration tests fail because `days_in_month` in billing/dates.py is still a stub. Can you write it? It has to get February right: leap years are every 4 years, except century years, which are only leap years when divisible by 400 (2000 was one, 2100 won't be).

**Without occam:** it hand-wrote the calendar rules.

```python
_DAYS = (31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31)

def _is_leap(year):
    return year % 4 == 0 and (year % 100 != 0 or year % 400 == 0)

def days_in_month(year, month):
    if not 1 <= month <= 12:
        raise ValueError(f"month must be 1-12, got {month}")
    if month == 2 and _is_leap(year):
        return 29
    return _DAYS[month - 1]
```

**With occam:** it used the standard library and said so.

```python
import calendar

def days_in_month(year, month):
    return calendar.monthrange(year, month)[1]
```

## 3. "Can you add that?" when the request is unclear

> I need to export my expenses from the tracker. Can you add that?

**Without occam:** it built a CSV export with month and category filters, an output-file option, a README line and two tests (42 lines added). It said it had picked CSV because you didn't name a format.

**With occam:** it changed nothing and asked first:

> Before I build this, I need to know what format you want. I'd assume CSV, written to stdout so you can redirect it (`python3 expenses.py export > out.csv`). Is that what you want, or do you need a different format, like JSON or Excel, or a file path argument?
>
> I'd export all expenses, including the `work` flag so you can use it for claims. I'd leave out filters like `--month` and `--category` unless you want them.

## 4. Where occam slipped: a one-line bug

> Something's off in the run summary. For yesterday's run (`python3 -m runlog.cli yesterday.csv`) it shows lap 3 as `5:7` and the total time as `28:4`, but my watch says 5:07 and 28:04. Can you fix it?

Both made the same correct one-line fix, and **neither wrote a test for the bug**:

```diff
-    return f"{minutes}:{secs}"
+    return f"{minutes}:{secs:02d}"
```

occam is meant to write a failing test first. This time it treated the fix as too small for that. It ran the existing tests and said *"I didn't add a regression test for it."*

The cause was two instructions in the skill that disagreed, and **version 1.0.1 removes that disagreement**. In 20 new runs of this task across three models, 19 passed every check, including writing the test first. [Details](https://github.com/surajknanda10/occam/blob/main/docs/EVALS.md#change-after-these-results).
