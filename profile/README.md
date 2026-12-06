# Locus Ipse

Open tools for long-running work by AI coding agents: how to tell an agent
clearly what to build, and how to keep that work going across sessions under
a person's direction.

*Locus ipse* is Latin for "the place itself".

## Repositories

| Repository | What it is |
|---|---|
| [planar](https://github.com/locusipse/planar) | A plugin for Claude Code and Codex for long-running, spec-driven agent work. It is made of skills, agents and Markdown specs, with no engine and no database. MIT licence. |
| [project-standards](https://github.com/locusipse/project-standards) | How software is built in this organization: a guide for each language, a layout for each kind of project, and the rules for git, documentation and agent guides that every repository follows. MIT licence. |
| [locusipse.com](https://github.com/locusipse/locusipse.com) | The source of the website, [locusipse.com](https://locusipse.com). |

## How the work is done

Most of the work in these repositories is carried out by coding agents,
directed and reviewed by a person. The practice is written down, so that it
can be read and checked:

- Every repository has an `AGENTS.md` that an agent or a person reads before
  working there
  ([agent guides](https://github.com/locusipse/project-standards/blob/main/general/agent-guides.md)).
- A rule that holds in more than one repository is written once, in
  [project-standards](https://github.com/locusipse/project-standards), and
  the repositories link to it.
- Changes arrive as pull requests that the owner reviews
  ([git](https://github.com/locusipse/project-standards/blob/main/general/git.md)).
