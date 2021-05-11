The page briefly describes how to create a pull request by the following steps:

## Title
{repo short name}-{trello card number}: {the purpose of the trello card you picked}

Example:
- on repo `you-can-fly`, `creating a login page` with trello card number `1` => the title would be `YCF-1: create a login page`.

## Copy Merge request template on your pull request
You can see templates on the path `.github/merge request templates` and copy template context that fits the purpose of the trello card. The categories of templates are three different types: `feature, bug, and improvement.

## assign reviewers
the reviewers should include` Alex, YiChen, Jason, and ChaoLiang`. At least one reviewer should approve the PR before merging into the main branch.

## code review big guidelines

Rejection would happen if the below issues encounter:
1. `CI/CD failures` from the lining, testing, deployment.
2. PR line count is over 200 lines.
3. the context doesn't fit the expectation of the trello card
> * the PR is related to UI, but the screenshot is nothing
> * the PR is related to API, but the response data don't fit the expectation on the trello card.

## Pull Request Example
https://github.com/bradyclh/HWHL/pull/1