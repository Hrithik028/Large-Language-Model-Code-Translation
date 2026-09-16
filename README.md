# Large Language Model for Code Translation  
### COMP9900 Computer Science Capstone Project — UNSW (2025)

**Project Codename:** BREAD  
**Group:** 9900-W18D-BREAD  
**Institution:** University of New South Wales (UNSW)  

> 🔒 **Academic Notice**  
> The full implementation repository is described by the project team as private. This page does not establish permission to redistribute assessment materials.
> This public repository serves as a technical and architectural showcase.  
> Any source-access request is subject to team approval and applicable university requirements.

---

## 📖 Project Overview

This public showcase documents a capstone team's multi-agent approach to translating code between **Python and Java** with Large Language Models (LLMs). The public checkout contains this README only; implementation details below describe the project rather than source that readers can run or independently inspect here.

While modern LLMs are capable of generating syntactically valid translations, they frequently fail to preserve **semantic correctness**, producing code that compiles but behaves incorrectly at runtime. This limitation makes naive, single-pass LLM-based translation unsuitable for real-world software engineering tasks.

Our project addresses this reliability gap by moving beyond one-shot translation and introducing a **structured, iterative, multi-agent workflow** that combines:
- Static code analysis
- Execution-based verification
- Automated error-driven repair

The aim is to evaluate candidate translations through compilation and available tests rather than accept a plausible-looking rewrite. Passing a limited test suite does not establish semantic equivalence for every input.

---

## 🎯 Problem Statement

General-purpose LLMs suffer from three critical limitations when applied to code translation:

1. **Loss of semantic intent** during translation
2. **Hallucinated APIs or language constructs**
3. **No feedback loop** to detect or correct runtime errors

These issues are amplified when translating between languages with:
- Different type systems
- Different runtime models
- Different standard libraries (e.g., Python vs Java)

Our goal is to design a system that:
- Detects translation failures automatically
- Iteratively repairs incorrect translations
- Produces functionally equivalent target-language code

---

## 🧠 System Architecture & Approach

The documented design uses a **Multi-Agent System**, where each agent has a specialised role. This architecture is reproduced from the project's public description; the private implementation was not verified as part of this documentation update.

### High-Level Workflow

```mermaid
flowchart TD
    Source["Python or Java source"] --> Planner["Planner: structural analysis"]
    Planner --> Prompt["Enriched translation prompt"]
    Prompt --> Translator["Translator: LLM candidate generation"]
    Translator --> Reviewer["Reviewer: compile / available tests"]
    Reviewer --> Result{"Validation result"}
    Result -->|Pass| Output["Candidate passing configured checks"]
    Result -->|Fail| Budget{"Attempts remaining?"}
    Budget -->|Yes| Feedback["Errors and repair context"]
    Feedback --> Translator
    Budget -->|No| Stop["Stop with unresolved failure"]
```


---

## 🤖 Documented Agent Responsibilities

### 1. Planner Agent (Static Analysis & Prompt Engineering)

The Planner Agent is described as analysing the structure of source code before translation. The following responsibilities are reported in the project description, not verified against public source.

Responsibilities:
- Extracts program structure using **tree-sitter** (AST-level parsing)
- Uses **regex-based heuristics** for lightweight import and dependency discovery
- Identifies:
  - Classes
  - Functions
  - Control-flow constructs
  - Language-specific patterns

The Planner constructs a **highly detailed, context-rich translation prompt**, embedding structural hints to guide the Translator and reduce hallucinations.

---

### 2. Translator Agent (LLM-Driven Translation)

The Translator Agent is described as generating the initial code translation.

Key characteristics:
- The project description identifies **OpenAI GPT-4o (gpt-4o-2024-08-06)** as the primary LLM
- Consumes the enriched prompt produced by the Planner
- Produces a first-pass translation targeting either Python or Java

This agent focuses purely on **generation**, deferring correctness validation to the Reviewer.

---

### 3. Reviewer Agent (Execution & Validation)

The Reviewer Agent is described as checking translated code using **execution-based evaluation**.

Validation modes:
- **Unit test execution** (when tests are available)
- **Compile-only checks**:
  - `javac` for Java
  - `py_compile` for Python

On failure, the Reviewer:
- Captures exact error information:
  - Compilation errors
  - Runtime exceptions
  - Output mismatches
  - Timeouts
- Packages this feedback into a structured repair prompt

---

## 🔁 Translate–Test–Repair Feedback Loop

The defining feature of the system is its **iterative repair loop**.

- ✅ **Success Path:**  
  If validation passes, the translation is returned to the user.

- ❌ **Failure Path:**  
  If validation fails, the error context is fed back to the Translator for another attempt.

This loop continues until:
- A translation passes the configured validation, or
- A predefined iteration limit is reached

This approach mirrors **real software development workflows**, where code is written, tested, debugged, and refined.

---

## 🧪 Evaluation Methodology & Baselines

The project description identifies the following evaluation comparisons. This public repository does not include benchmark scripts, result tables, dataset splits, or run artifacts, so it does not establish comparative performance.

### Baseline 1 — Naive Single-Pass LLM Translation
- Direct GPT-4o translation
- No feedback loop
- Establishes a performance floor

### Baseline 2 — UniTrans Framework
- Implements a basic translate-test-repair loop
- Measures the value of iterative correction without deep planning

### Baseline 3 — ExeCoder
- Specialised code-translation baseline identified in the project description
- Specifically trained for code translation
- Represents a specialised, non-agentic approach

---

### Evaluation Metric

- **Pass@1 Accuracy**
- Measured on the **xCodeEval** benchmark dataset
- Focused on executable correctness rather than surface similarity

---

## 🛠️ Documented Tech Stack

These technologies are listed in the team's project description. No public dependency manifest or implementation is available here to verify the exact versions and integrations. The evaluation names above (UniTrans, ExeCoder, and xCodeEval) are likewise project-described references, not reproduced benchmark results.

### Core Technologies
- **Language:** Python 3.11
- **Containerisation:** Docker
- **LLM Provider:** OpenAI (GPT-4o)

### Code Analysis
- `tree-sitter`
- `tree-sitter-java`
- `tree-sitter-python`
- Regex-based heuristics

### Code Execution
- `subprocess`
- `javac`, `java`
- `py_compile`

### Data & Evaluation
- Hugging Face Datasets
- `pandas`

### Frontend
- Streamlit

### Orchestration (Planned)
- Prefect

### Storage (Planned)
- PostgreSQL (evaluation metrics logging)

---

## 🚀 Development Environment

The documented private development workflow uses Docker with the goals of:
- Reproducibility
- Cross-platform consistency
- Simple onboarding for collaborators

### Prerequisites

These describe the private development environment, not a runnable setup for this public checkout. No Dockerfile, dependency manifest, or application entry point is included here.

- Git
- Docker Desktop
- OpenAI API Key

### Local Development Workflow

Developers work inside a Docker container with the project directory mounted, allowing live code editing without rebuilding the image.

The Docker image only needs to be rebuilt when:
- Dependencies change
- System-level tools are modified

---

## 👤 Individual Contributions

This project was developed collaboratively as part of UNSW COMP9900.  
The existing project description lists the following contribution areas; it does not allocate each item to a named team member:

- Multi-agent pipeline design
- Planner Agent implementation
- Translation-repair loop logic
- Evaluation pipeline integration
- Failure analysis and benchmarking

(Exact contribution breakdown available upon request.)

---

## 📌 Status

- Academic project associated with UNSW Term 3, 2025
- Current implementation and evaluation status is not independently verifiable from this public checkout
- Public documentation maintained here
- Core implementation repository private

## Repository scope and limitations

```text
.
└── README.md    # Public architectural showcase
```

- There is no public installation or execution workflow in this repository.
- Compile-only checks do not verify runtime behaviour; tests cover only their supplied cases.
- No measured accuracy, latency, cost, or comparison result is published here.
- Screenshots are omitted because no verified public application captures are included.
- Generated code should be treated as untrusted. Process execution alone is not evidence of a security sandbox; isolation must be checked in the private implementation before running unfamiliar code.
- Private source, assessment material, credentials, and team-owned assets should not be published without appropriate permission.

---

## 📫 Contact

For questions, collaboration, or code access requests:

- University affiliation: UNSW School of Computer Science & Engineering

