# Counting ovnfs checkout edits

The source revision for the comparison is [Tern 67f5e369](https://github.com/stencil-hq/tern/commit/67f5e36973d72de5fd5e83283f3e50d53de649e0). The code change is on [fix/ovnfs-batched-counts](https://github.com/geng628/tern/tree/fix/ovnfs-batched-counts).

## Reproduce the visual difference

On Linux with ovnfs 0.13.2 mounted via FUSE, open 17 checkouts of a clean Git repository. Modify two tracked files under `docs-update` and one under `search-fix`. Leave the other 15 checkouts clean. Check each directory with `git status --porcelain`. Open the source repository's Git graph and Files → Changes, then wait for background counts.

Both builds use the same repository, mounts, viewport and theme. [Before](before-desktop.png) and [after](after-desktop.png) show the graph and Changes together. Selecting the second checkout [opens its actual diff](checkout-review.png). The phone captures use Tern's headless phone layout on Linux.

## Measurements

The CSV files use milliseconds. Empty timings mean the expected edits never appeared. Each run starts a fresh worker or checkout reader. There is no disk snapshot cache for the worker. OS caches can be warm. The timing harness adds counters to the optimized test build outside the PR diff. Four logical CPUs were used on Linux x86-64 with Git 2.43.0 and ovnfs 0.13.2. The test repository had 64 small tracked files.

- `main` is the original 16-checkout cutoff.
- `priority-only` is an intermediate local prototype with background batches and strict priority. It is included to isolate the scheduling and timestamp fixes.
- `fix` is the implementation in the PR.

[Worker runs](worker.csv) and [checkout probes](counts.csv) use 1, 16, 17, 32 and 100 real mounts. There is one edit in the single-mount case and one edited file in each of two checkouts otherwise. Ten measured rounds follow one warm-up round at each size. Variant order rotates.

- Worker timing starts when submitting `Job::Open`. The preview is provisional. The first snapshot is the first non-provisional result. All edits visible means the worker has reported every changed checkout. Idle refresh is the median of three subsequent `Job::Refresh` requests. These measure the Git worker and exclude rendering.
- The independent probe measures the checkout reader and counter. The queue can finish later than the worker first displays all edited rows. A single edit adds a second changed file to one checkout. Idle probe calls cover five consecutive polls.
- [All 100 edited](all-edited.csv) uses another ten rounds with one changed file per mount. A snapshot of one checkout cleared its ovnfs dirty hint while Git still reported the edit. Git independently confirmed all 100 changes.

[Scheduling and fallback stress](stress.csv) uses real temporary Git repositories with scripted ovnfs replies to control event ordering and omit timestamps. Each row records two separate checks. One forces 100 successive recounts of a single mount while other mounts need their first count. The other measures ten rapid polls after the first read when `touched` is absent. The fallback check allows the five-second interval to expire and verifies that an otherwise unannounced edit appears. The second run repeated these checks during the build, so compare call counts for the most reliable comparison.
