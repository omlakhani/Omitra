# Coding Standards

Document Metadata

Title: Coding Standards

Version: 1.0

Status: Canonical

Category: Development

Priority: Absolute

Owner: Core Engineering

Depends On

- Implementation Roadmap
- Project Structure
- Technology Stack

Referenced By

- Every Source File
- Every Pull Request
- Every Code Review
- Every Release

---

# Purpose

This document defines the engineering standards for every line of code written inside Omitra.

These standards are mandatory.

Personal coding style does not exist inside the project.

The codebase should appear as though it was written by one engineer.

---

# Philosophy

Readable code survives.

Clever code dies.

Architecture is permanent.

Implementation changes.

Code should optimize for understanding before optimization.

Future maintenance has higher priority than short-term speed.

---

# Core Rules

Correctness before performance.

Architecture before implementation.

Readability before cleverness.

Explicit before implicit.

Composition before inheritance.

Interfaces before implementations.

Events before coupling.

Configuration before hardcoding.

Testing before merging.

Documentation before release.

---

# File Size

Preferred

Less than 400 lines.

Maximum

800 lines.

Large files should be divided into smaller modules.

---

# Function Size

Preferred

10 to 30 lines.

Maximum

60 lines.

Functions exceeding this limit should be decomposed.

---

# Function Rules

One responsibility.

One abstraction level.

One clear purpose.

Minimal parameters.

Return predictable results.

No hidden side effects.

---

# Class Rules

One responsibility.

Constructor performs initialization only.

No business logic inside constructors.

Private state remains protected.

Public API remains minimal.

Inheritance should remain rare.

---

# Module Rules

Each module owns one subsystem.

No cross-module business logic.

Modules communicate through

Interfaces.

Events.

Dependency Injection.

Never through implementation details.

---

# Naming Rules

Classes

PascalCase

Example

ConversationManager

Functions

snake_case

Example

load_workspace()

Variables

snake_case

Constants

UPPER_CASE

Private Members

_prefix

Enums

PascalCase

Exceptions

End with

Error

Interfaces

Begin with

I

Only when true abstraction exists.

---

# Import Rules

Standard Library

↓

Third Party

↓

Internal Modules

Imports remain alphabetically ordered.

Wildcard imports are prohibited.

Relative imports are prohibited.

---

# Type Hints

Every public function includes

Parameter types.

Return types.

Generic types.

Optional values.

Type hints are mandatory.

---

# Docstrings

Every public

Class.

Function.

Interface.

Exception.

Must include

Purpose.

Arguments.

Returns.

Raises.

Examples when necessary.

Google style docstrings.

---

# Comments

Comments explain

Why.

Never

What.

Code should explain itself.

Dead comments are prohibited.

Commented-out code is prohibited.

---

# Error Handling

Never ignore exceptions.

Never use bare except.

Catch specific exceptions.

Log every unexpected failure.

Recover whenever possible.

Crash only when recovery is impossible.

---

# Logging

Every important operation logs

Start.

Completion.

Failure.

Performance.

Context.

Logs remain structured.

Never print to console in production.

---

# Configuration

Hardcoded values are prohibited.

Everything configurable belongs inside

Configuration.

Environment Variables.

Constants.

---

# Magic Numbers

Magic numbers are prohibited.

Replace with

Named constants.

Configuration values.

Enumerations.

---

# Asynchronous Code

Use async only when

I/O exists.

Parallelism improves performance.

Never use async without measurable benefit.

---

# Dependency Injection

Subsystems never instantiate dependencies directly.

Construction belongs to the Dependency Injection container.

---

# State Management

Global mutable state is prohibited.

Shared state requires synchronization.

State transitions remain explicit.

---

# Event Rules

Events describe completed actions.

Events remain immutable.

Event names use past tense.

Examples

WorkspaceLoaded

ModelSelected

ConversationStarted

---

# Testing Rules

Every public method.

Every service.

Every manager.

Every interface.

Requires automated tests.

Bug fixes require regression tests.

---

# Security Rules

Never store secrets in source code.

Never commit credentials.

Never log sensitive data.

Always validate external input.

Always verify permissions.

---

# Performance Rules

Measure before optimizing.

Benchmark changes.

Avoid premature optimization.

Optimize bottlenecks only.

---

# Code Review Checklist

Architecture respected.

Naming consistent.

Tests included.

Logging included.

Documentation updated.

Performance acceptable.

Security reviewed.

No duplicated logic.

No dead code.

No unnecessary complexity.

---

# Forbidden Practices

God classes.

Circular dependencies.

Hidden globals.

Deep inheritance.

Long parameter lists.

Copy-paste programming.

Business logic inside utilities.

Business logic inside controllers.

Silent failures.

Unchecked exceptions.

Unused code.

---

# Refactoring Policy

Refactoring must

Preserve behavior.

Improve readability.

Reduce complexity.

Maintain test coverage.

Update documentation.

Refactoring without tests is prohibited.

---

# Complexity Limits

Cyclomatic complexity

Preferred

Below 10.

Maximum

15.

Functions exceeding this limit require redesign.

---

# Architecture Compliance

Every implementation must trace back to

Specification.

Architecture.

Development documentation.

If implementation contradicts architecture,

architecture is reviewed first.

Not the code.

---

# Final Statement

Coding standards exist to eliminate inconsistency.

Every engineer.

Every AI agent.

Every contributor.

Should produce code that appears to originate from one disciplined engineering process.

Consistency compounds.

Technical debt does not.