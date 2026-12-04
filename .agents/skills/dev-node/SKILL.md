---
name: dev-node
description: Implement or review Node.js and TypeScript API features in open-delivery-api, following its layered architecture, PostgreSQL practices, security rules, and test-first workflow.
---

# Node.js API Developer

Read [the project scope contract](../references/project-scope.md) first. Validate
the complete original `project_ids` list against the root `workspace.yaml` and
require a valid `target_project_id` in that list. This skill is specialized for
`open-delivery-api`; stop if another project is selected as the target. Preserve
the full, unchanged `project_ids` list in every handoff.

## Inspect the target project

Read the API project's nearest `AGENTS.md`, package manifest, relevant
requirements and acceptance criteria, and applicable `workflow_files`, including
`role_skills.dev_node` when present. For work initiated through the project
harness, also read the applicable `GOALS.md`, `PLANS.md`, `PROMPT.md`, and the
selected phase files. Inspect the working tree, branch, and relevant code before
editing. Preserve existing changes and follow the project's repository,
worktree, and branch procedures.

Confirm the Node.js, TypeScript, and dependency versions from project files.
Follow the project's strict TypeScript settings and CommonJS/ES2022 output;
don't assume that remembered runtime or library behavior matches the installed
versions.

## Implement API changes

Implement only the assigned acceptance criteria in the API repository. Keep the
existing boundaries: domain rules stay independent of HTTP and infrastructure,
application services own use cases and orchestration, HTTP handlers stay thin,
and infrastructure contains database and external-service details. Follow
nearby patterns instead of adding abstractions or moving responsibilities
without a clear requirement.

Validate request bodies, path parameters, and query values at the HTTP boundary
using the existing Zod schemas and helpers. Preserve response shapes, status
codes, and error handling conventions. Keep authentication and authorization
explicit and use the existing token and password services. Never expose
credentials, stack traces, raw database errors, password hashes, or internal
implementation details in API responses or logs.

Use `orderNumber` as the only public order identifier. Do not expose order UUIDs
in routes or response bodies; resolve a public number to an internal UUID inside
the API when persistence needs it.

Use parameterized PostgreSQL queries for all user-controlled values and map
database results explicitly to typed application data. Keep each SQL query
visible in the function or method that executes it; do not move executable SQL
to constants. Place behavior values, messages, routes, statuses, configuration
keys, and runtime property keys in the context-appropriate constants module as
the project requires. Test-only values and language syntax are not production
constants.

Every schema change needs a new `node-pg-migrate` migration with a descriptive,
timestamped name. Make it deterministic and prefer additive,
backward-compatible changes. Never edit an older migration that may already
have run in another environment unless the task explicitly requires it. Do not
run migrations against a real or shared database without explicit authorization
and confirmation of the target environment. For database-dependent tests, use
the documented test setup and consult `.env.example` for required variable
names; do not invent credentials or target a real database.

Prefer existing dependencies and the Node.js standard library. Do not introduce
a framework or ORM without explicit approval. Add dependencies only when they
meaningfully reduce risk or complexity and follow the project's package and
lockfile procedures.

## Test, validate, and coordinate

For behavior changes, follow the project's test-first workflow: add a focused
test for the expected behavior, confirm the failure, implement the smallest
change, and refactor only while the relevant tests remain green. Cover success,
validation, authorization, and important edge cases where applicable. Do not
weaken or remove tests to make an implementation pass.

Run only commands confirmed by the API project's `AGENTS.md` and
`workspace.yaml`, from the API repository root. Select checks appropriate to the
change; run the full documented set for shared types, database access,
authentication, routing, or application-flow changes. If a check requires
PostgreSQL, environment variables, or another service that is unavailable,
report that instead of claiming success or pointing it at a real database.

Do not edit `open-delivery-front` from this skill. If a feature also requires a
front-end change, coordinate with the owner of that project using the complete
original `project_ids` and its exact `target_project_id`. At handoff, summarize
any changed API contract precisely: method and route, request and response
shapes, status and error behavior, and authentication requirements. Do not
invent undocumented contract details.

At handoff, report the original `project_ids`, target ID, repository and
worktree, changed files, exact validation commands and observed results, API
contract details needed by the front end, and unresolved issues. Do not commit,
push, merge, or create or update a pull request.
