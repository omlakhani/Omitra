# Attention

Document Metadata

Title: Attention

Version: 1.0

Status: Canonical

Category: Research

Priority: Absolute

Owner: Core Research

Referenced By

- Cognitive Model
- Working Memory
- Reasoning
- Planning
- Conversation System
- Agent Runtime

---

# Purpose

This document defines the computational concept of attention used throughout Omitra.

Attention is not concentration.

Attention is the allocation of limited computational resources toward information that maximizes expected utility.

Every intelligent system has finite processing capacity.

Attention determines where that capacity is spent.

---

# Research Question

How should an intelligent system determine what deserves processing at any moment?

---

# Historical Background

Attention has been studied across

Cognitive Psychology.

Neuroscience.

Artificial Intelligence.

Machine Learning.

Classical cognitive architectures viewed attention as a bottleneck.

Modern transformer models introduced attention as a mathematical mechanism for contextual relationships.

Although both use the same term, they solve different problems.

---

# Human Attention

Human attention performs

Filtering.

Prioritization.

Resource allocation.

Goal maintenance.

Distraction suppression.

Context switching.

Humans cannot process every stimulus simultaneously.

Selection is unavoidable.

---

# Computational Attention

A cognitive operating system faces the same limitation.

Available information exceeds available computation.

Attention therefore decides

What enters Working Memory.

What is ignored.

What is postponed.

What is forgotten.

What receives additional reasoning.

Attention is a scheduling mechanism.

---

# Attention vs Transformer Attention

Transformer Attention

Computes relationships between tokens.

Stateless.

Exists only during inference.

Mathematical optimization.

Computational Attention

Operates across the entire cognitive architecture.

Persistent.

Goal driven.

Resource aware.

Controls cognition.

Transformer attention is one algorithm.

Computational attention is an architectural subsystem.

---

# Inputs To Attention

Current Goal.

Identity.

User Request.

Conversation Context.

Working Memory.

Long-Term Memory.

Knowledge Base.

Environment.

System Events.

Active Tasks.

Tool Results.

Available Resources.

---

# Outputs

Selected Context.

Priority Queue.

Focus Objects.

Deferred Tasks.

Ignored Information.

Attention Score.

Reasoning Budget.

Execution Priority.

---

# Attention Lifecycle

Receive Information

↓

Extract Features

↓

Estimate Relevance

↓

Estimate Urgency

↓

Estimate Importance

↓

Allocate Attention

↓

Update Working Memory

↓

Trigger Reasoning

↓

Monitor Results

↓

Reallocate Resources

Attention operates continuously.

---

# Types of Attention

Goal Driven.

Stimulus Driven.

Memory Driven.

Context Driven.

Event Driven.

Reflective.

Predictive.

Emergency.

Different situations activate different strategies.

---

# Priority Factors

Goal Alignment.

Novelty.

Urgency.

Recency.

User Importance.

Emotional Importance.

Task Deadline.

Resource Availability.

Confidence.

Historical Success.

Priority is dynamic.

Not fixed.

---

# Limited Capacity

Attention assumes

Processing is finite.

Memory is finite.

Reasoning is finite.

Time is finite.

Because resources are limited,

selection becomes mandatory.

---

# Relationship With Working Memory

Attention selects.

Working Memory stores.

Without attention,

Working Memory becomes overloaded.

Without Working Memory,

attention has nowhere to place selected information.

The two systems operate together.

---

# Relationship With Reasoning

Reasoning operates only on attended information.

Ignored information cannot influence decisions.

Attention therefore determines

what reasoning becomes possible.

---

# Relationship With Planning

Plans influence attention.

Attention influences plans.

This forms a continuous feedback loop.

Goals modify focus.

Focus modifies execution.

Execution modifies future attention.

---

# Attention Failures

Poor attention produces

Context overload.

Irrelevant reasoning.

Repeated mistakes.

Missed objectives.

Unnecessary computation.

Conversation drift.

Hallucinated priorities.

Attention quality determines cognitive quality.

---

# Engineering Requirements

Attention must

Be deterministic.

Be measurable.

Be explainable.

Be interruptible.

Support prioritization.

Support reallocation.

Support multiple concurrent tasks.

Remain computationally inexpensive.

---

# Omitra's Design Choice

Omitra implements attention as an independent cognitive subsystem.

It is not owned by

The language model.

The conversation manager.

The planner.

The reasoning engine.

Instead,

every subsystem submits candidate information.

The Attention System decides

what enters active cognition.

---

# Why This Design

Advantages

Modular.

Observable.

Replaceable.

Testable.

Scalable.

Independent from language models.

Supports multiple agents.

Supports future distributed cognition.

---

# Limitations

Attention cannot guarantee correctness.

It only determines allocation.

Poor knowledge produces poor reasoning.

Poor reasoning produces poor decisions.

Attention only controls where computation is directed.

---

# Future Research

Adaptive Attention.

Predictive Attention.

Multi-Agent Attention.

Attention Scheduling.

Resource-Aware Attention.

Neural Priority Estimation.

Distributed Attention Systems.

Attention Compression.

---

# References

Daniel Kahneman.

Attention and Effort.

Michael Posner.

Orienting of Attention.

Bernard Baars.

Global Workspace Theory.

John R. Anderson.

ACT-R.

Vaswani et al.

Attention Is All You Need.

Russell and Norvig.

Artificial Intelligence, A Modern Approach.

---

# Final Statement

Attention is the gatekeeper of cognition.

It determines what deserves computation and what does not.

In Omitra, attention is implemented as an explicit architectural subsystem that continuously allocates finite cognitive resources toward the information most relevant to current goals, ensuring scalable, explainable, and efficient intelligence.