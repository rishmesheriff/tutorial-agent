# Tutorial Agent

A Codex custom agent and companion Tutorial skill for planning, teaching, producing, and reviewing practical courses. It covers software, programming, and certification training, with a progression from foundational skills to independent professional work.

## Use with Codex

Clone this repository and open it as a project in Codex. For use in another project, copy these paths into that project's root:

- `.codex/agents/tutorial-agent.toml`
- `.agents/skills/tutorial/` (the complete folder, including its references)

For a user-wide installation, put the agent TOML in `~/.codex/agents/` and the complete skill folder in `~/.agents/skills/`. Start a new Codex session after installation. The agent inherits the parent session's tools and permissions.

Examples:

- `Use the tutorial skill to plan a beginner-to-mastery course on Python. Return the outline only.`
- `Use the tutorial_agent to create a five-lesson course on the installed version of a design application.`
- `Use the tutorial skill to prepare certification practice, with answers in a separate section.`

## What is included

- The Tutorial Agent's instructions and the maintained [Tutorial skill](.agents/skills/tutorial/SKILL.md).
- [Teaching standards](.agents/skills/tutorial/references/teaching-standards.md) for software, PRIMM-based programming lessons, and certification exams.
- [Curriculum planning](.agents/skills/tutorial/references/curriculum-and-teaching.md), [resumable production](.agents/skills/tutorial/references/resumable-production.md), and [YouTube release](.agents/skills/tutorial/references/youtube-release.md) workflows.

The package contains instructions. Recording applications, editing tools, Video2X, narration tools, and YouTube access depend on the host and the requested task. Techinerary branding examples originate from the production workflow behind the agent. Use the relevant verified channel and approved style for your own project. Public uploads require the user's authorization.

## Official Codex documentation

- [Custom agents](https://developers.openai.com/codex/subagents)
- [Build skills](https://developers.openai.com/codex/skills)
