# Orchestrator

Multi-agent orchestration system running in a k3s cluster. Decomposes human-initiated tasks, routes them to capable agents (Claude, Hermes, Pi.dev), monitors execution in real-time, and returns work via GitHub PRs.

## Core Concepts

**Orchestrator**: The central controller that receives human requests, decomposes them into tasks, routes tasks to agents, monitors execution, and reviews results.

**Agent**: An ephemeral AI assistant (Claude, Hermes, or Pi.dev) that executes a single task in an isolated K8s Job. Agents stream logs and progress to the Observation Service.

**Task**: A discrete unit of work derived from decomposing a human request. Each task produces one GitHub PR.

**Capability Profile**: A declaration of what an agent can do (e.g., Claude: "backend, API, infra"; Hermes: "Python, ML, scripting"). Used for initial task routing.

**Retro Analysis**: Post-task evaluation of agent performance. The orchestrator reviews PR diffs + agent logs to grade quality, which feeds back into routing profiles.

**Observation Service**: A persistent service in k3s that collects agent logs in real-time. Provides an API for the orchestrator to query logs during and after task execution.

**Active Monitor**: The orchestrator's intervention strategy. Automated rules detect problematic patterns (e.g., agent retries same file 3 times, agent output shows confusion) and trigger corrective action without human involvement.

## Relationships

- A **Human Request** decomposes into one or more **Tasks**
- Each **Task** is routed to one **Agent** based on capability profiles
- Each **Agent** runs in an ephemeral **K8s Job** and streams logs to the **Observation Service**
- Each **Task** produces one **GitHub PR**
- **Retro Analysis** evaluates each **Task** outcome and updates **Capability Profiles**

## Architecture Principles

- **Ephemeral by default**: Agents run in disposable K8s Jobs. No state leakage between tasks.
- **Bidirectional chat**: Orchestrator and agents communicate via a message broker (Level 2, designed for Level 3). Enables live monitoring and intervention.
- **Pull-based lifecycle**: Orchestrator owns the task lifecycle. Creates jobs, waits for completion, queries results.
- **No human approval**: The orchestrator handles ambiguity and errors autonomously. Humans only see final PRs.
- **Learning system**: Retro analysis continuously improves routing accuracy.

## Terminology Clarifications

- **Agent**: Refers to the AI model + execution environment (e.g., "Claude agent" means Claude model running in a K8s Job). Not a persistent service.
- **Task**: Not a feature. A feature decomposes into multiple tasks. Each task is atomic and produces one PR.
- **Capability Profile**: Not a hard constraint. Profiles guide routing; retro analysis refines them. Agents can be reassigned mid-task if the orchestrator detects struggling.
- **Observation Service**: Not just a log dump. Logs are streamed, categorized, and indexed. Orchestrator queries them for both live monitoring and post-mortem analysis.

## Flagged Ambiguities

- "Agent" sometimes means the AI model, sometimes the execution container. Resolved: "agent" = model + container. The container is ephemeral; the model identity is declared in the capability profile.
- "Task" vs "Feature". Resolved: features are decomposed by the orchestrator into tasks. Users request features; the system works in tasks.
