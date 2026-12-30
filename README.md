# .github

Workflows and settings that my repositories share. Checks that depend on the project, such as `ci.yml`, stay in each repository.

## OCR review

[`ocr-review.yml`](.github/workflows/ocr-review.yml) reviews a pull request with [OpenCodeReview](https://github.com/alibaba/open-code-review) and comments in Korean. It runs when the repository owner opens a ready pull request, marks one ready, or comments `/ocr` on one.

To use it in a repository:

1. Add an Anthropic API key as the `ANTHROPIC_API_KEY` secret.
2. Add `.github/workflows/ocr-review.yml`:

   ```yaml
   name: OCR Review

   on:
     pull_request:
       types: [opened, ready_for_review]
     issue_comment:
       types: [created]

   permissions:
     contents: read
     pull-requests: write

   jobs:
     ocr:
       # Who can start a review, the model, and the limits are set there.
       uses: sonsu-lee/.github/.github/workflows/ocr-review.yml@main
       secrets:
         ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
   ```

3. If OCR skips files that should be reviewed, such as tests or Markdown, include them in `.opencodereview/rule.json`.
4. If the repository uses Renovate, extend the settings below. They keep Renovate from pinning the workflow to a commit, so changes here still arrive on their own.

A change on `main` applies to every repository at once.

## Renovate settings

[`default.json`](default.json) builds on [`config:best-practices`](https://docs.renovatebot.com/presets-config/#configbest-practices) of [Renovate](https://docs.renovatebot.com/). To use it, extend it in `renovate.json`, and keep only the settings that it does not have. Settings in the repository win over it.

```json
{
  "extends": ["github>sonsu-lee/.github"]
}
```

Renovate merges updates by itself once all checks pass. A person merges major versions, packages before 1.0, security fixes, and actions whose tag moved to another commit.

A skipped check counts as passed. Where the OCR review is the only check, turn automatic merging off like this, because `automerge` at the top level does not override the rules of `default.json`:

```json
{
  "extends": ["github>sonsu-lee/.github"],
  "lockFileMaintenance": { "automerge": false },
  "packageRules": [{ "matchPackageNames": ["*"], "automerge": false }]
}
```
