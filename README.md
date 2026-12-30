# .github

Workflows that my repositories share. Checks that depend on the project, such as `ci.yml`, stay in each repository.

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
4. If Renovate pins actions there, add this to `packageRules` in its config, after the rule that sets `pinDigests`. Otherwise Renovate pins the workflow to a commit, and changes here no longer arrive on their own.

   ```json
   {
     "matchPackageNames": ["sonsu-lee/.github"],
     "pinDigests": false
   }
   ```

A change on `main` applies to every repository at once.
