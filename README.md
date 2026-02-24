# skill-self-coaching

A practical agent skill for running Taivo's Karu-style self-coaching method for learning.

## Background

This skill is based on a startup-era coaching method originally used to help professionals improve work-relevant skills through short, focused daily sessions. The core insight was simple: most people do not fail because of lack of content, they fail because learning is not translated into concrete daily practice and sustained accountability.

## Motivation

Most self-learning systems fail in one of these ways:
- goals are vague,
- sessions become passive content consumption,
- progress is not reviewed,
- consistency drops without accountability.

This skill is designed to close those gaps with a lightweight but strict workflow.

## Goal

Help a user learn faster in real work contexts by enforcing:
- clear 2-3 month outcomes,
- 1-2 week themes,
- session-sized active practice,
- daily and weekly feedback loops,
- accountability.

## What This Skill Is

A local filesystem-based skill that manages:
- user profile and constraints,
- multiple parallel learning projects,
- daily session records,
- weekly/theme reviews,
- archive/reactivation of learning projects.

## How To Use

1. Put the skill in your skills path and trigger it on learning-planning tasks.
2. Initialize profile at `karu-learning/workspace/profiles/main.md`.
3. Create one or more projects under `karu-learning/workspace/projects/<slug>/`.
4. Run daily sessions using the provided templates.
5. Run weekly reviews and adjust theme difficulty.
6. Archive completed or stale projects in `karu-learning/workspace/archive/`.

## Quick Skill Test Prompts

- "Help me set up a new learning project for becoming better at architecture reviews in 8 weeks."
- "I have two active projects. Pick one for today's 60-minute session and generate the daily plan."
- "Run a weekly review for project `api-discovery` and propose the next 3 sessions."
- "Archive project `typescript-core` and define a reactivation trigger."

## Repository Layout

- `karu-learning/SKILL.md` - core instructions and workflow
- `karu-learning/references/` - method notes and pseudonymized examples
- `karu-learning/templates/` - reusable markdown templates
- `karu-learning/workspace/` - runtime state files
- `karu-learning/agents/openai.yaml` - OpenAI/Codex-facing skill metadata

## Privacy and Examples

Examples are pseudonymized composite scenarios. They are rewritten to preserve useful patterns without preserving real identities.
