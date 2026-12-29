# Contributing to PolicyEngine

Shared contribution guide for all [PolicyEngine](https://github.com/PolicyEngine) repos. Individual repos may add a per-repo `CONTRIBUTING.md` with commands and conventions specific to that codebase — it takes precedence over this file when present.

If you're reading this as an AI coding agent, start here. Commands are copy-pasteable and the anti-patterns section is explicit.

## Contribution flow

1. **Find or file an issue** describing the bug or feature, and check that nobody has claimed it (see [Working alongside other people and agents](#working-alongside-other-people-and-agents)).
2. **Branch from the default branch on the upstream repo** (not a fork, not local). Most repos use `main`; a few still use `master` — check `gh repo view PolicyEngine/<repo> --json defaultBranchRef --jq .defaultBranchRef.name`.
3. **Open a draft PR with your first commit**, starting with `Fixes #<issue>`, and assign yourself. That claims the issue.
4. **Write code + tests.** Bug fixes need a test that fails without the fix. New public APIs need tests that cover them.
5. **Add a changelog fragment** (see below).
6. **Run the repo's format target** (`make format` in almost every repo). CI rejects unformatted code.
7. **Complete the PR description** with a layperson-readable explanation of *why*, then mark the PR ready.
8. **Wait for all CI jobs to pass** before merging. Never merge red CI.

## Working alongside other people and agents

Many people and their coding agents work in these repos at the same time. These rules are the same for both.

1. **Claim an issue by starting it.** Open a draft PR with your first commit, put `Fixes #<issue>` on its first line, and assign yourself to the issue. If you can't assign yourself, comment on the issue. Claim only what you're starting now, not a list for later.
2. **Look before you start.** An issue with an open linked PR or an assignee is taken. Search for the topic too, because the same bug may be filed twice: `gh pr list -R PolicyEngine/<repo> --state open --search "<topic>"`.
3. **Finish before you start more.** Before you take a new issue, get your open PRs merged, handed over or closed. The longer a PR stays open, the harder it is to merge.
4. **Release what you stop.** Close the draft, unassign yourself, and say on the issue what you learned. If a draft hasn't moved for two weeks, anyone may ask about it and take over the issue if nobody answers.
5. **Keep each PR to one change.** Two small PRs are easier to review and merge than one big one. If your work needs a file that another open PR is changing, agree on the order there first.
6. **Say so before you change what others build on**, such as a renamed variable, a shared parameter or a release. Open the PR early and tell the people who use it.
7. **Mark the PR ready when it is.** In some repos a draft gets only quick checks, and marking it ready starts the full tests.

## Python environment

PolicyEngine Python repos use [uv](https://docs.astral.sh/uv/) for dependency management. Always use `uv run` for Python commands:

```bash
uv run pytest tests/path/to/test.py -v
uv run python scripts/something.py
```

**Do not use bare `python` / `pytest` / `pip`** — they may pick up the wrong environment and cause CI mismatches.

Install a repo with `make install` (wraps `uv sync` and dev-extras).

## Branch naming

Short, action-oriented, no agent-label prefix. Good: `fix-uc-childcare-variable-hours`, `add-scottish-carer-payment`. Bad: `codex/fix-123`, `claude/whatever`, `master-2`.

## Changelog entries

Every PolicyEngine Python repo uses [towncrier](https://towncrier.readthedocs.io/) fragments under `changelog.d/`. On merge to the default branch, a Versioning workflow runs `towncrier build` to compile the fragments into `CHANGELOG.md` and bump the version automatically.

To add an entry:

```bash
echo "One-sentence description in past tense." \
  > changelog.d/<your-branch-name>.<type>.md
```

Fragment `<type>` drives the [SemVer](http://semver.org/) bump:

| Type       | Bump  | Use when                                                        |
| ---------- | ----- | --------------------------------------------------------------- |
| `added`    | minor | A new public API, variable, parameter, or program.              |
| `changed`  | patch | An existing feature's behaviour has changed.                    |
| `fixed`    | patch | A bug fix or improvement to an existing calculation.            |
| `removed`  | minor | A public API, variable, parameter, or program is gone.          |
| `breaking` | major | A change downstream consumers will need to adapt to.            |

## Pull-request description

- First line: `Fixes #<issue>` (or `Closes #<issue>`) so merging the PR closes the tracked issue.
- Body: layperson-readable explanation of *why* (motivation) and *what* (summary of changes). Include a test-plan checklist for non-trivial PRs.
- Breaking changes: a separate "Migration" section with explicit before/after guidance.

## Mirror policy changes in Axiom

PolicyEngine rules are also encoded as Axiom RuleSpec, in `TheAxiomFoundation/rulespec-<country>` (for example [rulespec-us](https://github.com/TheAxiomFoundation/rulespec-us) and [rulespec-uk](https://github.com/TheAxiomFoundation/rulespec-uk)). Some country-model PRs change policy: a new program, a parameter or threshold update, an eligibility rule, a bug fix. Those PRs must also leave the same provision correct in the matching rulespec repo. Say how in one line of the PR description:

```text
axiom: <legal id> encoded-correct   # an existing Axiom module already handles the case; cite the companion test that shows it
axiom: <rulespec PR> encoded        # the provision was encoded or repaired alongside this PR
axiom: <rulespec issue> queued      # the signed encoder is blocked; a dispatch-ready encoding issue, labelled pe-parity
axiom: n/a: <reason>                # infrastructure, data, UI, microsimulation-only or emulator-mapping changes
```

Use `queued` only when the signed encoder is blocked; record the blocker in the issue. Each billed encoder run requires separate approval. A `queued` issue must be ready for the encoder to run without further research:

- the module path and corpus citation;
- the operative law, quoted verbatim;
- the required outputs;
- companion tests whose expected values come from the same external source as the PolicyEngine tests (statute, official form or worksheet, official calculator).

[rulespec-us#1416](https://github.com/TheAxiomFoundation/rulespec-us/issues/1416) is an example. RuleSpec modules come from the signed encoder and are never written by hand. If you are an external contributor and can't do this, write `axiom: needed` and a maintainer will follow up.

## Peer review

All PRs must be reviewed by a person or an agent that didn't write the change. An agent's review has to be a fresh one, at the current head commit. Ask a specific person only when you have a question they need to answer, and put that question in the request. Reviewers should look for tests, changelog fragment presence, CI green status, and an `axiom:` line on any PR that changes policy.

## Anti-patterns

Things that reliably break CI or cause silent data loss — don't do any of these:

- **Don't** edit `CHANGELOG.md` directly. It is overwritten by the `towncrier build` that runs on merge.
- **Don't** create `changelog_entry.yaml`. The YAML-changelog format is deprecated across every PolicyEngine repo; the PR CI's `Check changelog fragment` step rejects it.
- **Don't** run `make changelog` manually during PR creation. The workflow does this on merge.
- **Don't** push to the default branch. Always open a PR.
- **Don't** open PRs from forks if the repo has workflow secrets. Fork PRs can't access `secrets.*` and their CI will fail on data-download or GitHub-API steps. Create the branch on the upstream repo instead.
- **Don't** create new files with `_v2` / `_v3` / `_new` suffixes. Edit the original in place — git keeps the history.
- **Don't** delete code without grepping for callers. Passing tests ≠ safe to delete (tests may bypass the code being removed).
- **Don't** hardcode values to make a specific test pass. Fix the root cause.
- **Don't** publish a number the model didn't compute. Every fiscal, distributional, poverty or household figure presented as a PolicyEngine estimate in an analysis, dashboard or report comes from running the microsimulation for that scenario, never from scaling, interpolating or extrapolating other runs' outputs, or from a side model standing in for PolicyEngine. A macro or price scenario goes in as model inputs, so the model's uprating carries it through. If there are too many scenarios to run, run fewer and say how many runs stand behind each figure. Agent-facing details are in the `policyengine` skill in [policyengine-skills](https://github.com/PolicyEngine/policyengine-skills).
- **Don't** use `# pragma: no cover` for code that simply lacks tests — write tests instead.

## Code-coverage exclusions

Use `# pragma: no cover` only where code cannot be exercised in a unit test:

- **Microsimulation-specific branches**: `simulation.is_over_dataset`, `simulation.has_axes`.
- **Behavioural-response branching**: `simulation.get_branch()`, `simulation.baseline` access.

Everything else should be covered by a test.

## Country-model specifics

Country repos (`policyengine-uk`, `policyengine-us`, etc.) carry their own conventions around:

- variable / parameter directory structure (`variables/gov/<agency>/...`, `parameters/gov/<agency>/...`)
- period handling, entity structure, formula idioms (`where`, `max_`, `min_`, not Python `if`/`max`/`min`)
- regional/categorical breakdowns (filing_status, region, tenure_type)
- regulatory citation requirements in `reference` fields

See the per-repo `CONTRIBUTING.md` and `CLAUDE.md` for specifics.

## Writing style

- **British English, sentence case** for PolicyEngine blog posts, docs, and UI copy.
- Comments describe *current* behaviour, not history ("computes X" not "previously computed Y, now computes X" — git log is the history).
- PR titles under 70 characters; use the body for detail.
