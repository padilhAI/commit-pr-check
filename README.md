# commit-pr-check

Keep a git history that explains itself. One Python file, no dependencies, that checks:

- **Commit messages:** `type(scope): Summary` title (72 characters max, no period), a blank line, and a body that says *why*. Merges, reverts and fixup commits are skipped; trailer lines like `Co-Authored-By:` don't count as a body.
- **Pull request descriptions:** `## Why`, `## What changed` and `## Verification` sections, none left empty, and at least one number in Verification (the command you ran and its result, a time, a frame).

Every error says how to fix it, so a coding agent can read the failure and correct its own commit.

## Why

When agents write most of the commits, the history becomes the context the next agent reads. "misc changes" or "fix" is useless there; a title with a type and a body with the reason is not. A rule written in a README gets ignored; a check that fails the build does not.

## Use it in CI (GitHub Action)

```yaml
# .github/workflows/commits.yml
on: pull_request
jobs:
  commits:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0          # the action reads every commit of the PR
      - uses: padilhAI/commit-pr-check@v1
        # with:
        #   check-pr-body: 'false'   # commit messages only
```

Copy [`.github/pull_request_template.md`](.github/pull_request_template.md) into your repository so new PRs start with the three sections.

## Use it locally (commit-msg hook)

```bash
mkdir -p scripts .githooks
curl -fsSL -o scripts/check_commit_message.py https://raw.githubusercontent.com/padilhAI/commit-pr-check/main/scripts/check_commit_message.py
curl -fsSL -o .githooks/commit-msg https://raw.githubusercontent.com/padilhAI/commit-pr-check/main/.githooks/commit-msg
chmod +x .githooks/commit-msg
git config core.hooksPath .githooks      # once per clone
```

A bad commit is now refused before it exists:

```
$ git commit -m "misc changes"
Commit message does not follow the format:
  - the title must start with "type(scope): " or "type: ". Types: feat, fix, refactor, perf, test, docs, chore, ci, build, deps, revert, style. Got: "misc changes".
  - missing body: one or two lines saying WHY it changed (the diff already shows what).
```

Also: `python3 scripts/check_commit_message.py --range main..HEAD` checks a branch before you push.

## Tests

```bash
python3 -m unittest -v      # 13 tests, including a real git repository where the hook blocks and allows
```

Extracted from [padcut-core](https://github.com/padilhAI/padcut-core), where it runs on every pull request.

## License

MIT
