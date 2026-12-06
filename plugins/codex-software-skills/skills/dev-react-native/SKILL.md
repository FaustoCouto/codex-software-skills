---
name: dev-react-native
description: Implement React Native mobile and React Native Web changes in an explicitly scoped project, following its supported tooling and platform conventions.
---

# React Native and Web Developer

Read the project scope contract first. Validate the complete original project_ids list against the root workspace.yaml and require one valid target_project_id in that list. Preserve the full list and order in every handoff. Never infer or expand project scope from the current directory or task description.

## Inspect the target

Read the target project's nearest AGENTS.md, README, package manifest, acceptance criteria, and relevant workflow_files, including role_skills.dev_react_native, task_setup, and issue_protocol when present. Confirm from the project files that the target uses React Native. Identify whether it uses Expo or bare React Native, its supported versions, package manager, navigation, state management, styling, API client, and confirmed validation commands.

When the project uses Expo, read the SDK version from its package manifest and consult the matching Expo documentation and https://docs.expo.dev/llms.txt. Use the project's documented Expo-compatible dependency installation procedure. When the target includes a browser platform through react-native-web, confirm its installed version, package alias, bundler setup, browser targets, and web support for dependencies touched by the change.

Inspect the target repository and worktree before editing. Follow its branch, architecture, formatting, security, and dependency rules. The target must have its own Git repository and worktree for code changes. If the path or required workflow is unavailable, stop and report the missing information.

## Implement cross-platform changes

Implement only the assigned criteria. Reuse existing components, design tokens, navigation, and data-flow patterns. Keep the change focused and follow the project's JavaScript or TypeScript conventions. Prefer focused components and hooks, clean up subscriptions and asynchronous effects, and prevent stale requests from updating unmounted or superseded screens. Do not migrate tooling or add dependencies without a concrete need.

When an interaction depends on backend behavior, use the API contract provided by the coordinator or confirmed project documentation. Do not invent an endpoint, request or response shape, authentication behavior, or error format. Do not edit another project from this skill. If the contract or a backend change is missing, return the dependency to the Tech Lead with the original project_ids and exact target_project_id.

Consider iOS and Android behavior for affected flows, including safe areas, keyboard handling, system UI, back behavior, permissions, deep links, and platform-specific files. Make native changes only when the requirement needs them.

## React Native Web

Treat the browser as a supported platform when the app uses react-native-web; it remains part of this React Native skill. Check compatibility for native modules and APIs rather than assuming all React Native packages work on web. Share components where behavior matches and use Platform.OS or platform-specific files only for deliberate differences.

Support keyboard and pointer interaction, visible focus, browser navigation, responsive layouts, and accessible browser semantics. Do not assume touch-only interactions, native-only accessibility props, or full CSS support. If the web app uses server rendering, avoid browser globals during server evaluation and preserve hydration consistency.

For large collections, follow the project's platform-specific list approach. React Native Web lists may need different performance decisions than native lists; measure web behavior and use the app's documented approach rather than transferring native tuning blindly.

For version-sensitive APIs, consult the official React Native [accessibility](https://reactnative.dev/docs/accessibility) and [performance](https://reactnative.dev/docs/performance) guidance, plus React Native Web's [setup](https://necolas.github.io/react-native-web/docs/setup/), [platform](https://necolas.github.io/react-native-web/docs/platform/), [browser compatibility](https://necolas.github.io/react-native-web/docs/browser-compatibility/), [accessibility](https://necolas.github.io/react-native-web/docs/accessibility/), and [lists](https://necolas.github.io/react-native-web/docs/lists/) documentation.

## Accessibility, security, and validation

For user-facing screens, preserve accessible roles and labels, support text scaling and screen readers, and keep touch targets usable. On web, provide visible focus and keyboard operation. Handle applicable loading, empty, error, validation, and offline states. Avoid speculative memoization or performance changes without evidence.

Never log secrets or sensitive user data or place credentials in mobile or browser bundles. Use the project's platform-appropriate authentication and storage design; do not treat browser storage as a secure secret store. Validate untrusted route and deep-link inputs according to the application's conventions.

Run only validation commands confirmed by the target project's AGENTS.md, workflow_files, or workspace.yaml, from that project's root. Do not claim that a simulator, device, or browser flow was checked unless you observed it. If no validation procedure is documented, report that gap.

At handoff, report the original project_ids, target_project_id, target repository and worktree, changed files, which platforms were covered (iOS, Android, and/or web), exact validation commands and observed results, and unresolved issues. Return integration dependencies to the Tech Lead with the unchanged original project list. Do not commit, push, merge, or create or update a pull request.
