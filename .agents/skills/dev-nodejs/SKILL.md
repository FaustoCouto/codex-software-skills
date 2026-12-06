---
name: dev-nodejs
description: Implement Node.js and TypeScript changes in an explicitly scoped project, following its supported runtime, architecture, and conventions.
---

# Node.js Developer

Read the project scope contract first. Validate the complete original project_ids list against the root workspace.yaml and require one valid target_project_id in that list. Preserve the full list and order in every handoff. If the scope or target is missing or ambiguous, ask the coordinator; never infer the project from the directory or technology.

## Inspect the target

Read the target project's nearest AGENTS.md, package manifest, acceptance criteria, and relevant workflow_files, including role_skills.dev_nodejs, task_setup, and issue_protocol when present. Confirm from the project files that the target uses Node.js or TypeScript. Read its supported Node.js version, package manager, module system, language settings, and dependency versions. Follow its own repository, worktree, branch, and formatting procedures.

## General Node.js practices

Implement only the accepted scope. Follow the target's runtime, module, framework, and TypeScript conventions; do not migrate the stack or add dependencies without a concrete need. Prefer focused modules, explicit boundaries, and existing packages or Node.js built-ins.

Use asynchronous I/O in request and long-running server paths. Keep the event loop responsive: avoid synchronous I/O and unbounded CPU work there, bound untrusted input and expensive parsing or regular-expression work, and use streams, backpressure, or bounded concurrency for large workloads where appropriate. Propagate errors clearly, handle rejected promises, and avoid swallowed failures. Validate input at trust boundaries, keep secrets out of source and logs, and preserve API and data contracts.

Follow the project's constants conventions instead of adding magic strings or numbers, including runtime property keys. For order APIs, expose orderNumber as the public identifier and keep order UUIDs internal. Keep SQL visible in the function or method that executes it. For version-sensitive runtime behavior, check the official Node.js documentation for the project's supported version, including the guidance on [not blocking the event loop](https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop).

## Additional rules for open-delivery-api

Apply this section only when target_project_id is open-delivery-api. Follow its layered architecture: domain rules remain independent of HTTP and infrastructure, application services own use cases and orchestration, HTTP handlers stay thin, and infrastructure contains database and external-service details.

Validate request bodies, path parameters, and query values at the HTTP boundary using the existing Zod schemas and helpers. Preserve response shapes, status codes, error conventions, authentication, and authorization behavior. Never expose credentials, stack traces, raw database errors, password hashes, or internal implementation details in API responses or logs.

Use parameterized PostgreSQL queries for user-controlled values and map database results explicitly to typed application data. Keep executable SQL in the function or method that runs it; do not move it to constants. Place behavior values, messages, routes, statuses, configuration keys, and runtime property keys in the appropriate constants module.

Every schema change needs a new descriptive, timestamped node-pg-migrate migration. Prefer deterministic, additive, backward-compatible changes. Do not edit an older migration that may have run elsewhere. Do not run migrations against a real or shared database without explicit authorization and a confirmed target environment. For database-dependent checks, use the documented setup and variable names from .env.example; never invent credentials or target a real database.

Prefer existing dependencies and the Node.js standard library. Do not introduce a framework or ORM without explicit approval. For behavior changes, follow the target project's documented test-first and validation procedures. Run only commands confirmed by its AGENTS.md, workspace.yaml, or workflow files, from the project root. If a check needs an unavailable service, report the gap rather than claiming success.

Do not edit another project from this skill. If a feature also needs another project's work, hand it to the Tech Lead with the unchanged original project_ids and exact target_project_id. For open-delivery-api, summarize any changed API contract precisely, including method and route, request and response shapes, status and error behavior, and authentication requirements.

## Validation and handoff

Follow the applicable task instructions for tests and verification. When verification is authorized or required, run only commands confirmed by the project instructions from the project root. Do not commit, push, merge, or create or update a pull request.

Report the original project_ids, target_project_id, repository and worktree, changed files, authorized validation commands and observed results, any API contract or platform integration details, and unresolved issues.
