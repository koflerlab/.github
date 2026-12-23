# koflerlab .github

This repository has no code. It holds the shared Claude workflow for the public repositories of the koflerlab in `.github/workflows/claude.yml` and the organization profile in `profile/` (`profile/README.md`). The public repositories call the workflow, for example `uses: koflerlab/.github/.github/workflows/claude.yml@main`. The private repositories use the workflow in the private repository `koflerlab/koflerlab`, because a public repository cannot call a private one.

## What to check in a review
- **A change affects every repository that calls the workflow, directly after merging**, because they reference `@main`. Check inputs, secrets and outputs against the callers, and that nothing breaks for them.
- **Secrets and permissions:** a secret is only ever passed as `${{ secrets.NAME }}`. Check the `permissions:` block (least privilege) and that no secret value can reach a log or a comment. The repositories are public, so all logs are public.
- `claude.yml`: the action logs in with the Claude GitHub App, so the token has the permissions of the app and the `permissions:` block of a job does not limit it. The `/review` job is limited by its tool list (`--allowedTools`), so check that this list never gets a tool that can push, edit files or run code. Check that Claude cannot push to the default branch or force-push, that the pull request code is only read (never run) in the review job, and that the budget and timeout limits stay.
- Pin or justify every new third-party action.
- `profile/README.md` is shown on the public organization page: check the links and that it contains no private information about people.

## Pull requests
- Suggest changes as review comments. Push commits to the branch of a pull request only when a user with write access asks for it.
- Never add passwords, tokens or private keys.
