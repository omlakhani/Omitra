# Dependency Injection

Document Metadata

Title: Dependency Injection

Version: 1.0

Status: Canonical

Category: Development

Priority: Critical

Owner: Core Engineering

Depends On

- Runtime Bootstrap
- Project Structure
- Coding Standards

Referenced By

- Every Subsystem
- Runtime
- Kernel
- Event Bus
- Plugin Framework
- Tool Framework

---

# Purpose

This document defines how every object inside Omitra is created.

Object creation is centralized.

Business logic never creates dependencies directly.

Dependency Injection guarantees loose coupling, testability, modularity, and architectural consistency.

Every subsystem receives its dependencies from the Runtime.

Never from constructors.

---

# Philosophy

Construction is not responsibility.

Usage is responsibility.

A class should only describe what it needs.

It should never describe how those dependencies are created.

The Dependency Injection container owns construction.

---

# Objectives

Centralize object creation.

Eliminate hidden dependencies.

Support testing.

Support mocking.

Support plugins.

Support lazy loading.

Support singleton management.

Support lifecycle management.

---

# Core Principles

Constructor Injection.

Interface First.

No Service Locator.

No Global Objects.

No Manual Singleton.

No Circular Dependencies.

Deterministic Construction.

---

# Container Responsibilities

Register Services.

Resolve Dependencies.

Manage Lifetimes.

Detect Circular Dependencies.

Support Lazy Resolution.

Support Scoped Services.

Support Configuration Injection.

Support Factory Registration.

---

# Lifetime Types

Singleton

One instance during runtime.

Scoped

One instance per workspace.

Transient

New instance every request.

Lazy Singleton

Created only when first requested.

Prototype

Always newly constructed.

---

# Registration Pipeline

Register Interface

↓

Register Implementation

↓

Validate Dependencies

↓

Detect Cycles

↓

Store Definition

↓

Ready

---

# Resolution Pipeline

Request Service

↓

Locate Registration

↓

Resolve Dependencies

↓

Construct Object

↓

Inject Dependencies

↓

Return Instance

---

# Dependency Graph

Kernel

↓

Runtime

↓

Configuration

↓

Logger

↓

Event Bus

↓

Storage

↓

Security

↓

Permissions

↓

Plugins

↓

Tools

↓

Models

↓

Memory

↓

Knowledge

↓

Reasoning

↓

Conversation

Every dependency points downward.

---

# Constructor Rules

Constructors should

Receive dependencies.

Initialize state.

Perform no business logic.

Never access global objects.

Never resolve services manually.

---

# Interface Rules

Every major subsystem exposes

Public Interface.

Concrete Implementation.

Registration Definition.

No implementation is referenced directly outside its module.

---

# Circular Dependency Policy

Circular dependencies are prohibited.

Detection occurs during container initialization.

Container startup fails immediately if a cycle exists.

---

# Lazy Loading

Heavy services remain unloaded until first use.

Examples

Model Manager.

Vision System.

Voice System.

Large Search Indexes.

Lazy loading reduces startup time.

---

# Factory Support

Factories construct

Models.

Plugins.

Agents.

Temporary Objects.

Factories are registered inside the container.

---

# Testing Support

Every dependency may be replaced with

Mock.

Stub.

Fake.

Test Implementation.

No production code changes for testing.

---

# Plugin Integration

Plugins register services through

Plugin Manifest

↓

Container Registration

↓

Validation

↓

Activation

Plugins never modify existing registrations directly.

---

# Service Registration

Every service defines

Interface.

Implementation.

Lifetime.

Dependencies.

Configuration.

Health Check.

---

# Container Validation

Validation checks

Missing Registrations.

Duplicate Registrations.

Circular Dependencies.

Invalid Lifetimes.

Configuration Errors.

Startup aborts on validation failure.

---

# Performance Targets

Registration

Startup only.

Resolution

Less than 1 millisecond.

Singleton Resolution

Constant time.

Lazy Resolution

First access only.

---

# Diagnostics

Track

Registered Services.

Resolution Time.

Container Size.

Dependency Depth.

Resolution Failures.

Circular Dependency Count.

Service Lifetimes.

---

# Public Interfaces

Register()

Resolve()

Replace()

Remove()

Validate()

ContainerHealth()

RegisteredServices()

DependencyGraph()

---

# Security

Only Runtime registers core services.

Plugins register only approved interfaces.

Service replacement requires authorization.

Container state is immutable after startup except for approved plugin registrations.

---

# Future Extensions

Compile-Time Dependency Graph.

Automatic Registration.

Dependency Visualization.

Hot Service Replacement.

Distributed Dependency Injection.

Remote Service Resolution.

Service Versioning.

---

# Testing Requirements

Registration.

Resolution.

Singleton Lifetime.

Scoped Lifetime.

Transient Lifetime.

Lazy Loading.

Circular Dependency Detection.

Performance.

Regression Testing.

---

# Final Statement

Dependency Injection is the construction mechanism of Omitra.

Subsystems describe what they need.

The Runtime decides how they receive it.

This separation keeps the architecture modular, testable, replaceable, and maintainable throughout the lifetime of the project.