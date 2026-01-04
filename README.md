# Large Language Model for Code Translation  
### COMP9900 Computer Science Capstone Project — UNSW (2025)

**Project Codename:** BREAD  
**Group:** 9900-W18D-BREAD  
**Institution:** University of New South Wales (UNSW)  

> 🔒 **Academic Notice**  
> The full implementation repository for this project is private in accordance with UNSW COMP9900 academic integrity and assessment policies.  
> This public repository serves as a technical and architectural showcase.  
> Source code access can be provided upon request where appropriate.

---

## 📖 Project Overview

This project introduces an **advanced multi-agent system for reliable code translation** between **Python and Java**, leveraging Large Language Models (LLMs).

While modern LLMs are capable of generating syntactically valid translations, they frequently fail to preserve **semantic correctness**, producing code that compiles but behaves incorrectly at runtime. This limitation makes naive, single-pass LLM-based translation unsuitable for real-world software engineering tasks.

Our project addresses this reliability gap by moving beyond one-shot translation and introducing a **structured, iterative, multi-agent workflow** that combines:
- Static code analysis
- Execution-based verification
- Automated error-driven repair

The result is a system that produces **executable, test-validated translations** rather than surface-level rewrites.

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

Our solution is implemented as a **Multi-Agent System**, where each agent is responsible for a specialised role in the translation pipeline.

### High-Level Workflow

```
Source Code
   │
   ▼
Planner Agent ──▶ Prompt Enrichment
   │
   ▼
Translator Agent ──▶ Candidate Translation
   │
   ▼
Reviewer Agent ──▶ Execution & Validation
   │
   ├── Pass ─────▶ Final Verified Translation
   │
   └── Fail ─────▶ Error Feedback ──▶ Translator Agent
```


---

## 🤖 Agent Responsibilities

### 1. Planner Agent (Static Analysis & Prompt Engineering)

The Planner Agent performs deep structural analysis of the source code before translation.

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

The Translator Agent is responsible for generating the initial code translation.

Key characteristics:
- Uses **OpenAI GPT-4o (gpt-4o-2024-08-06)** as the primary LLM
- Consumes the enriched prompt produced by the Planner
- Produces a first-pass translation targeting either Python or Java

This agent focuses purely on **generation**, deferring correctness validation to the Reviewer.

---

### 3. Reviewer Agent (Execution & Validation)

The Reviewer Agent verifies the translated code using **execution-based evaluation**.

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
- A correct translation is produced, or
- A predefined iteration limit is reached

This approach mirrors **real software development workflows**, where code is written, tested, debugged, and refined.

---

## 🧪 Evaluation Methodology & Baselines

To rigorously validate the effectiveness of our architecture, we evaluate against three increasingly sophisticated baselines.

### Baseline 1 — Naive Single-Pass LLM Translation
- Direct GPT-4o translation
- No feedback loop
- Establishes a performance floor

### Baseline 2 — UniTrans Framework
- Implements a basic translate-test-repair loop
- Measures the value of iterative correction without deep planning

### Baseline 3 — ExeCoder
- State-of-the-art open-source model
- Specifically trained for code translation
- Represents a specialised, non-agentic approach

---

### Evaluation Metric

- **Pass@1 Accuracy**
- Measured on the **xCodeEval** benchmark dataset
- Focused on executable correctness rather than surface similarity

---

## 🛠️ Tech Stack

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

The project is fully **containerised** to ensure:
- Reproducibility
- Cross-platform consistency
- Simple onboarding for collaborators

### Prerequisites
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
Individual contributions include (but are not limited to):

- Multi-agent pipeline design
- Planner Agent implementation
- Translation-repair loop logic
- Evaluation pipeline integration
- Failure analysis and benchmarking

(Exact contribution breakdown available upon request.)

---

## 📌 Status

- Active development during UNSW Term 3, 2025
- Final evaluation and reporting ongoing
- Public documentation maintained here
- Core implementation repository private

---

## 📫 Contact

For questions, collaboration, or code access requests:

- University affiliation: UNSW School of Computer Science & Engineering

