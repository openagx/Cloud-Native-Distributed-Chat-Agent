# Cloud Native Distributed Chat Agent

A production-shaped reference for an agent-native, cloud-native distributed chat system.

This repository defines a federated chat-agent control plane where chat is not only messages. Chat is a governed operational surface for identity, routing, memory, policy, observability, and agent-to-agent work.

## Positioning

**Cloud Native Distributed Chat Agent** is a reference architecture for building chat systems that can run locally, at the edge, or on Kubernetes while preserving governance and portability.

It is designed around these primitives:

- **Identity**: every human, service, and agent must have a durable identity.
- **Session**: conversation is stateful, auditable, and resumable.
- **Message**: every message has origin, timestamp, policy context, and trace context.
- **Agent**: an agent is an accountable operator of tools, not an uncontrolled replacement for the platform.
- **Policy**: every action is evaluated before execution.
- **Memory**: memory is explicit, scoped, governed, and revocable.
- **Runtime**: execution is observable, replayable, and portable.

## Architecture

```text
Client / UI
   |
API Gateway
   |
Chat Control Plane
   |-- Identity Adapter
   |-- Policy Engine
   |-- Agent Router
   |-- Memory Adapter
   |-- Tool Adapter
   |-- Trace Adapter
   |
Distributed Runtime
   |-- Local runner
   |-- Kubernetes runner
   |-- Edge runner
   |
State Layer
   |-- Session store
   |-- Message log
   |-- Agent registry
   |-- Audit log
```

## Repository structure

```text
.
├── README.md
├── docs/
│   ├── architecture.md
│   ├── operating-model.md
│   └── governance.md
├── schema/
│   ├── chat-agent.schema.json
│   └── context.jsonld
├── manifests/
│   └── k8s/
│       ├── namespace.yaml
│       ├── deployment.yaml
│       └── service.yaml
└── examples/
    └── agent-card.json
```

## Deployment targets

- Local development
- Single-node Kubernetes / K3s
- Edge clusters
- Enterprise Kubernetes
- Air-gapped environments

## Non-goals

This is not a random chatbot wrapper. The core concern is governed distributed operation: identity, policy, traceability, and reliable agent execution.

## Status

Initial architecture seed. Implementation can now proceed from the schema and Kubernetes baseline.
