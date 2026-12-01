# Task checker

Checks your tasks the way the examples on the site show them: it runs the same
commands in a temporary copy of each folder (your files are never changed) and
compares the output, character for character.

## Run it on your machine

From the root of the repository:

```bash
python3 checker/check.py                # every folder
python3 checker/check.py hello_world    # one folder
python3 checker/check.py -v hello_world # show the full expected and actual output
```

| Result | Means |
|---|---|
| `OK` | the output matches the example |
| `FAIL` | it doesn't: the first differences are shown, `-` expected, `+` yours, `·` a space |
| `-` | not started: the task's files don't exist yet |
| `manual` | needs Docker, PostgreSQL, live data or a prepared program: compare with the site yourself |

A failing task you've started makes the command end with exit status 1.

## On GitHub

`.github/workflows/check.yml` runs the checker on every push. Open the **Actions**
tab of the repository: a green tick means every task you've started passes, a red
cross means one fails (click it to see which and why). The run's summary page has a
table per folder.

The checker never changes your files and never shows solutions: only the expected
output, which is already on the site.
