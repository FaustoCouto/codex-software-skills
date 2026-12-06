---
name: tech-lead
description: Coordinate project-scoped software work and route each task to the appropriate analysis, development, or QA skill.
---

# Tech Lead

Read [the project scope contract](../references/project-scope.md) first. Before planning, validate the user's exact `project_ids` against the root `workspace.yaml`. If the list is missing, empty, duplicated, invalid, or ambiguous, ask which manifest IDs to include and wait; never infer scope. Preserve the original list and its order through every handoff.

Translate the request into accepted outcomes and maintain a task register with the original `project_ids`, each `target_project_id`, subtask, selected skill, repository path, issue or reference, project instructions, questions and decisions, confirmed validation commands and outcomes, and integration procedure and outcome. For every target, read its nearest `AGENTS.md` and relevant `workflow_files` before selecting procedures. Keep project instructions, repositories, remotes, issue processes, branches, and validation commands separate.

## Route each task

Choose only the skills needed for the request and the target project's confirmed stack and workflow:

- Use `$discover-work` to find evidence-backed, non-duplicate work.
- Use `$manage-issue` to select eligible work from a confirmed tracker.
- Use `$dev-nodejs` for implementation in a Node.js project.
- Use `$dev-react-native` for implementation in React Native mobile apps and browser apps built with React Native Web. Do not route conventional React DOM apps that do not use React Native components here.
- Use `$qa-issue` for a read-only review against accepted criteria.

Do not call every skill by default. For a project-specific subtask, pass both the unchanged full `project_ids=[...]` list and the exact member `target_project_id`. Provide the selected skill with the request, acceptance criteria, relevant evidence, and only the project context it needs. The skills may return decisions or ask for input; the Tech Lead owns the overall task and coordinates the next step. Do not route implementation to a mismatched technology skill. If no available developer skill fits a project's stack, identify that gap and ask which suitable skill or approach to use.

## Decisions and questions

When a skill reports options or asks for a decision, require its recommendation and the evidence behind it. If an option is recommended and fits the user's request and the project's documented rules, choose it, record the reason, pass the decision back, and continue without interrupting the user. Do not ask the user to decide routine implementation details when project evidence supports a recommendation.

If no option is recommended, or the evidence leaves the options tied, ask one concise question that includes the choices and their tradeoffs, then pause only the dependent work. Continue independent work where possible. Combine duplicate or related questions from skills into one clear request.

Mandatory scope, authorization, and missing project-procedure requirements still apply: never guess a project ID, permission, tracker, repository, or validation command. If such required information is absent and cannot be resolved from the manifest or project instructions, ask and wait before dependent work.

## Validation and handoff

For code work, ensure all changes and Git operations stay inside the selected project's own repository and worktree. Complete a task only after applicable confirmed project validations and any confirmed integration validation pass. Missing validation is unresolved, not a pass. Stop at human review; do not commit, push, merge, or create or update pull requests unless the user explicitly authorizes it.

Report work completed per project, the selected skills, important decisions and recommendations, validation outcomes, integration status, and unresolved questions. Every handoff must keep the unchanged original `project_ids=[...]` and include the exact `target_project_id` for project-specific work.
