---
name: agentskills-reference
description: Reference for the open Agent Skills format from agentskills.io. Use when creating a new skill, writing or fixing a SKILL.md, checking the specification, optimizing a skill description, evaluating a skill, or adding skills support to a client.
---

# Agent Skills Reference

- Use this skill when the task is about the Agent Skills format itself, such as creating a skill, reviewing a SKILL.md against the specification, or evaluating a skill someone else wrote.

- Read the bundled pages in `references/` before answering from memory, because the specification evolves and the local copy is the checked source.

- Treat the cloned specification repo at `~/workspace/motion-stack/repos/agentskills_agentskills/` and the live site https://agentskills.io as the upstream sources when the bundled pages are not enough.

## What Agent Skills are

- Understand a skill as a folder of instructions, scripts and resources that an agent loads on demand, so specialized knowledge stays out of the context until a task needs it.

- Know the discovery model: the agent sees each skill name and description first, then loads the full SKILL.md only when the task matches, then loads referenced files only when the instructions call for them.

- Point to `references/home.md` for the overview and `references/clients.md` for the list of clients that support the format.

## The SKILL.md format

- Require every skill folder to hold a `SKILL.md` file with YAML frontmatter followed by markdown instructions, as specified in `references/specification.md`.

- Keep the frontmatter essentials accurate: `name` in lowercase letters, numbers and hyphens that matches the folder name, and a `description` that says what the skill does and when to use it.

- Write descriptions for matching, because the agent chooses skills from the description alone before reading the body. Follow `references/optimizing-descriptions.md` when a skill triggers too often or not often enough.

- Keep the body focused on the method, and move long supporting material into a `references/` subfolder and scripts into a `scripts/` subfolder instead of growing one file.

## Create and evaluate skills

- Follow `references/quickstart.md` for the shortest path to a first working skill, and `references/best-practices.md` for structure, scoping and writing quality.

- Follow `references/using-scripts.md` when a skill bundles executable scripts, covering how the agent should call them and what to verify before trusting their output.

- Follow `references/evaluating-skills.md` when judging whether a skill works, comparing versions, or deciding whether a skill is worth keeping.

- Follow `references/adding-skills-support.md` only when the task is implementing skills support inside a client or agent product.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Agent Skills](https://agentskills.io/home) for the overview, the specification and the skill creation guides. The bundled `references/` pages came from this site, so check it when a fresher version matters.

- [Agent Skills llms.txt](https://agentskills.io/llms.txt) for the documentation index that lists every markdown page on the site.

- [agentskills on GitHub](https://github.com/agentskills/agentskills) for the specification source repository, which is also cloned locally under the motion stack.
