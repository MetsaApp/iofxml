# iofxml

## Local validation

`.github/workflows/ci.yml` runs the checks on every pull request on GitHub-hosted runners, and `ci-ok` is the one check to wait for. Run `scripts/check.sh` before you push; it runs every check CI runs, so there is no `--full` mode. The rules for a change are in CONTRIBUTING.md.

The pre-push hook (`.githooks/pre-push`) runs `scripts/check.sh`. Claude Code sessions enable it through the SessionStart hook in `.claude/settings.json`; humans enable it once per clone with `git config core.hooksPath .githooks`. `git push --no-verify` skips it.
