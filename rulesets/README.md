# Rulesets

The organisation is on GitHub Free, which has no organisation-wide rulesets, so each repository gets its own copy of the rulesets here. They're in the format GitHub's REST API takes, which is also the format GitHub exports and imports.

## Default branch

[`default-branch.json`](default-branch.json) protects each repository's default branch. Changes reach it only by pull request, and it can't be force-pushed or deleted. Each pull request needs an approving review from a code owner, and pushing to it again cancels the approval. Repository admins can bypass all three rules, so they can still push to the branch directly, and merge their own pull requests, which GitHub doesn't let them approve.

Nothing automated pushes to a default branch: Pages deploys from Actions, and every workflow that changes a repository opens a pull request. So a token that leaks from a workflow can open or change pull requests, but can't land anything on the default branch.

The code owners are whoever the repository's `.github/CODEOWNERS` names, in the version on its default branch. Without that file, an approval from anyone with write access is enough, so add it to a new repository before relying on the rule.

## Other branches

[`other-branches.json`](other-branches.json) stops anyone but an admin creating or deleting any other branch. Write access is enough to push to one that exists, so that Claude can make changes when the maintainer asks for them on a pull request, whoever opened it. A push cancels the pull request's approval, so nothing added this way is merged unseen. Some branches can also be created and deleted, for whatever automation opens pull requests from them:

- `claude/` and `claude-idle/`, for Claude.
- `dependabot/`, for Dependabot.

Some repositories' copies allow more than the file here:

- [game-data](https://github.com/leagueplans/game-data) leaves `update-items` open for its Update the items workflow.
- [leagueplans.github.io](https://github.com/leagueplans/leagueplans.github.io) leaves `scraper/` open for its Scrape workflow, and lets Scala Steward's GitHub App bypass the ruleset.
- [map-tiles](https://github.com/leagueplans/map-tiles) leaves `update-map` open for its Update the map workflow.

A new workflow that pushes a branch needs that branch added to its repository's copy, under `exclude`.

## Tags

[`tags.json`](tags.json) stops anyone but an admin creating, moving, or deleting tags. The other repositories use this one's workflows at `main`, and GitHub prefers a tag to a branch of the same name, so a tag called `main` would replace those workflows, two of which are given secrets.

## Applying and changing them

To apply a ruleset to a new repository:

```sh
gh api --method POST repos/leagueplans/<repository>/rulesets --input rulesets/<file>.json
```

To change one, edit the file here and update each repository's copy, found with `gh api repos/leagueplans/<repository>/rulesets`:

```sh
gh api --method PUT repos/leagueplans/<repository>/rulesets/<id> --input rulesets/<file>.json
```

That replaces the whole copy, so add back anything that the repository allows and the file doesn't.
