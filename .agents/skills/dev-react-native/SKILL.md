---
name: dev-react-native
description: Implement or review features in the selected React Native mobile app, following its existing Expo or bare React Native setup, iOS and Android conventions, accessibility, and confirmed validation workflows.
---

# React Native Developer

Read [the project scope contract](../references/project-scope.md) first. Validate
the complete original `project_ids` list against the root `workspace.yaml` and
require a valid `target_project_id` in that list. Preserve the full, unchanged
list in every handoff. Never infer or expand project scope from the current
directory or the task description.

## Inspect the target project

Read the target project's nearest `AGENTS.md`, its README and package manifest,
the assigned acceptance criteria, and relevant `workflow_files`, including
`role_skills.dev_react_native` when present. Confirm that the target is a React
Native application by inspecting its files. Identify whether it uses Expo or a
bare React Native setup, the framework and language versions, package manager,
navigation, state management, styling system, API client, and established test
and validation commands. Do not assume a library or command that the project
does not document.

Follow the target project's documentation rules before using framework APIs.
For the Expo app in this workspace, read the Expo major version from
`package.json`, consult the matching versioned Expo documentation and
`https://docs.expo.dev/llms.txt`, and rely on those sources rather than memory.
Use the project's Expo-compatible dependency installation procedure when a
package is needed.

Inspect the target repository and worktree state before editing. Follow its
branch, worktree, architecture, formatting, security, and dependency rules. The
target must have its own Git repository and worktree for code changes. If the
target path, repository, or required workflow is unavailable, stop and report
the missing information rather than creating or moving project files.

## Implement mobile changes

Implement only the assigned criteria in the target project. Reuse existing
components, design tokens, navigation, and data-flow patterns. Keep the change
focused and use the project's TypeScript conventions when applicable. Avoid
adding dependencies or changing React Native, Expo, native build, or lockfile
configuration unless the requirement needs it; explain the reason and follow
the project's change procedure.

When an interaction depends on backend behavior, use the API contract provided
by the coordinator or confirmed project documentation. Do not invent an
endpoint, request or response shape, authentication behavior, or error format.
Do not edit the API project from this skill. If the contract is missing or the
backend must change, send the requirement to the coordinator with the original
`project_ids` and the exact target ID, and keep dependent work unresolved.

Consider iOS and Android behavior for every affected flow. Follow existing
patterns for safe areas, keyboard handling, status bars, system back behavior,
permissions, deep links, and platform-specific files. Use platform-specific
behavior only when the requirement or existing design calls for it; do not make
native configuration changes just to introduce a preferred library.

For user-facing screens, preserve accessible roles and labels, support text
scaling and screen readers, and keep touch targets usable. Handle applicable
loading, empty, error, validation, and offline states. For large collections,
follow the project's list virtualization patterns and use stable keys. Avoid
speculative memoization or performance changes without evidence.

Never log secrets or sensitive user data. Use the project's established secure
storage, permissions, and network handling. Validate untrusted route or deep
link inputs according to the application's existing conventions.

## Validate and hand off

Run only commands confirmed by the target project's `AGENTS.md`,
`workflow_files`, or other project instructions, from that project's root. Do
not guess validation commands or claim that a simulator, device, or platform
flow was checked unless you actually observed it. If no validation procedure
is documented, report that gap as unresolved.

At handoff, report the original `project_ids`, `target_project_id`, target
repository and worktree, changed files, exact validation commands and observed
results, and unresolved issues. Return integration dependencies to the
coordinator with the unchanged original project list. Do not commit, push,
merge, or create or update a pull request.
