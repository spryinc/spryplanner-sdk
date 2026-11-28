# SDK development and publication

Use Node 24.17.0 and pnpm 11.1.2, pinned in .node-version/packageManager.
Source moves through a feature PR into develop and an intentional promotion PR
into main. Do not publish from an unreviewed branch or remove release gates.
The main SpryPlanner repository remains private. Export only SDK sources, their
required contract closure and reviewed build/qualification tooling. Never copy
private Git history, API/server implementations, .env files, secrets or user data.
Release builds use public sources; npm publishing uses OIDC and the protected
npm-sdk-release environment on main. Keep private:true until acceptance is ready.
Use normal verification commands; they reuse successful content-addressed
receipts when actual inputs/outputs match. --force-rerun deliberately reexecutes.
Installation, external API and deployed acceptance always require fresh evidence.
The npm bootstrap placeholder is not an SDK release; staged content requires
separate explicit approval before becoming available. Do not unpublish routinely.

## AI pull requests

Use the [shared Spry PR creation command](https://github.com/spryinc/platform-dev/blob/develop/AGENTS.md#ai-pull-requests) for every AI-created PR.
From the target checkout, run `node ../platform-dev/scripts/create-pr.mjs`
(use its absolute path when needed). Pass the chat's display name at creation
as `--session` and the unprefixed subject as `--title`. The command creates `[Session name] PR name`.

## Verification selection

Every new GitHub, local hook, or other verification check must opt in. Register
the source, fixture, configuration, and dependency inputs that require it.
Run the check only for an affected input or an explicitly requested scope.
Cover an affected case and an unrelated case in the existing selector fixtures.
Required result checks may report an empty selection. They must not run
unselected tests, builds, or validators.

## Internationalization readiness

Make every change internationalization-ready. Put user-visible text, including
accessibility labels, in the applicable translation catalog. Preserve
placeholders and plural forms, use locale-aware date, time, number and currency
formatting, and accommodate text expansion and direction. Translation coverage
follows the repository's release policy.
