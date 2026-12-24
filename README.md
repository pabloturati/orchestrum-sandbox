# Orchestrum sandbox

This is a test repository. It holds no product code.

Orchestrum is a private tool that runs coding jobs and hands each result to a person as a
draft pull request. This sandbox is where that hand-off is tested against the real GitHub.

## What you will see here

- **Job branches** named `bluebox/<job id>`, each pushed by an automated job.
- **Draft pull requests** opened from those branches.
- **Small files** under `proof/`, written by test jobs.

## How it is protected

- Nothing merges without a person's approval, and in this sandbox nothing is merged at all.
- Automated jobs can write only to their own job branches. They cannot touch `main`,
  force-push, delete branches or create tags.
- GitHub Actions is off. There are no secrets here.

## Two GitHub Apps do the work

- **Orchestrum Publisher** pushes a job branch and opens a draft pull request. It never merges.
- **Orchestrum Verifier** is read-only. It checks the protections above before anything is published.

Issues are off, and pull requests from outside are not reviewed.
