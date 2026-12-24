# Changelog

What changed in each release of cds-guard, newest first. Add your change under "Unreleased" in
the same pull request. To release, raise the version and rename "Unreleased" to that version and
the date.

## 0.2.0 - 2026-12-24

### Upgrading from 0.1

This release computes some fingerprints differently, so `check` can fail until you lock again.
Pipelines set up with 0.1 pick up 0.2.0 by themselves on the day it is released, unless the project
has its own copy of cds-guard installed. To upgrade later, set the version in the pipeline to
`0.1.1`.

1. Run `npx @cbs-consulting/cds-guard check` with your installed 0.1 version, on main. It must pass:
   the new lock files accept whatever is in the project now.
2. Install 0.2.0: `npm install --save-dev @cbs-consulting/cds-guard@0.2.0`.
3. Update the pipeline. On GitHub, use `cbs-consulting/cds-guard@v0.2.0`. On GitLab, change the tag
   in the include address. On Azure DevOps and Bitbucket, copy the new template.
4. Run `npx @cbs-consulting/cds-guard lock`, then
   `npx @cbs-consulting/cds-guard codeowners --write` with your `--platform`. On Azure DevOps, also
   run the script it writes.
5. Merge all of it in one pull request. `lock` leaves the lock files of unaffected rules as they are,
   so only the approvers of the affected rules are asked. Pull requests that are open at that time
   need main merged into them.

### Changes

- The GitHub Action runs the cds-guard version of its own tag, and the CI templates install the
  exact version they name, outside the project. Before, they ran the newest 0.x version, or
  whatever copy the project had installed. `version` in the action is now empty by default.
- The README recommends an exact version, `cbs-consulting/cds-guard@v0.2.0`. Tags are only created
  once their version is on npm.
- The README describes where the platforms differ: how many of a rule's approvers must agree, what
  happens to approvals after new commits, and how to keep pull requests up to date. It no longer
  says that Bitbucket can require approval from code owners, because Bitbucket has no such check.
- The Azure Pipelines template uses `bash` steps instead of `script`, which failed on Windows
  agents.
- All commands in the docs use the full package name, `npx @cbs-consulting/cds-guard`.
- New agent skill for AI coding agents such as Claude Code. `cds-guard skill --write` puts it in
  `.claude/skills/cds-guard/SKILL.md` (or another folder). It tells the agent how to set up the
  guard, to check whether a file is protected before editing it, to run `check` afterwards, and to
  lock only changes the user asked for.
- The repository is now an agent plugin (`plugin.json` and `.claude-plugin/plugin.json`), so the
  skill installs from the cbs Agentic Marketplace with `/plugin install cds-guard@cbs-consulting`
  in Claude Code, and the same way in GitHub Copilot CLI and Codex.
- New `examples/` folder with a complete configuration for GitHub, GitLab, Bitbucket Cloud and
  Azure DevOps. Each one shows other kinds of rules and how the platform names users, groups,
  teams and roles as approvers.
- `check` now fails when a generated CODEOWNERS block or `.guard/azure-policies.sh` no longer
  matches `protected.yml`, so a changed approver list can't be forgotten. After upgrading, run
  `cds-guard codeowners --write` once: the block now also gives the guard owners the CODEOWNERS
  file itself. `cds-guard codeowners --check` runs only this comparison.
- `check --base REF` shows how each changed item looked at a git ref, as a short diff under the
  finding. The GitHub Action and the CI templates pass the pull request's target branch.
- `check --format github` and `--format azure` mark each finding on its file and line in the
  pull request, and `--codequality FILE` writes a GitLab Code Quality report. The GitHub Action,
  the Azure Pipelines template and the GitLab template use them.
- `lock` lists what changed in each lock file and leaves lock files without changes untouched.
- `codeowners --platform bitbucket --write` writes `.bitbucket/CODEOWNERS`, where Bitbucket
  reads it. An existing `CODEOWNERS` in the repository root is still checked.
- The Azure DevOps policy script replaces the policies of earlier runs, so it can run again after
  approvers change.
- Each release moves the `v0` tag, for `uses: cbs-consulting/cds-guard@v0`.
- There is no Docker image any more. CI systems without Node.js run `npx @cbs-consulting/cds-guard
  check` in a `node:22` container, after `npm ci` so the project's own `@sap/cds` is used.

## 0.1.1 - 2026-11-11

- The package is now published from the release workflow, with npm provenance that links each
  version to the commit and workflow run that built it.

## 0.1.0 - 2026-11-11

- Published on npm as `@cbs-consulting/cds-guard`; the command stays `cds-guard`.
- First version. `cds-guard check` fails a pipeline when a protected CDS entity, element or
  annotation, a code block between `@protected-begin` and `@protected-end`, a file or a value in a
  JSON file changes without its lock file being updated.
- `cds-guard lock` writes one lock file per rule to `.guard/locks/`. Changing a protected item
  means updating its lock file, and the lock file needs approval from the rule's approvers.
- `cds-guard codeowners` writes those approvers to CODEOWNERS for GitHub, GitLab and Bitbucket,
  or prints `az repos policy` commands for Azure DevOps.
- `cds-guard init` creates `.guard/protected.yml`, and `cds-guard list` shows every protected item.
- `check --format json` and `--format junit` for pipelines that show test results.
- Ready-made CI steps for GitHub Actions, Azure Pipelines, Bitbucket Pipelines and GitLab CI.
- Works the same on Windows, macOS and Linux: messages show paths with `/`, and line endings do not change hashes.
