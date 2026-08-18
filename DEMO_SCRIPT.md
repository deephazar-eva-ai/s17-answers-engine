# Demo script (~4-5 min)

Record with both servers already running locally (`glc_v5` on :8111, `S17Code` on branch `feat/answers-engine` on :8113). Unlisted YouTube upload is fine.

## 1. Cold open (30s)
"This is S17 Answers — a Perplexity-style answer engine built on S17Code's live-graph agent. The point isn't the CSS, it's that you can watch the graph think. Here's what breaks a normal demo: it only ever shows the happy path. I'm going to show you a real one and a real refusal."

## 2. Happy path (90s)
- Open `/answers`, click ⚙, paste the control token.
- Type or click the "Rust vs Go" chip. Hit Ask.
- Narrate as it streams: "Watch the left panel — that's not a progress bar, that's the actual graph. Each row is a node the planner just added." Point out a step going from the running (blue, pulsing) to green with its one-line result (`3 results found`).
- When the answer lands: point at the Sources list. "These aren't guessed — they're pulled from the exact same `hits[].url` fields the runtime's own answer worker cites from."
- Click "view raw graph snapshot" briefly — "and if you don't trust the pretty version, here's the graph itself."

## 3. The failure path — the important part (90s)
- Click the "⚠ try a query about something that doesn't exist" chip (the fictional 2031 film). Hit Ask.
- Narrate while it runs: "It's going to find some search results — that title is close enough to real film titles that DuckDuckGo returns something."
- When it lands: "Look at the badge — amber, not green. It found three sources, read them, and explicitly said none of them support this. That refusal is coming straight from the harness's own `answer_with_evidence` worker, not something I added in the UI — I just made sure the UI doesn't paint it green by mistake."

## 4. The plumbing, 20 seconds, only if there's time
"One real backend change made this possible: the existing `/runs` endpoint blocks until the whole graph finishes, so there's no run_id to watch anything live with. I added `/runs/async` — same authorized run, launched as a background task, returns immediately. Everything else is the harness's own SSE stream."

## 5. Bug fix #1 — S17Code (60s)
- Terminal, `S17Code` repo, `git checkout fix/protected-paths-env-example`.
- `git diff main -- .env.example` — show the before/after pattern list.
- One sentence: "The README tells you to `cp .env.example .env`. Do exactly that, and the guard that's supposed to stop an agent from editing its own tests silently stops protecting nested test directories. Followed the docs exactly, got a weaker guard."
- Run: `uv run pytest tests/test_coding_surface.py::test_the_shipped_env_example_protects_the_judge_too -v` — show it passing. Optionally `git stash` the fix and re-run to show it fail live, then `git stash pop`.

## 6. Bug fix #2 — glc_v5 (60s)
- Terminal, `glc_v5` repo, `git checkout fix/case-sensitive-email-pairing`.
- `git diff main -- glc/security/pairing.py` — show the `_normalize_id` addition.
- One sentence: "Pair your email as `Owner@Gmail.com`. A real email later arrives as `owner@gmail.com` — completely normal, mail clients aren't consistent about this — and the pairing store doesn't recognize you anymore. You get treated as a stranger in your own inbox."
- Run: `uv run pytest tests/test_pairing.py -v` — show it passing (stash/unstash to show the before-state failing, same as above, if time allows).

## 7. Close (15s)
"Everything here — code, tests, commit messages — was written by Claude Code from a product brief and live testing feedback, not typed by hand. Links to both PRs and the full writeup are in the description."
