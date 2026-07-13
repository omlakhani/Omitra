# Technology Stack

Document Metadata

Title: Technology Stack

Version: 1.0

Status: Canonical

Category: Development

Priority: Absolute

Owner: Core Engineering

Depends On

- Implementation Roadmap
- Project Structure

Referenced By

- Every Module
- Every Build
- Every Deployment
- Every Developer

---

# Purpose

This document defines every major technology used inside Omitra.

Technology choices are architectural decisions.

Every dependency must justify its existence.

The objective is longevity.

Not trend following.

---

# Engineering Philosophy

Choose mature technologies.

Prefer open standards.

Prefer local execution.

Prefer maintainability over novelty.

Every dependency increases long-term maintenance cost.

The smallest stack that satisfies the architecture wins.

---

# Core Programming Language

Python

Reason

Rapid development.

Large AI ecosystem.

Excellent tooling.

Cross platform.

Strong community.

Easy interoperability.

Future compatibility.

Python Version

3.12+

---

# Package Management

uv

Reason

Extremely fast.

Reliable dependency resolution.

Lock file support.

Virtual environment management.

Reproducible builds.

---

# Project Configuration

pyproject.toml

Reason

Modern Python standard.

Single configuration source.

PEP compliant.

---

# Dependency Management

uv.lock

Requirements

Development dependencies separated.

Production dependencies minimized.

Pinned versions.

Deterministic builds.

---

# Runtime

Python

Asyncio

Reason

High concurrency.

Native async support.

Low overhead.

Scalable event driven architecture.

---

# AI Framework

Ollama

Reason

Local inference.

Model independence.

Offline execution.

Simple API.

Production stability.

---

# Primary Language Models

Llama 3

Qwen

DeepSeek

Mistral

Gemma

Phi

Architecture must remain provider independent.

---

# Embedding Models

BGE

Nomic

Jina

Sentence Transformers

Embeddings remain replaceable.

---

# Speech Recognition

Whisper

Reason

Offline.

High accuracy.

Multiple languages.

---

# Speech Synthesis

Piper

Edge TTS

XTTS

Architecture supports multiple providers.

---

# Vision Models

Florence

Qwen VL

LLaVA

Architecture separates vision providers from cognition.

---

# Database

SQLite

Purpose

Primary local database.

Reason

Reliable.

Portable.

Zero configuration.

Future support

PostgreSQL.

---

# Vector Database

Chroma

Reason

Local.

Simple.

Python native.

Future compatibility

Qdrant.

Milvus.

FAISS.

---

# Knowledge Storage

SQLite

Markdown

JSON

Embeddings

Knowledge remains portable.

---

# Configuration

YAML

TOML

Environment Variables

Reason

Human readable.

Version controllable.

Portable.

---

# API Layer

FastAPI

Reason

High performance.

Automatic documentation.

Type validation.

Async support.

Future ready.

---

# Data Validation

Pydantic

Reason

Strict schemas.

Serialization.

Validation.

Developer productivity.

---

# Dependency Injection

Dependency Injector

or

Custom DI Container

Final decision depends upon implementation benchmarks.

---

# Event System

Native Event Bus

Reason

Custom architecture.

Loose coupling.

Deterministic behavior.

No external dependency.

---

# Logging

structlog

Python logging

Reason

Structured logs.

JSON support.

Production ready.

---

# Testing

pytest

pytest-asyncio

pytest-benchmark

pytest-cov

Reason

Industry standard.

---

# Static Analysis

ruff

mypy

Reason

Fast.

Strict.

Reliable.

---

# Formatting

ruff format

Reason

Single tool.

Fast execution.

Minimal configuration.

---

# Documentation

Markdown

Mermaid

MkDocs

Future

Automatic documentation generation.

---

# Desktop Automation

Playwright

PyAutoGUI

Accessibility APIs

Win32 APIs

Architecture supports multiple automation providers.

---

# Browser Automation

Playwright

Reason

Reliable.

Modern.

Cross browser.

---

# File Processing

PyPDF

python-docx

openpyxl

Pillow

ffmpeg

MoviePy

Architecture remains modular.

---

# Networking

httpx

websockets

Reason

Async.

Reliable.

Production ready.

---

# Security

cryptography

keyring

bcrypt

Reason

Modern encryption.

Secure credential storage.

---

# Build System

uv

Python

GitHub Actions

Docker

Future

PyInstaller

---

# Containerization

Docker

Docker Compose

Purpose

Development.

Testing.

Deployment.

---

# Operating Systems

Windows

Linux

macOS

Architecture remains platform independent.

---

# IDE

VS Code

Cursor

Future support

JetBrains IDEs.

---

# Version Control

Git

GitHub

Git LFS

For large models and assets.

---

# CI/CD

GitHub Actions

Future

Self hosted runners.

---

# Monitoring

Prometheus compatible metrics.

Structured logs.

Health endpoints.

Custom diagnostics.

---

# Development Tools

Task Runner

Make

PowerShell

Bash

Python scripts

Automation remains platform independent.

---

# Future Technologies

Rust extensions.

CUDA acceleration.

ONNX Runtime.

TensorRT.

Distributed inference.

Multi GPU scheduling.

Robotics integration.

None of these are required for Version 1.

---

# Technology Selection Rules

Every dependency must satisfy

Actively maintained.

Open source.

Production ready.

Cross platform.

Well documented.

Replaceable.

Minimal.

Dependencies failing these requirements are rejected.

---

# Forbidden Technologies

Closed AI APIs as core dependencies.

Vendor locked storage.

Framework specific architecture.

Experimental production libraries.

Unmaintained packages.

Technology choices based only on popularity.

---

# Upgrade Policy

Major upgrades require

Compatibility review.

Performance benchmark.

Regression testing.

Architecture review.

Documentation update.

No dependency upgrades occur without measurable benefit.

---

# Final Statement

The technology stack exists to serve the architecture.

The architecture must never change because a library changes.

Every technology is replaceable.

The architecture is not.