# Project Structure

Document Metadata

Title: Project Structure

Version: 1.0

Status: Canonical

Category: Development

Priority: Absolute

Owner: Core Engineering

Depends On

- Implementation Roadmap
- System Overview
- Kernel Architecture

Referenced By

- Every Module
- Every Developer
- Every Build
- Every Deployment

---

# Purpose

This document defines the physical organization of the Omitra codebase.

Architecture describes logical organization.

This document describes directory organization.

Every source file has one correct location.

No module should exist without a defined place inside the project hierarchy.

---

# Philosophy

The filesystem is part of the architecture.

A clean project structure reduces cognitive load.

Directories should communicate responsibility.

Navigation should require no explanation.

Structure should scale for at least ten years of development.

---

# Root Layout

```
Omitra/

docs/

src/

tests/

scripts/

configs/

assets/

plugins/

models/

storage/

logs/

backups/

exports/

examples/

tools/

docker/

.github/

.vscode/

requirements.txt

pyproject.toml

README.md

LICENSE

CHANGELOG.md
```

---

# Source Layout

```
src/

kernel/

runtime/

bootstrap/

config/

events/

logging/

storage/

security/

permissions/

plugins/

tools/

models/

prompts/

memory/

knowledge/

search/

reasoning/

planning/

decision/

execution/

agents/

workspace/

projects/

conversation/

voice/

vision/

desktop/

automation/

diagnostics/

network/

utils/
```

Every directory represents one subsystem.

Subsystems never overlap responsibilities.

---

# Internal Module Layout

Every subsystem follows the same structure.

```
module/

__init__.py

interfaces.py

models.py

services.py

manager.py

registry.py

events.py

exceptions.py

constants.py

config.py

utils.py

tests/
```

Modules remain predictable.

---

# Tests Layout

```
tests/

unit/

integration/

performance/

security/

stress/

regression/

fixtures/

benchmarks/
```

Tests mirror source structure.

---

# Documentation Layout

```
docs/

000_Foundation/

001_Research/

002_Specifications/

003_Architecture/

004_Development/

005_Future/

006_ADRs/
```

Documentation evolves independently from source code.

---

# Configuration Layout

```
configs/

development/

testing/

production/

local/

models/

plugins/

logging/

security/
```

Configuration never resides inside source code.

---

# Models Layout

```
models/

llm/

embeddings/

vision/

speech/

translation/

experimental/
```

Each model family remains isolated.

---

# Plugins Layout

```
plugins/

official/

community/

experimental/

disabled/
```

Plugins are loaded dynamically.

---

# Storage Layout

```
storage/

database/

vectors/

documents/

knowledge/

memory/

cache/

snapshots/
```

Storage engines remain replaceable.

---

# Logs Layout

```
logs/

runtime/

errors/

performance/

security/

models/

plugins/

events/

debug/
```

Logs remain separated by responsibility.

---

# Backup Layout

```
backups/

daily/

weekly/

manual/

snapshots/

emergency/
```

Recovery should never depend upon one backup source.

---

# Assets Layout

```
assets/

images/

icons/

audio/

voices/

themes/

branding/
```

Assets never mix with executable code.

---

# Scripts Layout

```
scripts/

bootstrap/

build/

deploy/

maintenance/

migration/

benchmark/

utilities/
```

Scripts are automation.

Not application logic.

---

# Naming Rules

Directories use

lowercase.

Words separated by underscores only when required.

Python files use

snake_case.

Classes use

PascalCase.

Functions use

snake_case.

Constants use

UPPER_CASE.

Events use

PastTenseEvent naming.

Interfaces begin with

I

only when abstraction is required.

---

# Dependency Rules

Outer layers never reference inner implementation.

Dependencies point inward.

Shared utilities remain isolated.

Circular imports are prohibited.

Relative imports are prohibited.

---

# Module Ownership

Each directory owns

its interfaces.

its models.

its services.

its events.

its tests.

No directory modifies another directory directly.

---

# Generated Files

Generated content belongs in

```
generated/
```

Generated files are never edited manually.

---

# Temporary Files

Temporary runtime data belongs in

```
temp/
```

Temporary files are automatically cleaned.

---

# Build Outputs

Compiled artifacts belong in

```
dist/
```

Build output never mixes with source.

---

# Forbidden Practices

No business logic inside

utils.

No global state.

No circular imports.

No duplicated modules.

No mixed responsibilities.

No hidden dependencies.

---

# Scalability

The structure should support

Multiple developers.

Multiple AI agents.

Multiple operating systems.

Multiple model providers.

Millions of knowledge objects.

Thousands of plugins.

Decades of maintenance.

Without structural redesign.

---

# Future Expansion

Future directories include

mobile/

web/

cloud/

robotics/

distributed/

research/

Only when architecture requires them.

Never preemptively.

---

# Final Statement

Project structure is architectural discipline expressed on disk.

A developer should understand Omitra's architecture simply by browsing the directory tree.

If a file's location is ambiguous,

the architecture is incomplete.