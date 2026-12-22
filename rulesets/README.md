# Rulesets

The organisation is on GitHub Free, which has no organisation-wide rulesets, so each repository gets its own copy of the rulesets here. They're in the format GitHub's REST API takes, which is also the format GitHub exports and imports.

## Default branch

[`default-branch.json`](default-branch.json) protects each repository's default branch. Changes reach it only by pull request, and it can't be force-pushed or deleted. Each pull request needs an approving review from a code owner, and pushing to it again cancels the approval. Repository admins can bypass all three rules, so they can still push to the branch directly, and merge their own pull requests, which GitHub doesn't let them approve.

Nothing automated pushes to a default branch: Pages deploys from Actions, and every workflow that changes a repository opens a pull request. So a token that leaks from a workflow can open or change pull requests, but can't land anything on the default branch.

The code owners are whoever the repository's `.github/CODEOWNERS` names, in the version on its default branch. Without that file, an approval from anyone with write access is enough, so add it to a new repository before relying on the rule.

To apply the ruleset to a new repository:

```sh
gh api --method POST repos/leagueplans/<repository>/rulesets --input rulesets/default-branch.json
```

To change it, edit the file here and update each repository's copy, found with `gh api repos/leagueplans/<repository>/rulesets`, with `gh api --method PUT repos/leagueplans/<repository>/rulesets/<id> --input rulesets/default-branch.json`.
