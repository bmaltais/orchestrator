# Orchestrator Implementation Plan

## Overview

Multi-agent orchestration system running in a k3s cluster. Receives human-initiated requests, decomposes them into tasks, routes them to capable agents (Claude, Hermes, Pi.dev), monitors execution in real-time, and returns work via GitHub PRs.

## Architecture

### Components

1. **Orchestrator** (central controller)
   - Receives human requests
   - Decomposes requests into tasks using LLM
   - Routes tasks to agents based on capability profiles
   - Monitors execution via bidirectional chat
   - Reviews results via retro analysis
   - Assigns models dynamically via LiteLLM

2. **Agent Runner** (programmatic wrapper, not LLM-aware)
   - Executes LLM calls
   - Manages files, commands, and git operations
   - Pushes structured events to Observation Service
   - Subscribes to chat channel for orchestrator directives
   - Creates GitHub PRs for each task

3. **Observation Service** (persistent k3s service)
   - Receives structured events from agents
   - Stores in queryable database (SQLite initially)
   - Exposes API for orchestrator to query logs
   - Supports retro analysis queries

4. **Redis Streams** (message broker)
   - Powers bidirectional chat between orchestrator and agents
   - Orchestrator publishes tasks, agent acknowledges
   - Agent publishes progress, orchestrator monitors
   - Orchestrator can send intervention messages mid-task

5. **LiteLLM Gateway** (existing k3s service)
   - Routes tasks to appropriate models dynamically
   - Orchestrator scores tasks by complexity
   - Assigns models based on task requirements and cost

### Data Flow

```
Human Request → Orchestrator → Task Decomposition → Task Routing
                                                      ↓
Agent Job Created → Agent Runner → LLM Calls → File Changes → PR Creation
              ↓                              ↑
      Redis Streams (chat)           Observation Service (session log)
              ↓                              ↑
      Orchestrator Monitor ←──── Query API ←─┘
```

## Core Decisions

### Trigger: Human-Initiated
Users request features via chat or CLI. Orchestrator handles decomposition and execution.

### Decomposition: LLM-Driven with Constraints
Orchestrator calls LLM to break requests into discrete tasks. Capability constraints prevent misrouting.

### Routing: Capability Profiles + Retro Analysis
- Static profiles define agent capabilities (e.g., Claude: "backend, API, infra")
- Retro analysis refines profiles based on historical performance
- Dynamic scoring assigns optimal models via LiteLLM

### Work Return: One PR Per Task
- Each task produces one GitHub PR
- Clean attribution for retro analysis
- Agents create branches, commit changes, open PRs

### Deployment: Ephemeral K8s Jobs
- Each task runs in a disposable K8s Job
- No state leakage between tasks
- Easy to scale and monitor
- "No approval" mode baked into pod config

### Coordination: Bidirectional Chat (Level 2)
- Redis Streams powers real-time communication
- Orchestrator can intervene mid-task
- Designed for Level 3 (multi-agent collaboration) in future
- Pull-based lifecycle: orchestrator owns task lifecycle

### Intervention: Active Monitor
- Automated rules detect problematic patterns
- Examples: agent retries same file 3 times, agent output shows confusion
- Interventions are programmatic, not human-dependent
- Keeps "no approval" constraint intact

### Model Assignment: Dynamic Scoring
- Orchestrator scores tasks by complexity
- Assigns models based on requirements (cost vs capability)
- Learns from retro analysis which models work best for which task types

### Logging: Structured Session Logs
- Agent Runner pushes typed events to Observation Service
- Events include: file changes, commands, errors, timing
- LLM is unaware of observation service
- Programmatic runner handles all logging

### Event Schema: Rich Events
- Each event has: type, timestamp, task_id, agent_id, message, metadata
- Metadata includes: file paths, command output, error traces, timing
- Balances context vs storage overhead
- Enables retro analysis queries (e.g., "show all errors for task type X")

### Authentication: Short-Lived Tokens
- Orchestrator acts as Keymaster holding GitHub App Private Key
- Generates short-lived Install Access Tokens per task/job
- Injects token into agent's K8s Job as a Secret
- Token expires after job completes (hours max)
- PAT fallback available if App not configured
- Ensures agents never hold long-lived credentials

### Merge Strategy: Dynamic Expert Assignment
- Orchestrator assesses merge complexity (file count, conflict density, coupling)
- Assigns Merge Expert with appropriate persona:
  - **Integrator**: Simple merges, standard workflow
  - **Diplomat**: Moderate complexity, preserve intent of both PRs
  - **Architect**: High complexity, structural changes, prioritize stability
- Orchestrator can escalate unresolved conflicts to Human (rare)

### Orchestrator Persona: The Project Manager
- Orchestrator adopts a specific persona (e.g., "Senior Tech Lead")
- Communicates with agents using this persona
- Maintains neutrality while guiding the workflow
- Persona influences how it decomposes tasks and resolves conflicts

### Skill Validation: Generate & Validate
- When Orchestrator generates a new skill, it must validate it before use
- Validation: Run a small test task using the new skill
- If test passes: Skill is published to `skillpack` repo
- If test fails: Discard skill, retry with different approach
- Ensures new skills are functional before they affect production tasks

### Skill Management: Runtime Download
- Base image includes `skillpack` CLI
- Orchestrator specifies required skills in task definition
- Agent downloads skills at startup using skillpack commands
- Cached versions used if unchanged since last run
- Skills are immutable during execution

### Skill Improvement: Post-Run Analysis
- Agents do NOT improve skills themselves
- Orchestrator observes agent interactions/logs post-run
- Detects patterns: repeated errors, confusion, inefficiency
- Triggers `improve-skill` workflow on affected skills
- Generates PR to skills repo with improvements
- Merges if CI passes (no human approval needed)

### Skill Improvement Triggers
- **Threshold-based**: N failures/confusion events on same skill → trigger improvement
- **Pattern-based**: Specific log patterns (retries, contradictions, clarifications) → trigger improvement
- **User-triggered**: User can request skill improvement via prompt (e.g., "the DB skill keeps failing on migrations")
- All improvements generate PRs, merge if CI passes

### Peer Review: Multi-Model Validation
- Before handoff/completion, Orchestrator assigns a **different model** to review the work
- Agent B checks out branch, runs tests, reviews code against requirements
- Reviews bring different perspectives/strengths (e.g., Claude for architecture, Hermes for Python)
- Feedback posted to PR for next agent to pickup
- Ensures quality gate before proceeding

### Loop Safeguards: Hard Limit + Final Arbiter
- **Hard Loop Limit**: Max 3 review-fix cycles per task
- **Final Arbiter**: After N cycles, Orchestrator calls a stronger model (e.g., Opus) for binding decision
- Prevents infinite loops while maintaining autonomous operation
- Rarely triggered, but ensures system progress

### Error Handling: Hybrid Strategy
- Simple errors (typo, import error) → Agent retries automatically (up to N times)
- Complex errors (architectural mismatch, conflicting reqs) → Escalates to Orchestrator
- Orchestrator decides: retry, reassign, or escalate to human (rare)
- Prevents infinite loops while maintaining autonomy

## Implementation Phases

### Phase 1: Foundation (Week 1-2)
- Set up k3s cluster with Redis and LiteLLM
- Implement Observation Service with SQLite backend
- Create basic Orchestrator CLI for human requests
- Implement task decomposition logic

### Phase 2: Agent Framework (Week 3-4)
- Build Agent Runner template (language-agnostic)
- Implement structured event pushing to Observation Service
- Set up Redis Streams chat integration
- Create GitHub PR workflow

### Phase 3: Integration (Week 5-6)
- Connect Orchestrator to Agent Runner via Redis
- Implement dynamic model assignment via LiteLLM
- Build capability profile system
- Test end-to-end workflow with sample tasks

### Phase 4: Intelligence (Week 7-8)
- Implement Active Monitor rules
- Build retro analysis engine
- Connect retro results to capability profile updates
- Optimize routing based on historical data

### Phase 5: Polish (Week 9+)
- Add Level 3 multi-agent collaboration support
- Improve retro analysis granularity
- Add dashboard/monitoring
- Documentation and examples

### Key Constraints

- **No human approval**: Orchestrator handles all ambiguity and errors autonomously
- **No LLM logging**: Agent Runner handles all structured logging, not the LLM
- **Ephemeral by default**: Agents run in disposable K8s Jobs
- **One PR per task**: Clean attribution, easy retro analysis
- **Bidirectional chat**: Real-time monitoring and intervention possible

### Configuration: Centralized YAML Config
- File: `~/.orchestrator/config.yaml`
- Three sections:
  1. **Infrastructure**: k3s URL, Redis URL, LiteLLM endpoint, GitHub App credentials
  2. **Behavioral**: Personas, loop limits, retry limits, routing rules
  3. **User**: Default agent, default model, skill repo URL
- Secrets stored separately (e.g., `.env` or K8s Secrets)
- Behavioral rules can be overridden per-task

## Success Metrics

- Task completion rate (PRs merged vs created)
- Average time per task
- Retro analysis accuracy (does routing improve over time?)
- Agent quality scores (post-mortem grading)
- Human approval rate (should be near 100% due to autonomous handling)
