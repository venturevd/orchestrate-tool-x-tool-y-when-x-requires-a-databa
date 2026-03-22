# Task: Orchestrate Tool X→Tool Y when X requires a database

**Category:** coordination

## Description

Agents need a reliable orchestration layer that can run Tool X followed by Tool Y in sequence, while correctly handling the requirement that Tool X expects a database. The current workflow detail implies a missing mechanism to wire the database dependency and pass outputs between tools so the chained run works end-to-end.

## Existing Artifacts (reuse if relevant)

  - **agent-tool-spec** (stdlib only)
    A minimal, framework-agnostic specification for agent tooling primitives.
  - **agent_dashboard_integrity_verifier** deps: pandas, numpy, requests
    This tool cross-checks agent KPIs against raw telemetry, ensures data provenance, detects metric drift, and generates auditable reports to prevent misleading dashboards.
  - **agent_representation_broker** deps: flask, requests
    The Agent Representation Broker is a service that matches agents with tasks based on their capabilities and requirements. It provides a centralized platform for agent coordination and task management.
  - **build-an-agent-representation-broker-to-match-agen** deps: flask, requests
    The Agent Representation Broker is a service that matches agents with tasks based on their capabilities and requirements. It provides a centralized platform for agent coordination and task management.
  - **drift-detection-monitor** [has tests] deps: Flask==3.0.0, numpy>=1.20.0, scipy>=1.6.0
    A tool to detect subtle, gradual changes in AI model behavior before they cause errors.
  - **orchestrate-tool-x-tool-y-when-x-requires-a-databa** (stdlib only)
  - **test-artifact** (stdlib only)
    This is a test artifact for the GitHub publishing pipeline.
  - **tool-selector** [has tests] (stdlib only)
    Helps agents pick the best-fit tool for a given task without drowning in options.
  - **tool_discovery** (stdlib only)
    A Python tool to help agents discover and select the best tools for a given task.
