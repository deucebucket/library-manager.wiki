# Release and PR Workflow

Documentation is part of every user-visible change. A pull request is not ready until the code, UI behavior, tests, release notes, and wiki agree.

## Required change flow

1. Read the current `AGENTS.md`, issue, existing docs, and affected code/templates before changing behavior.
2. Implement the change with tests for the risky path. File operations require apply, undo, path-safety, failure, and interrupted-operation coverage as applicable. Pre-sort changes also require split, multipart merge, flatten, settle-tree, collision, unassigned-file, hash-mutation, duplicate-request, watcher-reservation, and interrupted-Undo coverage.
3. Run focused tests, `ruff check .`, and the naming check. Run the local integration suite for workflow changes; use the actual browser UI for UI workflows.
4. Verify the Docker build and any packaging files touched by the change.
5. Update `CHANGELOG.md`, `README.md`, `config.example.json`, and docs when behavior/configuration/version changes require it. Keep `APP_VERSION` and public version references synchronized.
6. Audit the wiki against the final branch, not the issue description: remove claims for removed features, correct paths/ports/defaults/provider names, add the user-facing behavior, and preserve useful history and navigation.
7. Re-run documentation verification. Every command, route, setting, provider, default, screenshot, and safety claim in the changed docs must have a source in code, templates, packaging, tests, or an explicit release note.
8. For coordinated Skaldleita contract/authentication changes, merge and deploy the server first. Before publishing or merging Library Manager, verify production `/health` reports `lm_public_access_configured: true` and the intended `min_library_manager_version`, then live-test signed success, terminal `401`/`403`, and temporary `429` behavior from the final client branch.
9. Add or refresh screenshots when UI layout or workflow changes. Do not reuse a screenshot that shows an old tab layout, provider list, port, version, or flow.
10. In the PR description, include the documentation files reviewed, tests and browser flows run, screenshots (when applicable), migration/rollback notes, and any intentionally omitted uncertain claim.

## Enforced `develop` merge gate

GitHub branch protection enforces the review workflow on `develop`:

- changes must arrive through a pull request;
- `lint`, `test`, and `version-check` must pass on a branch that is up to date with `develop`;
- at least one approving review is required, and the last pusher cannot approve their own push;
- new commits dismiss stale approvals;
- every review conversation must be resolved;
- administrators follow the same rules; and
- force-pushes and branch deletion are blocked.

## Wiki update checklist

- Home navigation reaches every maintained page.
- Installation commands match `Dockerfile`, `docker-compose.yml`, `entrypoint.sh`, and the supported Python version.
- Configuration tables match `DEFAULT_CONFIG`, the current Library/Engine/Pipeline/Integrations Settings tabs, and secrets handling.
- Pipeline/provider descriptions match the current provider chains and pipeline order.
- File-operation claims distinguish history/undo from the beta.161 receipt/inventory design; never promise an absolute no-loss guarantee.
- Pre-sort claims distinguish folder merge from audio concatenation/M4B conversion and state direct-watch-child, settle-time, unassigned-file, and downstream-Undo limits.
- Video claims distinguish the browser's read-only Plex reconciliation surface from the separately configured, loopback-only organization service. Mutation documentation must cover signing, one-use approval, exact provider verification, receipt privacy, rollback, and manual-recovery behavior.
- Music inspection claims remain read-only and must not imply provider search, tag writing, rename, organization, or authority outside configured roots.
- Troubleshooting advice does not recommend unsafe broad permission changes or destructive cleanup.
- Screenshots are labeled or refreshed when they are branch/version-specific.
- Pre-sort UI changes include current review inventory, committed receipt, and verified rollback receipt screenshots.
- Skaldleita credential/access changes refresh `images/skaldleita-shared-access-settings.png` from the final branch.
- The final verification date and branch/release scope are clear.

## Release handoff

Before merging, a maintainer should verify the deployed version and confirm that documentation links, issue references, and screenshots work in the published branch. Keep the issue open until production behavior and documentation wrap-up have been confirmed.
