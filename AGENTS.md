# .github

The public profile of the [locusipse](https://github.com/locusipse)
organization. GitHub shows `profile/README.md` on the organization's page to
everyone. The [pull request template](.github/pull_request_template.md) is the organization
default for repositories without their own PR template.

## Context routing table

| If the work is about… | Read first |
|---|---|
| What the public sees on the organization page | [profile/README.md](profile/README.md) |
| The map of repositories, for members | [.github-private](https://github.com/locusipse/.github-private) `profile/README.md` |
| Which repositories exist and what each one does | the [workspace](https://github.com/locusipse/workspace) `AGENTS.md` |
| Git, writing and agent-guide rules | [project-standards/general](https://github.com/locusipse/project-standards/tree/main/general) |

## Rules

- **This repository is public.** Never put a private repository's name,
  content, plans, funding or people in it. Name only public repositories.
- **State what is built.** The profile describes what exists, not plans.
- **No templates by accident.** A file added at the root or in `.github/`
  may become the default for every repository in the organization. Add one
  only on purpose, and say so in the PR.
- Follow [project-standards' git rules](https://github.com/locusipse/project-standards/blob/main/general/git.md):
  branch, signed-off commits, draft PR; the owner merges.

Before reporting work done, check that every link in the profile resolves for
someone who is not a member, and that nothing private is named.
