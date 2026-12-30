# Configuration for leagueplans' repositories

What the organisation's repositories share: the workflows that [review dependency updates](.github/workflows/review-dependabot.yml) and [act on feedback on pull requests](.github/workflows/pr-feedback.yml), the [rulesets](rulesets/README.md) that protect branches and tags, and the [organisation's profile](profile/README.md). GitHub Free has few organisation-wide settings, so each repository is set up on its own, as below.

## Setting up a repository

These commands need admin access to the repository, and run from the root of this one. Each can be run again safely, except for the rulesets, which would be added twice.

1. **Add the shared files** to its default branch, copied from a repository that has them, such as [map-tiles](https://github.com/leagueplans/map-tiles):
   - `.github/CODEOWNERS`, which the default branch's ruleset relies on.
   - `.github/dependabot.yml`, with an entry for each kind of dependency the repository has.
   - `.github/workflows/review-dependabot.yml`, which calls the shared workflow. The organisation's Dependabot secret `CLAUDE_CODE_OAUTH_TOKEN` has to be available to the repository.
   - `.github/workflows/pr-feedback.yml`, which calls the shared workflow. The organisation's Actions secrets `PR_FEEDBACK_URL` and `PR_FEEDBACK_TOKEN` have to be available to the repository.

2. **Apply the settings:**

   ```sh
   repo=leagueplans/<repository>

   # Pull requests are squashed or rebased, and their branches deleted
   gh api --method PATCH "repos/$repo" -F allow_merge_commit=false -F allow_auto_merge=true -F delete_branch_on_merge=true

   # Pushes that contain a recognised key are blocked
   gh api --method PATCH "repos/$repo" \
     -f 'security_and_analysis[secret_scanning][status]=enabled' \
     -f 'security_and_analysis[secret_scanning_push_protection][status]=enabled'

   # Known vulnerabilities in dependencies are listed under the Security tab
   gh api --method PUT "repos/$repo/vulnerability-alerts"

   # Dependabot opens pull requests that fix them, without the wait that other updates have
   gh api --method PUT "repos/$repo/automated-security-fixes"

   # Workflows' tokens are read-only unless a job asks for more, and workflows can open pull requests
   gh api --method PUT "repos/$repo/actions/permissions/workflow" \
     -f default_workflow_permissions=read -F can_approve_pull_request_reviews=true

   # The labels that pull requests are given
   gh label clone leagueplans/.github --repo "$repo"
   ```

3. **Add the rulesets:**

   ```sh
   gh api --method POST "repos/$repo/rulesets" --input rulesets/default-branch.json
   gh api --method POST "repos/$repo/rulesets" --input rulesets/other-branches.json
   gh api --method POST "repos/$repo/rulesets" --input rulesets/tags.json
   ```

   If one of the repository's workflows pushes a branch, [allow that branch](rulesets/README.md#other-branches) too.
