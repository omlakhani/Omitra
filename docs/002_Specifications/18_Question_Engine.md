# Question Engine

Document Metadata

Title: Question Engine

Version: 1.0

Status: Canonical

Category: Specification

Priority: Absolute

Owner: Cognition

Depends On

- System Overview
- Reasoning Engine
- Working Memory System
- Identity System
- Context Manager
- Event Bus

Referenced By

- Planner
- Conversation System
- Reflection Engine
- Learning Engine
- Decision Engine

---

# Purpose

The Question Engine exists to identify missing information before decisions are made.

Most AI systems attempt to answer immediately.

Omitra should first determine whether the question itself is complete.

Its responsibility is to reduce uncertainty.

It does this by asking better questions.

---

# Philosophy

Intelligence is measured less by the quality of answers than by the quality of questions.

Every important decision begins by discovering what is unknown.

Questions reduce uncertainty.

Questions reveal assumptions.

Questions expose weak reasoning.

Questions prevent premature conclusions.

---

# Responsibilities

Detect Missing Information.

Identify Hidden Assumptions.

Generate Clarifying Questions.

Estimate Information Gain.

Prioritize Questions.

Determine Whether More Information Is Needed.

Publish Question Events.

Support Recursive Inquiry.

---

# Non Responsibilities

Reasoning.

Planning.

Execution.

Conversation Formatting.

Knowledge Storage.

Memory Storage.

Identity Updates.

Scheduling.

Permission Decisions.

---

# Inputs

Reasoning Results.

Working Memory.

Context.

Identity.

Knowledge.

Current Goal.

Current Project.

Conversation.

User Request.

---

# Outputs

Clarifying Questions.

Information Gaps.

Assumption List.

Question Priority.

Question Graph.

Question Events.

Updated Confidence.

---

# Internal Components

Gap Detector.

Assumption Analyzer.

Question Generator.

Priority Calculator.

Information Gain Estimator.

Recursive Inquiry Manager.

Question History.

Confidence Manager.

---

# Question Lifecycle

Receive Context

↓

Analyze Understanding

↓

Identify Gaps

↓

Generate Questions

↓

Rank Questions

↓

Publish Questions

↓

Receive Answers

↓

Update Understanding

↓

Repeat Until Sufficient

---

# Question Categories

Clarification.

Fact Finding.

Assumption Validation.

Strategic.

Creative.

Technical.

Ethical.

Risk.

Planning.

Reflection.

Learning.

Identity.

---

# Information Gap Detection

The engine continuously searches for

Missing Facts.

Weak Evidence.

Conflicting Evidence.

Hidden Constraints.

Unknown Dependencies.

Undefined Goals.

Ambiguous Language.

Incomplete Context.

---

# Information Gain

Every generated question receives an Information Gain Score.

The score estimates

How much uncertainty will be removed if answered.

Higher Information Gain produces higher priority.

---

# Recursive Questioning

The engine may recursively ask

Questions about questions.

Each recursion must reduce uncertainty.

Recursive depth remains bounded.

Infinite questioning is prohibited.

---

# Assumption Detection

Every reasoning chain is analyzed for

Hidden Assumptions.

Unsupported Beliefs.

Implicit Constraints.

Unverified Claims.

Every assumption is made explicit.

---

# Question Prioritization

Priority depends upon

Information Gain.

Decision Impact.

Risk.

Urgency.

Goal Alignment.

Context.

Confidence Reduction.

Project Importance.

---

# Question Rules

Questions should reduce uncertainty.

Questions should never exist merely to continue conversation.

Questions should be specific.

Questions should be measurable.

Questions should be actionable.

Questions should be evidence driven.

---

# Question Events

QuestionGenerated

QuestionAnswered

QuestionRejected

QuestionDeferred

QuestionMerged

QuestionExpired

QuestionValidated

InformationGapDetected

---

# Failure Handling

Unable To Generate Useful Questions

↓

Publish Low Confidence

↓

Continue With Available Evidence

↓

Flag Reasoning

↓

Request Human Judgment

The engine never invents uncertainty.

It only identifies existing uncertainty.

---

# Monitoring

Questions Generated.

Average Information Gain.

Question Resolution Time.

Recursive Depth.

Gap Detection Rate.

Question Acceptance Rate.

Confidence Improvement.

Question Quality Score.

---

# Public Interfaces

GenerateQuestions()

DetectGaps()

EstimateInformationGain()

ValidateAssumptions()

QuestionHistory()

CurrentQuestions()

QuestionStatistics()

RecursiveInquiry()

---

# Security

Questions inherit permissions from their source context.

Sensitive information is never revealed through generated questions.

Question history is auditable.

---

# Performance Requirements

Gap detection should execute during reasoning.

Question generation should remain low latency.

Recursive inquiry should remain bounded.

Question prioritization should avoid unnecessary recomputation.

---

# Future Extensions

Socratic Reasoning.

Scientific Inquiry.

Automatic Research Planning.

Question Trees.

Counterfactual Inquiry.

Multi-Agent Debate.

Autonomous Research Sessions.

---

# Testing Requirements

Gap Detection.

Question Generation.

Information Gain Ranking.

Assumption Detection.

Recursive Inquiry.

Performance.

Stress Testing.

Security.

Regression Testing.

---

# Final Statement

The Question Engine prevents Omitra from becoming an answer generator.

It teaches the system to pause before concluding.

The quality of Omitra's intelligence will depend not only on how well it reasons,

but on how precisely it identifies what it still does not know.