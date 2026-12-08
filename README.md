# issue-generator

A reusable starter template for building automated, contributor-friendly issue creation for GitHub repositories using GitHub Actions and the Gemini API.

## Features

- Reusable workflow (`workflow_call`) that opens `good first issue` issues with Gemini
- Configurable focus area (`context`), issue count (`issue_count`, clamped to 1 to 5) and Gemini model (`model`)
- Skips titles that match or closely overlap existing open issues
- Only applies labels from a fixed allowlist
- Retries Gemini requests on 429 and 5xx responses
- Needs no more than `issues: write` access

## Tech Stack

- **Language:** YAML and JavaScript (inside `actions/github-script`)
- **Framework:** GitHub Actions reusable workflows
- **Libraries:** `@google/generative-ai`, `actions/checkout`, `actions/setup-node`, `actions/github-script`

## Getting Started

1. Click **Use this template** to create a new repository, or call the workflow directly from `aprameyak/issue-generator`.
2. There are no dependencies to install. The workflow installs what it needs on the runner.
3. Add your Gemini API key as a repository secret:

   ```sh
   gh secret set GEMINI_API_KEY -R <owner>/<repo>
   ```

4. In the repository that should receive issues, add `.github/workflows/issues.yml` to start the generator on a schedule or by hand:

   ```yaml
   name: Issue Generator

   on:
     schedule:
       - cron: '0 9 * * 1'
     workflow_dispatch:
       inputs:
         context:
           description: Area to generate issues for
           required: true
           default: general codebase improvements
         issue_count:
           description: Number of issues (1-5)
           required: true
           default: '3'

   permissions:
     contents: read
     issues: write

   jobs:
     generate:
       uses: <owner>/issue-generator/.github/workflows/generate.yml@main
       with:
         context: ${{ github.event.inputs.context || 'general codebase improvements' }}
         issue_count: ${{ github.event.inputs.issue_count || '3' }}
       secrets:
         GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
   ```

   Replace `<owner>` with the account that holds your copy of this repository. The optional `model` input defaults to `gemini-3.5-flash-lite`.

## License

No license file is included in this repository yet.
