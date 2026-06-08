---
name: superlinear
description: Use when a Linear issue should be refined through Superpowers, when the user says /superlinear with an issue ID or URL, or when approved Superpowers spec/plan context must update a Linear task.
---

# Superlinear

Bridge Linear issues and Superpowers without replacing either workflow.

## Required Skills

- **REQUIRED SUB-SKILL:** Use linear to read and update Linear issues.
- **REQUIRED SUB-SKILL:** Use superpowers:using-git-worktrees before writing spec/plan artifacts.
- **REQUIRED SUB-SKILL:** Use normal Superpowers workflow for brainstorming, writing plans, execution, and finishing.

## Start From Linear

When invoked with a Linear issue ID or URL:

1. Fetch the issue and comments needed for context.
2. Derive branch prefix from labels/context: `fix`, `feature`, `refactor`, `docs`, or `chore`.
3. Create/enter a worktree immediately. Branch name: `<type>/<linear_git_branch_name>`.
4. Continue with standard Superpowers. Do not skip brainstorming/spec approval or writing-plans approval.

Do not replace Linear contents before both spec and plan are approved.

## After Spec And Plan Approval

Generate a focused Linear title and body rewrite from approved spec + approved plan, then show both in chat for approval. Only after approval:

1. Replace the Linear issue title.
2. Replace the Linear issue description.
3. Upload the approved spec markdown as a Linear attachment.
4. Move the Linear issue to `In Progress` before implementation work continues.
5. Continue normal Superpowers execution.

Title rule: use the refined context to make the title focused and clean. Prefer the shortest title that names the actual outcome.

## After Implementation Finishes

When Superpowers implementation, verification, and final commit are complete, prefer creating a pull request as the default finish action unless the user asked for a different handoff.

PR defaults:

1. Open the PR from the implementation branch assigned to the current user / authenticated GitHub account.
2. Report the PR URL and validation commands that passed.

## Rewrite Template

```markdown
## Outcome

[Final desired state.]

## Context

[Why this work exists and domain background discovered during spec.]

## Scope

- [Included work]

## Out of Scope

- [Task-specific non-goal]

## Requirements

- [Behavior, API, migration, naming, edge-case requirements]

## Implementation Plan

- [High-level phase from Superpowers plan]
- [High-level phase from Superpowers plan]

## Task-Specific Risk

- [Only risks specific to this task]

+++ ## Original Description
Title: [Original Linear title verbatim]

[Original Linear description verbatim]
+++
```

## Rewrite Rules

- Linear body is a task brief, not a full spec or detailed plan dump.
- Include high-level plan blocks, not step-by-step TDD instructions.
- Preserve the original title and description verbatim in Linear collapsible syntax: `+++ Original Description` ... `+++`.
- Include task-specific risk only. Do not repeat repo-wide AGENTS.md guardrails unless this task changes that boundary.
- Ask for approval before any Linear mutation or attachment upload.

## Baseline Failures This Prevents

- Updating Linear with the raw spec before plan approval.
- Uploading the detailed implementation plan.
- Mutating Linear without showing the rewrite first.
- Leaving a rushed original title unchanged after discovering a clearer outcome.
- Losing the original title/description or using non-Linear collapsible syntax.
- Creating the worktree after spec/plan artifacts are already written.
- Continuing implementation while the Linear issue is still in a non-active status.
- Finishing implementation without a reviewable PR when a PR is the expected handoff.
