## Workflow outcomes and events

Before polling GitHub, read what the repo already records.

- **Where to look:** `.github/workflows/README.md` lists outcomes by original workflow (Execution: Central or Local). Append `&view=json` to a badge URL for the exact `execution_repository`, `run_id`, `attempt`, `run_url` and, when available, `logs_url`. Append `&view=run` for the stored outcome/log directory or native execution. After cloning a template, verify the badge URL uses the new repository ID and confirm it in JSON when an outcome exists.
- **Logs:** central outcomes and logs live on the original repository's `workflow-outcomes` branch under `runs/<run-id>/<attempt>/` (primary) or `runs/1504479950/<run-id>/<attempt>/` (secondary). Use the JSON or terminal Check Run rather than guessing the path. Concatenate numbered ZIP parts if needed. Local CI logs remain in native Actions. A green hand-off tracker is not a green execution; a pending archive is not missing or failed.
- **Live reporting:** subscribe to the PR (`subscribe_pr_activity`) where available and use [the Worker progress stream](https://github.com/HereLiesAz/workflows/blob/main/docs/WORKFLOW_OUTCOMES.md#live-progress-subscriptions) for run/job lifecycle and archive updates. Reconnect with the last sequence; identify runs by execution repository, run ID and attempt. Never put bearer credentials in URLs. Do not poll, sleep, add a reporting workflow, or dispatch a duplicate run just to get results.
- **Execution:** ordinary CI stays in the target repository; the Worker directly dispatches eligible registered central workflows without a runner-bound gateway. The secondary account is CodeQL-only overflow, not another controller; do not copy central secrets or choose an executor in target workflow requests.
- **How automation works here:** workflows are centralized in `HereLiesAz/workflows` (public; you need no access to it and should not ask for it, everything you need is in this section). The files in `.github/workflows/` are trackers that only hand off. The real source lives in the controller's `registry/<repository-id>/`. A Worker (`workflows.hereliesaz.workers.dev`) receives this repo's webhooks, matches them to the registered triggers and dispatches the shared implementation. Results return as commit statuses and Check Runs on the commit. This repo's own CI (one workflow, the only one allowed to stay local; it reports with the `ci-report` action) runs in this repo, and its progress is on the controller's `ci-status` branch under `repositories/<repository-id>.json`.
- **Rules:** you MUST use the generalized workflows. Do not add a new workflow file here to get new automation: sync rejects an unregistered workflow file, and editing a tracker changes nothing that runs. Do not hard-code a repository name, copy a central secret, or choose an executor. At most one local CI per repository.
- **Setting up or changing a workflow:** submit the capability to `HereLiesAz/workflows` (use its "Generalized workflow submission" issue form, or a PR built from `templates/generalized-workflow.yml`). The workflow must declare `# workflow-policy: generalized-v1` and a generic `# workflow-purpose:`, take a required `target_repository` input, parameterize every repository-specific path, branch, package ID and artifact, declare each secret as `# required-secret: NAME | purpose` (reuse names from `policy/workflow-policy.json#secret_catalog`) and start with a `policy_secret_preflight` job. Scripts and composite actions that belong to this project stay here; the central run checks this repo out at the triggering SHA. After it merges, run "Sync repository workflows" (`sync-repository.yml`) for this repo. Full rules: https://github.com/HereLiesAz/workflows/blob/main/docs/WORKFLOW_POLICY.md and https://github.com/HereLiesAz/workflows/blob/main/docs/REPOSITORY_ONBOARDING.md.
- **Where a failure is:** a central run executes in the controller's Actions (or the overflow `Azcamehere/workflows-overflow`), never here. Read its archived log on `workflow-outcomes` (above) before opening the controller. A failed sync is a `sync-repository` run in the controller.
- **Bots:** summaries and "review unavailable" notices are information, not tasks. Act only on a finding you have verified.
- **Honesty:** if you could not run a check, say so. A pending check is not a passing one.

# Geministrator Agent Guide

This document provides guidance for AI agents working on the Geministrator project.

## Project Overview

Geministrator is an AI-powered development assistant built on a team of collaborative agents. It can deconstruct high-level tasks into a detailed, multi-step execution plan and then execute that plan.

## Architecture

The project is a multi-module Gradle project with the following structure:

-   `:cli`: The core logic of the application, including the `Orchestrator` and the council of agents. It is used as a library by the other modules.
-   `:app_android`: The Android app front-end.
-   `:plugin_android_studio`: The Android Studio plugin front-end.
-   `:plugin_vscode`: The VSCode extension front-end.
-   `:prompts`: Contains the JSON files that define the behavior of the AI agents.

### The Council of Agents

Geministrator operates not as a single monolithic AI, but as a team of specialists with distinct roles, managed by a central `Orchestrator`.

-   **Orchestrator**: Manages the master plan and deploys agents based on a triage assessment.
-   **Manager**: Executes the step-by-step workflow for a single task.
-   **Architect**: Analyzes existing code to provide context.
-   **Researcher**: Scours the web for best practices and documentation.
-   **Designer**: Creates specifications and updates changelogs.
-   **Antagonist**: Critiques plans to find flaws before execution.
-   **Tech Support**: Analyzes merge conflicts and other technical failures.

### `AbstractCommand` and `ExecutionAdapter`

The system uses a set of universal commands called `AbstractCommand`s, defined in `cli/src/main/kotlin/com/hereliesaz/geministrator/common/AbstractCommand.kt`. These commands are the only way the agents can interact with the environment (file system, Git, etc.).

Each front-end (CLI, Android, plugins) has its own implementation of the `ExecutionAdapter` interface, which is responsible for executing the `AbstractCommand`s in that specific environment.

## Development Conventions

### Adding New Features

To add a new feature, you will likely need to:

1.  Add a new `AbstractCommand` to `AbstractCommand.kt`.
2.  Implement the execution of the new command in the relevant `ExecutionAdapter`s (`CliAdapter`, `AndroidExecutionAdapter`, `AndroidStudioAdapter`).
3.  Modify the `Orchestrator` or one of the agents to use the new command.

### `CHANGELOG.md`

The `CHANGELOG.md` file is the source of truth for the project's history and the TODO list for future development. All changes should be reflected in this file. When you are asked to complete a task, you should look for it in the `CHANGELOG.md` TODO list and mark it as complete when you are done.

### Running Tests

The project has unit tests in the `app_android` module. To run them, use the following command from the root of the project:

```bash
./gradlew :app_android:test
```

### Version Catalogs

The project uses a Gradle Version Catalog (`gradle/libs.versions.toml`) to manage dependencies. All dependencies should be added to this file.
