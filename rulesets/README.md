# Rulesets

The organisation is on GitHub Free, which has no organisation-wide rulesets, so each repository gets its own copy of the rulesets here. They're in the format GitHub's REST API takes, which is also the format GitHub exports and imports.

## Default branch

[`default-branch.json`](default-branch.json) protects each repository's default branch. Changes reach it only by pull request, and it can't be force-pushed or deleted. No approving review is required, since there's no one else to give one. Repository admins can bypass all three rules, so they can still push to it directly.

Nothing automated pushes to a default branch: Pages deploys from Actions, and every workflow that changes a repository opens a pull request. So a token that leaks from a workflow can open or change pull requests, but can't land anything on the default branch.

To apply it to a new repository:

```sh
gh api --method POST repos/leagueplans/<repository>/rulesets --input rulesets/default-branch.json
```

To change it, edit the file here and update each repository's copy, found with `gh api repos/leagueplans/<repository>/rulesets`, with `gh api --method PUT repos/leagueplans/<repository>/rulesets/<id> --input rulesets/default-branch.json`.
