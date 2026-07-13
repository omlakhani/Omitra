# Context Manager

Document Metadata

Title: Context Manager

Version: 1.0

Status: Canonical

Category: Specification

Priority: Absolute

Owner: Cognition

Depends On

- System Overview
- Runtime
- State Manager
- Event Bus

Referenced By

- Attention System
- Working Memory
- Reasoning Engine
- Planner
- Conversation System
- Identity System

---

# Purpose

The Context Manager is responsible for constructing Omitra's current understanding of reality.

Raw information alone has no meaning.

Context transforms information into understanding.

Every cognitive subsystem reasons from context rather than isolated observations.

---

# Philosophy

Information answers what happened.

Context answers why it matters.

Reasoning without context produces shallow intelligence.

The quality of Omitra is directly proportional to the quality of its contextual understanding.

---

# Responsibilities

Collect Relevant Information.

Build Execution Context.

Maintain Active Context.

Rank Context Importance.

Merge Context Sources.

Remove Irrelevant Context.

Track Context Evolution.

Publish Context Updates.

Support Context Retrieval.

Maintain Context Consistency.

---

# Non Responsibilities

Reasoning.

Planning.

Learning.

Reflection.

Knowledge Storage.

Identity Formation.

Task Execution.

Scheduling.

Permission Decisions.

---

# Sources of Context

Conversation.

Working Memory.

Identity.

Knowledge Graph.

Projects.

Workspace.

Calendar.

Current Goal.

Recent Decisions.

System State.

Open Applications.

Browser.

Terminal.

Filesystem.

External APIs.

Environment.

---

# Context Layers

Immediate Context.

↓

Session Context.

↓

Workspace Context.

↓

Project Context.

↓

Personal Context.

↓

Historical Context.

↓

Global Context.

Higher layers change more slowly.

Lower layers change continuously.

---

# Context Object

Every context contains

Context ID

Context Type

Priority

Owner

Creation Time

Expiration Time

Dependencies

Confidence

Source List

Relationships

Version

Lifecycle State

---

# Context Lifecycle

Created

↓

Validated

↓

Merged

↓

Active

↓

Updated

↓

Archived

↓

Expired

---

# Context Construction

Collect Signals

↓

Validate

↓

Rank Importance

↓

Merge

↓

Remove Noise

↓

Generate Context

↓

Publish Context Event

---

# Context Rules

Every context has an owner.

Context is temporary unless promoted.

Context is observable.

Context never modifies source information.

Context may be reconstructed.

---

# Context Prioritization

Priority depends upon

Current Goal.

User Focus.

Time Sensitivity.

Project Relevance.

Conversation.

Identity.

Risk.

Urgency.

Novelty.

Confidence.

---

# Context Expiration

Context expires when

Task completes.

Session ends.

Workspace changes.

User focus changes.

Expiration time reached.

Higher priority context replaces it.

Expired context is archived before removal.

---

# Context Relationships

Context may reference

Goals.

Projects.

Knowledge.

Memories.

People.

Files.

Tasks.

Events.

Relationships are directional.

Circular relationships are discouraged.

---

# Context Events

ContextCreated

ContextUpdated

ContextMerged

ContextExpired

ContextArchived

ContextRestored

ContextInvalidated

---

# Failure Handling

Context Failure

↓

Discard Invalid Context

↓

Reconstruct

↓

Publish Failure Event

↓

Continue Operation

Context corruption must never propagate to reasoning.

---

# Monitoring

Active Context Count.

Average Context Lifetime.

Merge Count.

Expiration Count.

Reconstruction Count.

Context Retrieval Time.

Context Confidence.

Context Size.

---

# Public Interfaces

CreateContext()

UpdateContext()

MergeContext()

ExpireContext()

CurrentContext()

ContextHistory()

ContextRelationships()

InvalidateContext()

---

# Security

Context inherits permissions from its source.

Sensitive context remains protected.

Private context is never exposed without authorization.

Every context access is auditable.

---

# Performance Requirements

Context generation should remain lightweight.

Context retrieval should be low latency.

Context updates should avoid unnecessary recomputation.

Context rebuilding should be incremental whenever possible.

---

# Future Extensions

Hierarchical Context.

Predictive Context.

Cross Device Context.

Spatial Context.

Collaborative Context.

Semantic Context Compression.

Adaptive Context Prioritization.

---

# Testing Requirements

Context Creation.

Context Merging.

Priority Resolution.

Expiration.

Reconstruction.

Relationship Integrity.

Performance.

Stress Testing.

Security.

---

# Final Statement

Context is the present understanding of reality.

Without context, intelligence becomes pattern matching.

Every reasoning process inside Omitra begins with context.

The Context Manager ensures the system always understands not only what is happening, but why it matters.
