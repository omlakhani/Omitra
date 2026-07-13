# Git Workflow

Document Metadata

Title: Git Workflow

Version: 1.0

Status: Canonical

Category: Development

Priority: High

Owner: Core Engineering

Depends On

- Implementation Roadmap
- Coding Standards

Referenced By

- Every Contributor
- Every Pull Request
- Every Release
- CI/CD Pipeline

---

# Purpose

This document defines how source code moves from an idea into production.

Git is not only version control.

Git is the permanent engineering history of Omitra.

Every commit should explain why the system evolved.

The repository should tell the complete story of the project.

---

# Philosophy

History is immutable.

Commits are documentation.

Branches are isolation.

Reviews improve architecture.

Releases preserve stability.

No code reaches production without a traceable engineering history.

---

# Repository Model

Primary Repository

```
main
```

Permanent production branch.

Development Repository

```
develop
```

Integration branch.

Feature Branches

```
feature/*
```

One feature.

One branch.

One pull request.

Hotfix Branches

```
hotfix/*
```

Emergency production fixes only.

Release Branches

```
release/*
```

Version stabilization.

Experimental Branches

```
experimental/*
```

Research.

Never merged directly into production.

---

# Branch Hierarchy

```
main
    │
develop
    │
feature/*
    │
hotfix/*
    │
release/*
    │
experimental/*
```

Only approved branches merge upward.

---

# Branch Naming

Feature

```
feature/runtime-bootstrap
```

Bug

```
bugfix/event-dispatch
```

Hotfix

```
hotfix/model-loading
```

Release

```
release/v1.0.0
```

Research

```
experimental/vector-memory
```

---

# Development Workflow

Read Documentation

↓

Create Branch

↓

Implement

↓

Run Tests

↓

Run Lint

↓

Update Documentation

↓

Commit

↓

Push

↓

Pull Request

↓

Review

↓

Merge

↓

Delete Branch

Every feature follows the same lifecycle.

---

# Commit Philosophy

Each commit represents

One logical change.

One engineering decision.

One complete step.

Commits should never mix unrelated work.

---

# Commit Message Format

```
type(scope): summary
```

Examples

```
feat(kernel): implement dependency container

fix(storage): repair transaction rollback

docs(memory): update lifecycle specification

refactor(events): simplify dispatcher

test(search): add semantic retrieval tests
```

---

# Commit Types

```
feat
fix
docs
test
refactor
perf
style
build
ci
chore
security
```

Every commit begins with one of these.

---

# Pull Request Requirements

Architecture respected.

Documentation updated.

Tests passing.

Lint passing.

Static analysis passing.

Performance acceptable.

Security reviewed.

No merge conflicts.

No temporary code.

---

# Code Review Checklist

Architecture compliance.

Specification compliance.

Naming consistency.

Dependency validation.

Error handling.

Logging.

Performance.

Security.

Documentation.

Test coverage.

Code quality has higher priority than merge speed.

---

# Merge Strategy

Feature

↓

Squash Merge

Release

↓

Merge Commit

Hotfix

↓

Fast Forward when appropriate.

Main branch history remains clean.

---

# Protected Branches

Protected

```
main

develop
```

Direct commits prohibited.

Force push prohibited.

History rewriting prohibited.

---

# Tagging Strategy

Examples

```
v0.1.0

v0.5.0

v1.0.0

v1.1.0

v2.0.0
```

Every release receives a permanent Git tag.

---

# Semantic Versioning

```
MAJOR.MINOR.PATCH
```

Major

Breaking architecture.

Minor

New functionality.

Patch

Bug fixes.

---

# Release Workflow

Freeze Features

↓

Run Tests

↓

Run Benchmarks

↓

Update Documentation

↓

Create Release Branch

↓

Final Validation

↓

Merge

↓

Tag Release

↓

Deploy

---

# Git Ignore Policy

Ignored

```
__pycache__/

.venv/

.env

logs/

backups/

storage/cache/

storage/temp/

dist/

build/

*.pyc

*.log
```

Generated artifacts never enter version control.

---

# Binary Files

Models.

Datasets.

Large Assets.

Use Git LFS.

Source repository remains lightweight.

---

# Documentation Policy

Every architectural change requires

Documentation update.

Specification update.

Architecture review.

Git commit.

Documentation and implementation remain synchronized.

---

# Rollback Policy

Every release must support

Git Revert.

Tag Checkout.

Rollback Documentation.

Rollback Validation.

Recovery Procedures.

Rollback capability is mandatory.

---

# CI Requirements

Every push executes

Formatting.

Linting.

Static Analysis.

Unit Tests.

Integration Tests.

Security Checks.

Performance Smoke Tests.

Failure blocks merging.

---

# Repository Health

Continuously monitor

Branch Count.

Open Pull Requests.

Merge Time.

Failed Builds.

Coverage.

Technical Debt.

Release Frequency.

Repository Size.

---

# Forbidden Practices

Direct commits to main.

Force push.

History rewriting.

Large unrelated commits.

Temporary debug commits.

Broken builds.

Unreviewed merges.

Disabled tests.

Commented production code.

Credentials inside repository.

---

# Future Expansion

Multiple repositories.

Internal packages.

Shared libraries.

Private plugin repositories.

Model repositories.

Distributed development.

Enterprise workflow.

---

# Final Statement

Git is the permanent memory of Omitra's engineering process.

Every commit should make the architecture clearer.

Every branch should reduce risk.

Every merge should improve the system.

The repository should become a complete historical record of how Omitra evolved from an idea into a cognitive operating system.