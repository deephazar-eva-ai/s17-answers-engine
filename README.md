# S17 Answers

A Perplexity-shaped answer engine built on [S17Code](https://github.com/deephazar-eva-ai/S17Code)'s live-graph agent runtime — ask a question, watch the graph search and read in real time, get prose grounded in clickable sources, and watch it honestly refuse to answer when the evidence doesn't support the question.

This is the Session 17 assignment submission: a product built on the harness (Part 1), plus one real bug found, fixed, and tested in each of the two repos the harness is made of (Part 2).

- **Demo video (unlisted):** `TODO — paste YouTube link here`
- **Product PR:** https://github.com/deephazar-eva-ai/S17Code/pull/new/feat/answers-engine
- **Bug PR — S17Code:** https://github.com/deephazar-eva-ai/S17Code/pull/new/fix/protected-paths-env-example
- **Bug PR — glc_v5:** https://github.com/deephazar-eva-ai/glc_v5/pull/new/fix/case-sensitive-email-pairing

---

## Part 1 — the product

`s17code/ui/client/answers.html`, served at `GET /answers`, on branch [`feat/answers-engine`](https://github.com/deephazar-eva-ai/S17Code/tree/feat/answers-engine).

**Why not just use the existing endpoints as documented:** `POST /v1/agent/runs` blocks until the entire graph finishes and only then returns a `run_id` — by the time you have an id to watch, the run is already over. There's no way to build something that shows nodes appearing live against that contract. The fix is one new endpoint, `POST /v1/agent/runs/async`, which starts the exact same authorised run as a background task and returns `run_id` immediately, so a client can hold it and watch `GET /v1/runs/{id}/events` (the harness's existing AG-UI SSE stream) while the graph is still executing. The existing blocking `/runs` endpoint is untouched — this is additive, not a replacement.

**What you actually see:**
- A search box. Ask a question.
- A live "reasoning" panel: each graph node appears the moment the planner adds it, turns green/amber/red as it resolves, with a one-line summary of what it actually did (`3 results found`, `2 page(s) read`, `no supporting evidence — refused to guess`).
- An answer panel that only renders once `answer_with_evidence` actually succeeds, with a numbered **Sources** list built the same way the runtime's own answer worker gathers evidence (`hits[].url`, `pages[].url`) — so the sources shown are provably what grounded the answer, not a UI-side guess.
- A collapsible raw graph snapshot (`GET /v1/runs/{id}/snapshot`), so nothing is hidden behind the pretty rendering.

**The failure path, on purpose:** the assignment brief said "show it failing, too." This product runs with an empty `allowed_side_effects` list — it can search and read, nothing else — and its most interesting failure mode isn't a crash, it's the harness being honest: ask it about something that doesn't exist (a fictional 2031 film, in the demo), and the search step comes back with tangentially related real results, but the `answer_with_evidence` step explicitly names what it found and states it doesn't support the claim, rather than fabricating an answer. The UI badges this amber, not green, so that honesty is visible rather than looking like a normal successful answer.

**Verified live** against a real local `S17Code` + `glc_v5` (see below): a genuine multi-node research run streaming end to end, and the honest-refusal path, both exercised with real search/LLM calls, not fixtures.

---

## Part 2 — two real bugs

Both follow the same shape: **fails before the fix, passes after**, with a test that proves it.

### S17Code: the shipped guard config protects less than it looks like it does

`s17code/coding/guard.py`'s `DEFAULT_PROTECTED` list refuses edits to nested test paths (`src/tests/foo.py`, `pkg/thing_test.py`, ...), not just a root `tests/` directory — that's the whole point of the guard: an agent given coding capabilities must never be able to edit the tests that grade it. But `S17_PROTECTED_PATHS`, when set, *replaces* `DEFAULT_PROTECTED` outright rather than adding to it (by design — an intentional, documented override mechanism). The value shipped in `.env.example` — the file the README's own `cp .env.example .env` setup step tells you to copy — only covers a root-level `tests/`. Follow the documented setup exactly, and the guard silently protects less than the code's own default, with nothing telling you so.

- **Branch:** [`fix/protected-paths-env-example`](https://github.com/deephazar-eva-ai/S17Code/tree/fix/protected-paths-env-example)
- **New test:** `test_the_shipped_env_example_protects_the_judge_too` in `tests/test_coding_surface.py` — reads the *real* `.env.example` file (not a hardcoded copy of its value), so it can never silently drift out of sync with the fix again.
- **Also fixed:** `tests/conftest.py`'s isolation fixture never cleared `S17_PROTECTED_PATHS`, and `s17code/main.py`'s `load_dotenv()` leaks the real `.env` value into the whole pytest process the first time any test imports the app — which was causing real, order-dependent flaky failures in the existing test suite. Now explicitly cleared per test.

```
# before the fix
$ uv run pytest tests/test_coding_surface.py::test_the_shipped_env_example_protects_the_judge_too
2 failed, 4 passed

# after the fix
$ uv run pytest tests/test_coding_surface.py::test_the_shipped_env_example_protects_the_judge_too
6 passed

# full suite, twice in a row (was flaky before the conftest.py fix)
$ uv run pytest -q
490 passed, 1 skipped
```

### glc_v5: a paired owner can be silently reclassified as untrusted by email case

`PairingStore.lookup()` does an exact SQL string match on `channel_user_id`. Neither the gmail adapter's `_extract_email()` nor the imap adapter's `_strip_display_name()` lowercase the address pulled off the `From:` header before calling `classify()`. RFC 5321 permits a case-sensitive local part in theory; no real provider — Gmail included — treats it that way in practice, and real mail clients/MTAs are not consistent about the case an address arrives in, even from the same person.

Concretely: pair as `Owner@Gmail.com`, then send a later message that happens to arrive as `owner@gmail.com` — `classify("gmail", "owner@gmail.com")` returns `"untrusted"` instead of `"owner_paired"`, and the policy engine's default-deny-for-untrusted refuses capabilities to the actual installation owner. No existing test exercised a mixed-case identity.

- **Branch:** [`fix/case-sensitive-email-pairing`](https://github.com/deephazar-eva-ai/glc_v5/tree/fix/case-sensitive-email-pairing)
- **Fix:** normalize (`strip().lower()`) once, in `PairingStore`, at every boundary a caller-supplied id crosses (`issue_code`, `lookup`, `revoke`, `force_pair_owner`) — a no-op for the numeric ids Telegram/Discord/WhatsApp use, the actual fix for email.
- **New tests** in `tests/test_pairing.py`: `test_owner_pairing_survives_a_different_case_on_a_later_message`, `test_pairing_code_flow_is_also_case_insensitive`, `test_revoke_is_case_insensitive_too`.

```
# before the fix
$ uv run pytest tests/test_pairing.py
3 failed, 8 passed

# after the fix
$ uv run pytest tests/test_pairing.py
11 passed

# full suite
$ uv run pytest -q
463 passed, 8 skipped
```

---

## Running it yourself

```bash
git clone https://github.com/deephazar-eva-ai/glc_v5.git   && cd glc_v5   && git checkout fix/case-sensitive-email-pairing && uv sync && cp .env.example .env
# fill in a Gemini key (or your configured provider) in glc_v5/.env, then:
uv run glc serve            # http://127.0.0.1:8111

git clone https://github.com/deephazar-eva-ai/S17Code.git  && cd S17Code  && git checkout feat/answers-engine  && uv sync && cp .env.example .env
# GLC_BASE_URL should point at http://127.0.0.1:8111; set S17_CONTROL_TOKEN to anything
uv run s17code serve        # http://127.0.0.1:8113
```

Then open `http://127.0.0.1:8113/answers`, click ⚙ to paste your `S17_CONTROL_TOKEN`, and ask something. To see the S17Code guard fix's test, `git checkout fix/protected-paths-env-example` instead of `feat/answers-engine` and run `uv run pytest`.

---

## Who wrote what

I (deep.hazar) wrote the assignment brief, picked the product direction (Perplexity-style answer engine over the three other options offered), reviewed and approved every consequential step along the way — restarting servers, editing `.env`, pushing branches, creating this repo — and made the calls a tool can't make for you: what to build, whether something was worth shipping, when to stop digging.

Claude (Sonnet 5, via Claude Code) wrote every line of code in this submission: the `/v1/agent/runs/async` endpoint and `/answers` route in S17Code, the `answers.html` frontend, both bug investigations (including finding the glc_v5 bug independently via a targeted code-review pass, not from a hint), both fixes, all six new/changed tests, every commit message, and this README. I did not hand-type any of it. Where the assignment says "a prompt that contained the answer is you writing the code" — my prompts set direction and I made the decisions above, but the code itself, including the specific fixes and tests, came from the agent working through the actual codebases, not from me supplying the answer in the prompt.

One thing worth being honest about, because it happened in this same session: while investigating the S17Code bug's root cause, the agent ran a `grep` over `glc_v5/.env` that printed a live API key into its own transcript by mistake. It flagged this to me immediately and unprompted, I rotated the key, and the run continued. Leaving that in here because the assignment asked for plain accounting, not a curated one.
