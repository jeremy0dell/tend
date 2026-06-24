# Station Tend Onboarding Runbook

This is the manual runbook for installing Tend on
`jeremy0dell/station` so it behaves like `worktrunk-bot` on
`max-sixty/worktrunk`: Tend reviews PRs, responds to mentions, watches CI,
triages issues, and can open conservative fix PRs, while a human remains the
merge boundary.

Current-state checks below were run on 2026-06-24. Re-run the commands before
acting because bot-name availability, repository rules, and secrets state can
change.

## What to copy from Worktrunk

Worktrunk's working setup has:

- Bot account: `worktrunk-bot`
- Harness: default Claude harness
- Config: `.config/tend.yaml`
- Generated workflows: `tend-review`, `tend-mention`, `tend-triage`,
  `tend-nightly`, `tend-weekly`, `tend-notifications`, `tend-review-runs`,
  and `tend-ci-fix`
- Project overlay: `.claude/skills/running-tend/SKILL.md`
- CI watch list: `ci` and `publish-docs`

Live proof from Worktrunk on 2026-06-24:

- PR `max-sixty/worktrunk#3210` had a successful `tend-review` check.
- `worktrunk-bot` submitted an approving review on that PR.
- Open Worktrunk PRs also showed `tend-mention` checks for bot mentions.

For Station, do not copy Worktrunk's Rust-specific guidance. Copy the shape:
bot account, Tend config, generated workflows, repo-local overlay, protected
main, and install-test validation.

## Security decision first

The normal Tend security boundary is a real merge restriction on `main`: the
bot can push branches and open PRs, but cannot merge or push protected refs.

Station is currently private, `main` is unprotected, and the repository
rulesets API currently reports that this private repo needs GitHub Pro or must
be public before rulesets are available.

```bash
REPO=jeremy0dell/station

gh repo view "$REPO" --json nameWithOwner,visibility,defaultBranchRef \
  --jq '{repo:.nameWithOwner, visibility, default_branch:.defaultBranchRef.name}'
gh api "repos/$REPO/branches/main" --jq '{name, protected}'
gh api "repos/$REPO/rulesets" --jq '[.[] | {name,target,enforcement}]'
```

Expected current output shape:

- repo: `jeremy0dell/station`
- visibility: `PRIVATE`
- default branch: `main`
- `main.protected`: `false`
- rulesets command: 403 with "Upgrade to GitHub Pro or make this repository
  public to enable this feature."

Pick one before continuing:

- Make Station public, if that is intended.
- Upgrade/transfer the repo so private branch rulesets or branch protection are
  available.
- Accepted-risk path: keep Station private and unprotected, install Tend anyway,
  and understand that this is not Worktrunk-equivalent security. A hijacked bot
  session or leaked bot PAT could push to `main` or merge bot-authored PRs.

## Choose the bot and harness

Recommended bot name: `station-bot`.

The following names were available at the 2026-06-24 check, but must be
rechecked before signup: `station-bot`, `station-tend`, `tend-station`,
`station-maintainer`. `station-agent` was already taken.

```bash
for name in station-bot station-tend tend-station station-maintainer; do
  gh api "users/$name" >/dev/null 2>&1 && echo "$name: taken" || echo "$name: available"
done
```

Use the Claude harness if the goal is to match Worktrunk. That means Station
needs these repo secrets:

- `TEND_BOT_TOKEN`: PAT for the bot account
- `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`: model auth

Use `CLAUDE_CODE_OAUTH_TOKEN` if a Claude subscription is the intended billing
surface. Use `ANTHROPIC_API_KEY` for console billing or easier key revocation.

## Create the install branch

Work from a clean checkout of the canonical repo.

```bash
REPO=jeremy0dell/station
gh repo clone "$REPO" station-tend-install
cd station-tend-install
git checkout -b chore/install-tend
```

Confirm this is not a fork checkout:

```bash
gh repo view --json nameWithOwner --jq '.nameWithOwner'
```

It must print `jeremy0dell/station`.

## Add Tend config

Station currently has one CI workflow file, `.github/workflows/standard-ci.yml`,
whose workflow name is `standard-ci`. Configure `ci-fix` to watch that workflow.

Create `.config/tend.yaml`:

```yaml
bot_name: station-bot
unsafe_allow_unprotected_default_branch: true

setup:
  - uses: actions/setup-node@v4
    with:
      node-version: 24.x
  - name: Enable pnpm 11
    run: |
      corepack enable
      corepack prepare pnpm@11.0.0 --activate
  - name: Install
    run: pnpm install --frozen-lockfile
  - uses: oven-sh/setup-bun@v2
    with:
      bun-version: 1.3.14

workflows:
  ci-fix:
    watched_workflows: ["standard-ci"]
```

Notes:

- `harness` is omitted because Claude is the default.
- `unsafe_allow_unprotected_default_branch` is only for the accepted-risk
  private-repo path where GitHub does not allow branch protection.
- Station currently has no repo-level secrets, so no `secrets.allowed` entry is
  needed now.
- If release or deploy secrets are added later, do not allowlist them as plain
  repo secrets. Put them behind a GitHub Environment whose deployment policy is
  limited to admin-gated refs.

## Add Station-specific Tend guidance

Create `.claude/skills/running-tend/SKILL.md`.

Keep this Tend-specific. Do not duplicate Station's `CLAUDE.md`; Tend already
loads it.

````markdown
---
name: running-tend
description: Station-specific guidance for tend CI workflows. Adds Station's CI lanes, terminal/TUI review rules, and runtime-debugging boundaries on top of the generic tend-* skills.
metadata:
  internal: true
---

# Station Tend CI

Project-specific guidance for Tend workflows running on Station.

The generic Tend skills provide the workflow framework. This overlay adds
Station's repo conventions.

## Test commands

Use the same deterministic gate documented in `docs/development.md`:

```bash
pnpm test:all
```

Focused commands:

```bash
pnpm build
pnpm typecheck
pnpm lint
pnpm test:unit
pnpm test:contracts
pnpm test:integration
pnpm test:diagnostics
pnpm test:agent:scripted
pnpm smoke:release
```

The CI workflow also has a mandatory Bun lane for the OpenTUI Station
workspace:

```bash
pnpm build
cd station
bun install
bun run typecheck
bun run test
```

Real provider and broader e2e lanes are opt-in. Do not make them required for
ordinary PRs or default-branch CI.

## Review focus

- Station is terminal/TUI-first. Ignore generic web, frontend, site, image, and
  browser guidance unless the PR explicitly targets a browser-rendered UI.
- For architecture or boundary decisions, read `docs/architecture.md` before
  recommending changes.
- For runtime trace IDs, command IDs, diagnostic IDs, or live debugging, use
  `docs/debugging.md` and the existing runtime/debug commands before grepping
  source.
- Keep provider-specific behavior behind provider or integration boundaries.
  Observer/core code should consume contracts and injected capabilities, not
  concrete provider details.
- Treat `unknown` as a boundary-only type. Parse JSON, TOML, CLI output, hook
  payloads, and provider payloads once with strict schemas, then pass typed
  values inward.

## CI fix policy

If `standard-ci` fails on `main`, classify the failure before opening a PR.
Open a fix PR only for a reproducible regression or deterministic CI/setup
breakage. For transient GitHub runner failures, network failures, or one-off
flakes, leave a concise diagnosis and do not churn the repo.

## PR titles and labels

Use semantic, reviewer-oriented PR titles like
`fix(observer): preserve command completion diagnostics`.

Do not add agent tags to PR titles.
````

## Generate workflows

Install from the published Tend generator, not the local Tend checkout:

```bash
uvx tend@latest init --with-install-test
```

Expected generated files include:

- `.github/workflows/tend-review.yaml`
- `.github/workflows/tend-mention.yaml`
- `.github/workflows/tend-triage.yaml`
- `.github/workflows/tend-ci-fix.yaml`
- `.github/workflows/tend-nightly.yaml`
- `.github/workflows/tend-weekly.yaml`
- `.github/workflows/tend-notifications.yaml`
- `.github/workflows/tend-review-runs.yaml`
- `.github/workflows/tend-install-test.yaml`

Do not edit generated `tend-*.yaml` files directly. Change
`.config/tend.yaml` or `.claude/skills/running-tend/SKILL.md`, then rerun
`uvx tend@latest init`.

## Configure the merge boundary

If repo rules/protection become available, create the same load-bearing
restriction Tend expects: the bot can push branches and open PRs, but cannot
merge into `main`.

Preferred ruleset path:

```bash
REPO=jeremy0dell/station

gh api "repos/$REPO/rulesets" --method POST --input - <<'EOF'
{
  "name": "Merge access",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] }
  },
  "rules": [{ "type": "update" }],
  "bypass_actors": [{
    "actor_id": 5,
    "actor_type": "RepositoryRole",
    "bypass_mode": "exempt"
  }]
}
EOF
```

Also create the all-tags operations ruleset, which protects release/deploy
paths and future tag-triggered secrets:

```bash
gh api "repos/$REPO/rulesets" --method POST --input - <<'EOF'
{
  "name": "Tag operations",
  "target": "tag",
  "enforcement": "active",
  "conditions": {
    "ref_name": { "include": ["~ALL"], "exclude": [] }
  },
  "rules": [
    { "type": "creation" },
    { "type": "update" }
  ],
  "bypass_actors": [{
    "actor_id": 5,
    "actor_type": "RepositoryRole",
    "bypass_mode": "exempt"
  }]
}
EOF
```

Verify:

```bash
gh api "repos/$REPO/rulesets" --jq '.[] | {name,target,enforcement}'
gh api "repos/$REPO/branches/main" --jq '{name, protected}'
```

If rulesets remain unavailable, use GitHub's branch protection UI only if it
can enforce at least one human approval or a comparable update restriction on
`main`. Then run `uvx tend@latest check`; it must accept the protection.

If you are taking the accepted-risk path, skip this section and keep going.
Make sure `.config/tend.yaml` includes
`unsafe_allow_unprotected_default_branch: true`, then regenerate workflows.
`uvx tend@latest check` should report that accepted risk as an unsafe pass.

## Create and authorize the bot

Create the GitHub account in a browser, logged in as the new bot:

- Username: `station-bot`, unless a different available name was selected
- Suggested display name: `Station Bot`
- Suggested bio:
  `tend agent for jeremy0dell/station. I triage issues and help maintain Station.`

Create or refresh the bot PAT from a bot browser session. For a private repo,
use a classic PAT with these scopes:

- `repo`
- `workflow`
- `notifications`
- `write:discussion`
- `gist`
- `user`

Keep the bot auth in a dedicated `gh` config directory so it never replaces
Jeremy's normal GitHub CLI auth:

```bash
BOT=station-bot

env -u GH_TOKEN -u GITHUB_TOKEN \
  GH_CONFIG_DIR="$HOME/.config/gh-bots/$BOT" \
  gh auth login --hostname github.com --web \
  --insecure-storage \
  --scopes repo,workflow,notifications,write:discussion,gist,user

env -u GH_TOKEN -u GITHUB_TOKEN \
  GH_CONFIG_DIR="$HOME/.config/gh-bots/$BOT" \
  gh api user --jq '.login'
```

The final command must print the bot username. If it prints Jeremy's account or
anything else, delete only the bot config dir and redo this step:

```bash
rm -rf "$HOME/.config/gh-bots/$BOT"
```

Push the bot token to Station as `TEND_BOT_TOKEN`:

```bash
BOT_GH_TOKEN=$(env -u GH_TOKEN -u GITHUB_TOKEN \
  GH_CONFIG_DIR="$HOME/.config/gh-bots/$BOT" gh auth token --user "$BOT")

test -n "$BOT_GH_TOKEN"
gh secret set TEND_BOT_TOKEN --repo "$REPO" --body "$BOT_GH_TOKEN"
gh secret list --repo "$REPO"
```

Grant the bot write access and accept the invitation as the bot:

```bash
gh api "repos/$REPO/collaborators/$BOT" -X PUT -f permission=push

INVITE_ID=$(GH_TOKEN=$BOT_GH_TOKEN gh api "user/repository_invitations" \
  --jq ".[] | select(.repository.full_name == \"$REPO\") | .id")

if [ -n "$INVITE_ID" ]; then
  GH_TOKEN=$BOT_GH_TOKEN gh api "user/repository_invitations/$INVITE_ID" -X PATCH
fi
```

Set the bot bio if needed:

```bash
GH_TOKEN=$BOT_GH_TOKEN gh api user -X PATCH \
  -f bio="tend agent for jeremy0dell/station. I triage issues and help maintain Station."
```

## Add Claude auth

Set exactly one of these unless there is a reason to keep both:

```bash
# Claude subscription token from `claude setup-token`
gh secret set CLAUDE_CODE_OAUTH_TOKEN --repo "$REPO" --body "$TOKEN"

# Or Anthropic Console API key
gh secret set ANTHROPIC_API_KEY --repo "$REPO" --body "$KEY"
```

To create the OAuth token locally:

```bash
claude setup-token
```

Paste the resulting `sk-ant-oat01-...` value into the `gh secret set`
command above.

## Run Tend checks

Run the setup checker from the Station checkout:

```bash
uvx tend@latest check
```

Expected before completion:

- missing `TEND_BOT_TOKEN` until bot token is stored
- missing Claude auth until one model-auth secret is stored
- branch protection failure until `main` is protected, or unsafe accepted-risk
  pass if using the private-repo opt-out
- bot access failure until the collaborator invite is accepted

Expected after completion: all load-bearing checks pass. Do not open or merge
the install PR until `tend check` is clean or every remaining item is
understood and intentionally accepted. On the accepted-risk path, the unsafe
branch-protection pass is the intentionally accepted item.

## Commit, push, and validate the install PR

```bash
git status --short
git diff --check
git add .config/tend.yaml .claude/skills/running-tend/SKILL.md .github/workflows/tend-*.yaml
git commit -m "ci: install tend"
git push -u origin chore/install-tend
gh pr create --repo "$REPO" --title "ci: install tend" --body "Install Tend workflows for Station."
```

Wait for `tend-install-test` on the install PR. It must pass before merging.
It verifies that secrets are set and the committed workflows match generator
output. The next nightly regeneration removes the install-test workflow.

After merge, the bot should behave like Worktrunk's bot:

- A normal PR gets a `tend-review` check.
- The bot posts a PR review when it has findings or an approval.
- `@station-bot` in a PR or issue triggers `tend-mention`.
- A failing `standard-ci` run on `main` can trigger `tend-ci-fix`.
- If branch protection exists, the bot can open branches and PRs but cannot
  merge to `main`.
- On the accepted-risk private-repo path, the bot technically can push or merge
  to `main`; the containment is the dedicated bot account, revocable PAT, no
  admin access, and no release/deploy secrets exposed as repo-level secrets.

## Smoke test

Use a small docs-only PR or the next real PR.

```bash
git checkout main
git pull --ff-only
git checkout -b docs/tend-smoke
printf '\n<!-- tend smoke test -->\n' >> README.md
git add README.md
git commit -m "docs: smoke test tend review"
git push -u origin docs/tend-smoke
gh pr create --repo "$REPO" --title "docs: smoke test tend review" --body "Temporary PR to verify Tend review."
```

Verify:

```bash
PR=<number>
gh pr view "$PR" --repo "$REPO" \
  --json reviewDecision,statusCheckRollup \
  --jq '{reviewDecision, tendChecks: [.statusCheckRollup[]? | select((.workflowName // "") | test("^tend-")) | {workflowName,name,status,conclusion}]}'
gh api "repos/$REPO/pulls/$PR/reviews" \
  --jq '[.[] | {user:.user.login,state,submitted_at}]'
```

Close the smoke PR after verification unless the README change is wanted.

## Recovery notes

- If generated workflows differ from committed files, rerun
  `uvx tend@latest init` and recommit the generator output.
- If `tend-review` starts but the agent cannot run Station commands, update
  `.config/tend.yaml` setup steps, regenerate workflows, and open a fix PR.
- If the bot can merge `main`, revoke its repo access or downgrade it
  immediately, then fix branch protection before re-enabling Tend.
- If the bot token was accidentally stored in Jeremy's default `gh` config,
  log it out there and keep only the bot-specific config directory:

  ```bash
  env -u GH_TOKEN -u GITHUB_TOKEN gh auth logout --user station-bot
  ```
