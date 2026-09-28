---
name: analyze-repository
description: Deep repository analysis workflow for newly cloned, updated, or unfamiliar codebases. Use on demand when the user asks to "explain the codebase", "run a deep analysis", "analyze this repository", "walk me through this repo", or similar requests that need architecture, directory, dependency, entry point, module, and setup synthesis.
---

# Analyze Repository

## Repository Analysis Workflow

Run a read-only, repo-grounded analysis unless the user explicitly asks for edits. Prefer local files over assumptions, and use fast search commands such as `rg` and `rg --files` before broader inspection.

### 1. Architecture Overview

Scan the repository root and key metadata to identify:

- Primary languages and build systems.
- Frameworks, runtimes, and deployment targets.
- Architectural pattern, such as CLI, service, monolith, layered backend, worker, frontend app, library, infrastructure code, or multi-package workspace.
- The likely domain and runtime boundaries.

Useful starting commands:

```bash
pwd
rg --files -g '!*vendor*' -g '!*node_modules*' -g '!*dist*' -g '!*build*' | sed -n '1,200p'
find . -maxdepth 2 -type f \( -name 'README*' -o -name 'AGENTS.md' -o -name 'Makefile' -o -name 'Dockerfile' -o -name 'docker-compose*' \)
```

### 2. Directory Breakdown

Map important folders and explain their responsibilities. Prioritize directories that contain runtime code, configuration, tests, migrations, infrastructure, generated code, scripts, docs, and packages. Mention omitted or unimportant folders only when their absence matters.

### 3. Core Dependencies

Inspect the relevant manifests for the ecosystem in use:

- JavaScript/TypeScript: `package.json`, lockfiles, workspace files.
- Go: `go.mod`, `go.work`, `tools.go`.
- Python: `pyproject.toml`, `requirements*.txt`, `Pipfile`, `setup.py`.
- Java/Kotlin/Scala: `pom.xml`, `build.gradle*`.
- Rust: `Cargo.toml`, workspace manifests.
- .NET: `*.csproj`, `*.sln`.
- Infrastructure: Pulumi, Terraform, Helm, Kubernetes, Docker, CI files.

List critical third-party libraries and integrations by purpose, not every transitive dependency. Identify databases, queues, RPC clients, web frameworks, testing libraries, cloud providers, observability tools, and code generation tools.

### 4. Data Flow And Entry Points

Find the main entry points and explain how execution or requests move through the system:

- CLI commands, app bootstrap files, HTTP servers, workers, cron jobs, frontend routes, or exported library APIs.
- Configuration loading and environment variables.
- Request, job, event, or data-processing flow across modules.
- Persistence, external service calls, and output boundaries.

Trace files directly before describing flow. If the entry point is ambiguous, state the likely candidates and why.

### 5. Key Modules

Summarize 3-5 of the most vital or complex files. Prefer files that define runtime orchestration, core business logic, interfaces, configuration, persistence, or integration behavior. Include file paths and what each file is responsible for.

### 6. Setup And Execution

Summarize how to run the project locally and validate it:

- Required tools and runtime versions from docs and manifests.
- Install/build/run commands.
- Test and lint commands.
- Configuration files, `.env` examples, secrets expectations, and service dependencies.
- Docker, Compose, Kubernetes, Pulumi, Terraform, or CI workflows when they are part of normal operation.

Do not invent commands. If setup is missing or unclear, say what is documented and what remains uncertain.

### 7. Working And Failure Modes

Summarize the working and failure modes of the services:

- What can we expect when the service is running properly and how can we test it (include curl request, grpc calls, any other command we can use to demonstrate the service is working)
- What are the failure modes: How the service could fail, how can we verify it, what the logical debug process would look like

## Required Output Format

When delivering the analysis, skip conversational filler and use exactly these top-level Markdown headers, in this order:

- 🏗️ **Architecture & Tech Stack**
- 📂 **Directory Map & Logic**
- 🔌 **Dependencies & Integrations**
- ⚙️ **Key Components & Services**
- 🚀 **Getting Started & Execution**

Do not add a preamble, summary header, conclusion header, or different top-level sections. Put all findings under these five headers. Use concise bullets, concrete file paths, and direct evidence from the repository.
