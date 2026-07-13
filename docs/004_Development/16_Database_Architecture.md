# Database Architecture

Document Metadata

Title: Database Architecture

Version: 1.0

Status: Canonical

Category: Development

Priority: Critical

Owner: Core Engineering

Depends On

- Storage Implementation
- Search Implementation
- Security Manager
- Runtime Bootstrap

Referenced By

- Memory System
- Knowledge System
- Workspace Manager
- Conversation System
- Search System
- Backup and Recovery

---

# Purpose

This document defines the physical database architecture used by Omitra.

The database is a persistence mechanism.

It is not the architecture.

The architecture must remain independent from any database implementation.

Every subsystem interacts only through repositories.

Never through SQL.

---

# Philosophy

Normalize where correctness matters.

Denormalize where performance demands.

Store raw information once.

Index aggressively.

Optimize after measurement.

Every schema should evolve safely over decades.

---

# Primary Goals

Consistency.

Scalability.

Deterministic Queries.

Versioned Schemas.

Efficient Search.

Fast Recovery.

Local First.

Future Distributed Support.

---

# Storage Architecture

```
Application

↓

Repositories

↓

Storage Manager

↓

Transaction Manager

↓

SQLite

↓

Disk
```

Future

```
PostgreSQL

↓

Distributed Storage
```

---

# Database Technologies

Primary Database

SQLite

Purpose

Structured persistent storage.

Vector Database

Chroma

Purpose

Embeddings.

Semantic retrieval.

Future Support

PostgreSQL.

Qdrant.

DuckDB.

Object Storage.

---

# Database Separation

The architecture separates

Operational Database.

Vector Database.

Cache.

Logs.

Backups.

Analytics.

Temporary Storage.

Each database has one responsibility.

---

# Core Tables

Configuration

Users

Identity

Workspaces

Projects

Goals

Conversations

Messages

Memories

Knowledge

Knowledge Relationships

Documents

Tasks

Events

Plugins

Models

Tools

Permissions

Logs

Diagnostics

Backups

Every entity owns one table.

---

# Repository Pattern

Every table is accessed through

Repository Interface

↓

Repository Implementation

↓

Storage Manager

↓

Database

Business logic never accesses SQL directly.

---

# Primary Keys

Every entity uses

UUID Version 7

Requirements

Globally unique.

Time sortable.

Immutable.

Primary keys never change.

---

# Relationships

Relationships use

Foreign Keys.

Indexed References.

Knowledge Graph References.

Cascade deletion is prohibited unless explicitly required.

---

# Index Strategy

Indexes exist for

Primary Keys.

Foreign Keys.

Workspace IDs.

Project IDs.

Conversation IDs.

Knowledge IDs.

Memory IDs.

Timestamps.

Embeddings.

Frequently queried fields.

Indexes are benchmark driven.

---

# Transactions

Every write executes inside

Begin

↓

Validate

↓

Execute

↓

Commit

↓

Publish Event

Failure

↓

Rollback

Transactions remain atomic.

---

# Schema Versioning

Every schema stores

Version.

Migration Number.

Creation Date.

Last Updated.

Compatibility Level.

Schema evolution is incremental.

---

# Migration Strategy

Application Startup

↓

Read Current Version

↓

Read Target Version

↓

Execute Pending Migrations

↓

Validate

↓

Continue Startup

Failed migrations stop startup.

---

# Soft Deletes

Deletion policy

Soft Delete by default.

Hard Delete only for

Temporary Cache.

Generated Files.

Expired Sessions.

Recovery remains possible.

---

# Data Retention

Permanent

Identity.

Knowledge.

Projects.

Workspaces.

Temporary

Caches.

Sessions.

Execution Queues.

Retention policies remain configurable.

---

# Concurrency

Unlimited Reads.

Transactional Writes.

Optimistic Locking where appropriate.

Minimal Lock Duration.

Deadlock prevention by design.

---

# Encryption

Encrypted Tables

Identity.

Secrets.

Credentials.

Private Memories.

Personal Conversations.

Workspace Secrets.

Encryption occurs before persistence.

---

# Backup Compatibility

Every schema supports

Incremental Backup.

Full Backup.

Point-in-Time Recovery.

Schema Migration Recovery.

Database portability is mandatory.

---

# Performance Targets

Primary Key Lookup

Less than 1 millisecond.

Indexed Query

Less than 5 milliseconds.

Workspace Load

Less than 50 milliseconds.

Conversation Load

Less than 30 milliseconds.

Knowledge Retrieval

Less than 20 milliseconds.

Migration

Measured during startup only.

---

# Monitoring

Database Size.

Table Growth.

Index Efficiency.

Query Latency.

Transaction Count.

Rollback Count.

Connection Count.

Storage Growth.

Fragmentation.

---

# Diagnostics

Track

Slow Queries.

Failed Transactions.

Migration Failures.

Constraint Violations.

Storage Health.

Index Utilization.

Database Integrity.

Corruption Detection.

---

# Public Interfaces

DatabaseManager

MigrationManager

RepositoryFactory

TransactionManager

IntegrityChecker

BackupProvider

DatabaseHealth

DatabaseStatistics

---

# Testing Requirements

CRUD Operations.

Transactions.

Migrations.

Rollback.

Foreign Keys.

Indexes.

Performance.

Stress Testing.

Recovery.

Regression Testing.

---

# Future Evolution

Distributed SQL.

Multi Database Clusters.

Automatic Partitioning.

Replication.

Read Replicas.

Sharding.

Cloud Synchronization.

Temporal Databases.

Hybrid Storage.

---

# Final Statement

The Database Architecture provides durable persistence for Omitra without exposing implementation details to the cognitive architecture.

Repositories isolate business logic.

Storage Manager isolates persistence.

The database remains an implementation detail that serves the architecture, never the other way around.