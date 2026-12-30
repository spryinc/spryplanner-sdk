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

## Verification selection

Every new GitHub, local hook, or other verification check must opt in. Register
the source, fixture, configuration, and dependency inputs that require it.
Run the check only for an affected input or an explicitly requested scope.
Cover an affected case and an unrelated case in the existing selector fixtures.
Required result checks may report an empty selection. They must not run
unselected tests, builds, or validators.

## Shared Spry agent rules

Spry team contributors should read the [Spry agent recipe](https://github.com/spryinc/platform-dev/blob/develop/AGENT-RECIPE.md).
The recipe requires Spry organization access. In a Spry workspace, use
`../platform-dev/AGENT-RECIPE.md`. External contributors can follow the SDK
development and publication guidance above.

## AI pull request reviews

Start every AI-authored pull request review, inline review finding, and standalone
PR comment that delivers a review with the plain first line
`AI review (Agent, Model)`. For example:

- `AI review (Codex, Sol 6.2)`
- `AI review (Claude Code, Opus 4.6)`
- `AI review (Gemini CLI, Pro 2.5)`
- `AI review (GitHub Copilot, Claude Sonnet 4.5)`

Use the actual agent and model, including the version and variant when available.
Use `Model unknown` if the model is unavailable. Include findings or a clear
verdict and identify the reviewed commit in the summary. Preserve the label on
edits and verify it and the review status after posting. Keep ordinary
discussion separate. Never approve on a human's behalf.
