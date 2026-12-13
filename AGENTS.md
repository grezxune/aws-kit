# aws-kit

A local CLI that agents run to create AWS accounts and provision any AWS resource for a project, plus the CDK library each project's infra app builds on. One developer runs it from a laptop, and agents in other repos call it.

## Stack
- Bun and TypeScript. The CLI runs from source: `src/cli/main.ts`.
- AWS SDK for JavaScript v3 for organization, account, and readiness work.
- AWS CDK v2: `aws-cdk-lib` for the library in `src/cdk`, and the `aws-cdk` CLI for synth, change sets, and bootstrap.
- zod for every input: flags, `aws-kit.json`, and the machine config.

## Project notes
- The PRD is `prds/aws-kit.md`. Reference its requirement IDs in commits.
- Identity: root runs `bootstrap`, which creates the organization, the guardrail policy, and the Identity Center permission sets, and writes the AWS profiles. AWS does not let root assume roles, so every other command signs in through Identity Center (`aws sso login --profile aws-kit`) with the admin permission set and assumes `OrganizationAccountAccessRole` in member accounts.
- Agents read by default: `exec` and each account's `-read` profile use the read-only permission set. Changes go through the kit's commands.
- Guardrails AWS enforces live in one service control policy, `src/core/guardrails.ts`. Change it there, and bootstrap updates the attached policy.
- The kit owns one managed block in `~/.aws/config` (`src/core/aws-profiles.ts`). It never edits a section the person wrote outside that block.
- The CLI contract: stdout is one JSON document, `{ ok: true, ... }` or `{ ok: false, error: { code, message, hint } }`. Progress and child process output go to stderr. `exec` is the one passthrough.
- A command that changes AWS or files sets `mutates` and only reports until it gets `--yes`.
- `plan` creates a CloudFormation change set and a plan record holding the template hash. `deploy` runs only that change set, and only while the code still synthesizes to that hash (R6).
- Project configs name accounts, never account IDs, so a stage moves by changing one word (R9).
- The kit stays service-agnostic. Rules every stack passes live in `src/core/checks.ts` (template) and `src/cdk/aspects.ts` (constructs). How a type behaves on destroy and move is a table row in `src/core/resource-classes.ts`. A recipe in `src/cdk/recipes` needs the pattern written by hand in two projects first.
- Machine config lives in `~/.config/aws-kit/config.json`, or the path in `AWS_KIT_CONFIG`, because it names emails and profiles.
- Tests mock AWS with `aws-sdk-client-mock` and point the SDK at throwaway profile files (`test/support/aws-env.ts`). The suite makes no AWS calls.
- `examples/storefront` is the S3 and CloudFront acceptance test. `bun test` synthesizes it through the CLI.

## Code
- `bun run check` runs typecheck, lint, and tests. The kit has no build step.
- A new command is one `defineCommand` in `src/commands`, listed in `src/commands/index.ts`. Write its summary and flag descriptions for an agent reading `aws-kit help`.

## Security
- This repo is public. Keep secrets, keys, account IDs, emails, client and private project names, and machine-specific paths out of every file, examples and tests included. Real values come from the environment or the machine config.
- Pipe secret values from AWS straight to their destination, so they never reach stdout or a log.
- Deny by default: prod treats an unclassified resource type as stateful, and a stack missing its tags fails the checks.
- Untrusted input boundaries here are flags, `aws-kit.json`, the config file, and AWS responses that drive a decision.
- Keep `bootstrap`, `account create`, `deploy`, and `destroy` out of agent allowlists, so each run prompts the person.

## Git
- Tag each release `vX.Y.Z`. Project infra apps pin the kit by tag.

## Docs
- Agent skill: `skill/SKILL.md` is what agents in other repos follow. Change it in the same commit as any change to the command flow.
- The writing rules cover CLI messages too.

<!-- BEGIN:grez-standards v2.0.0 quality code security git writing prds -->

## Shared rules

This block is copied from version 2.0.0 of the shared rules at https://github.com/grezxune/grez-standards, and every sync rewrites it, so a change belongs there. A rule elsewhere in this file wins over a rule here.

### Quality bar

The app scores 9 or higher out of 10 in six areas: security, reliability, performance, infrastructure, maintainability, and design. Its overall score is its lowest area, never an average.

An area's score comes from its worst open finding:

| Worst open finding | Score |
|---|---|
| None | 10 |
| Low: polish that no user or attacker would notice | 9 |
| Medium: breaks a rule or budget in this file, with limited reach | 7 to 8 |
| High: a likely breach, outage, data error, or broken flow | 4 to 6 |
| Critical: exploitable now, or loses or leaks data | 1 to 3 |

A score starts at the top of its band and drops a point for each further finding at that severity, down to the band's floor. A check that can't be verified counts as a medium finding until someone verifies it.

- Every change and every PRD holds each area at 9 or higher. Before finishing a change, check what it touches against the six areas. A PRD's Quality section says how the feature holds the bar.
- When a change leaves a medium or worse finding open, say so before finishing. Close a security or data-loss gap the safe way and report what changed, asking first only when the fix changes what users can do. For any other gap, ask the user to choose: fix it now, accept it, or leave it open.
- An accepted finding goes in `audits/accepted.md` with the reason, who accepted it, and a review date no more than 90 days out. It stops counting until that date. A finding left open keeps its area below 9, and every audit raises it again.
- `audits/` holds a dated report from each full audit. The `audit` skill in https://github.com/grezxune/grez-standards runs one.

### Code

- bun is the package manager.
- Never use `@ts-nocheck`. Fix the types.
- Import everything explicitly.
- After every change, run build, typecheck, and lint for what you touched, plus targeted tests for the changed behavior. Merge only when every test passes.

### Security

- No hardcoded secrets, keys, or credentials. Environment variables only.
- Validate tokens server-side. Never trust client state.
- Never trust a client-supplied `userId`, `email`, or `role` for authorization. Derive identity from the verified server session, then enforce ownership against stored records.
- Deny by default. Missing auth, missing ownership, or identity mismatch fails immediately.
- Filter on the server. Pass each view's filters, search, sort, and page as query arguments, and return only the rows and fields the current user needs for that view. A client never receives a full collection to filter, sort, or trim itself.
- Validate and sanitize untrusted input at every boundary: API, server actions, database writes, webhooks.
- Log errors with enough context to debug and no sensitive payloads.

### Git

- Conventional Commits: `feat:`, `fix:`, `chore:`, `refactor:`.
- Branch as `feature/{name}`. Squash before merging.
- Update `CHANGELOG.md` for meaningful changes.

### Writing

- Write docs, commit messages, PR descriptions, and UI copy in plain words: active voice, one idea per sentence, periods and commas. No em dashes, no puffery, no filler. Say what a thing does.

### PRDs

- Before building a feature, read its PRD in `prds/`. The template is in `prds/README.md`.

<!-- END:grez-standards -->
