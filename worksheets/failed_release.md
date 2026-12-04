# Lab 9 homework — simulate a failed release

1. Create a branch `test/failed-release`.
2. Break something on purpose (choose one):
   - change an expected value in a test so it fails, or
   - put a wrong type in `.env.example` and a test that loads it, or
   - **add a ruff error (an unused import)** — added `import os` in `tests/test_ui.py` (commit `b926729`).
3. Open a pull request ([PR #106](https://github.com/25127029-DBDANH/assistant-core-lab-team07/pull/106)). Watch GitHub Actions.

| Question | Your answer |
|---|---|
| **Which job failed? At which step?** | Job **`test`** failed at step **`Lint`** (`ruff check .`). |
| **Paste the key error line from the log** | `tests/test_ui.py:1:8: F401 [*] \`os\` imported but unused` (`Found 1 error. ... ##[error]Process completed with exit code 1.`) |
| **Did the `docker` job run? Why / why not?** | **No — `docker` was skipped.** In `.github/workflows/ci.yml`, the `docker` job declares `needs: test`, so GitHub Actions only runs `docker` after `test` succeeds. When `test` fails at `Lint`, `docker` is automatically skipped to save CI time and avoid building an image from broken code. |
| **Could this change be merged with branch protection on?** | **No.** With Branch Protection / Rulesets on `main` requiring status checks (`test` and `docker`) to pass, GitHub blocks the Merge button until all required checks are green. |
| **How did you fix it (commit link)?** | Removed the unused `import os` in `tests/test_ui.py` in commit [`a0db069`](https://github.com/25127029-DBDANH/assistant-core-lab-team07/commit/a0db0691a534ddf95590010f28110c71b7f3c0c8), turning both `test` (39s) and `docker` (1m36s) green. |

---

## Screenshots: Red Run vs. Green Run

### 1. Red Run (CI blocked broken commit `b926729` — Run [#47380164962](https://github.com/25127029-DBDANH/assistant-core-lab-team07/actions/runs/47380164962))
![Red Run](../docs/lab9/screenshots/failed_release_red.png)

### 2. Green Run (After fix commit `a0db069` — Run [#47380602727](https://github.com/25127029-DBDANH/assistant-core-lab-team07/actions/runs/47380602727))
![Green Run](../docs/lab9/screenshots/failed_release_green.png)
