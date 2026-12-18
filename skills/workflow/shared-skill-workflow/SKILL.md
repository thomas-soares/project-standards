---
name: shared-skill-workflow
description: Use when creating or updating a general reusable skill that belongs in the project-standards repository and should also be available globally in Codex.
---

# Shared Skill Workflow

Use the normal skill authoring workflow. This skill adds the repository and global distribution steps for general reusable skills.

## Decide whether the skill is general

- Put reusable skills that apply across repositories in a categorized folder such as `project-standards/skills/backend/<stack>/<skill-name>/` or `project-standards/skills/frontend/<area>/<skill-name>/`.
- Keep skills that only apply to one product or repository in that repository; do not install project-specific skills globally.
- Follow the project-standards repo instructions and the available skill-authoring guidance for naming, scope, description, and validation.

## Keep the repository as the source of truth

- Author and maintain the canonical skill, including its supporting files, in its categorized repository folder.
- Do not create a second source copy inside an application's local agent folders.
- Once the canonical skill is ready, install or synchronize the complete skill folder to the flat global path `~/.agents/skills/<skill-name>/` so Codex can discover it globally. The global folder name must match the skill's `name` in frontmatter.
- Preserve any existing global skill if it is not clearly the installed copy of this repository skill. Compare its content and origin before updating; if ownership is unclear or the name conflicts, stop and ask before overwriting it.

## Verify synchronization

- Compare the canonical and global skill files, including supporting resources, and confirm the installed copy matches the repository source.
- Confirm the skill's `name` matches its folder name and its `description` clearly says when Codex should consider it.
- Report both locations and any files that could not be synchronized.
- Do not commit or push unless the user explicitly asks. When the skill is added to the repo, follow `git-commit-workflow` if the user requests a commit.
