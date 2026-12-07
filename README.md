# Adaptive-Prompt-Optimization-for-Personalised-Learning-Using-SLM

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web%20App-black?logo=flask&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local%20SLM-orange)
![Model](https://img.shields.io/badge/Model-Qwen3%3A1.7b-green)
![Milestone](https://img.shields.io/badge/Milestone-Review%202%20Prototype-brightgreen)

A lightweight, explainable **Adaptive Prompt Optimization (APO)** middleware positioned between a student web interface and a locally hosted **Small Language Model (SLM)**. Built with **Python**, **Flask**, and **Ollama (`qwen3:1.7b`)**, the system transforms brief, under-specified learner queries into structured, proficiency-calibrated tutoring prompts while strictly preserving the student's original topic intent.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Verification & Test Cases](#verification--test-cases)
- [Hardware & Software Environment](#hardware--software-environment)
- [Roadmap](#roadmap)
- [Academic Credits](#academic-credits)
- [References](#references)

---

## Overview

Students increasingly rely on language models as interactive study assistants for concept explanations, comparative Q&A, lecture summarization, and programming help. However, raw learner queries are often brief and ambiguous (e.g., *"Explain neural networks"* or *"Difference between list and tuple"*), frequently omitting:

- Current knowledge proficiency (**Beginner**, **Intermediate**, or **Advanced**)
- Desired explanation depth and mathematical rigor
- Requests for concrete analogies or practical real-world use cases
- Preferred output structure and formatting

While compact local Small Language Models (`qwen3:1.7b`) enable **offline, privacy-preserving, zero-API-cost** tutoring on standard student laptops, they depend heavily on explicit instructional scaffolding. This middleware diagnoses missing pedagogical context, rewrites prompts with transparent change rationales, scores prompt quality before and after optimization, and executes inference locally via Ollama.

---

## Key Features

- **Educational Intent & Task Classification (`analyzer.py`):** Automatically categorizes student queries into four learning tasks:
  - `Concept Explanation`
  - `Conceptual Q&A`
  - `Summarization`
  - `Coding Assistance`
- **Five-Slot Pedagogical Audit:** Detects omitted instructional dimensions including tutor persona framing, learner proficiency level, explanation depth, concrete analogies/examples, and output formatting.
- **Intent-Preserving Adaptive Rewriting (`optimizer.py`):** Embeds the student's exact core subject phrase verbatim inside level-calibrated instructions (**Beginner**, **Intermediate**, or **Advanced**) with zero semantic drift.
- **Explainable Change Rationale:** Displays an itemized, human-readable list of every modification applied to the raw prompt.
- **Multi-Criteria Prompt Quality Evaluator (`scorer.py`):** Scores raw and optimized prompts on a `0–100` scale across **Clarity**, **Specificity**, **Completeness**, and **Task Alignment**.
- **100% Local SLM Inference (`slm_client.py`):** Connects to Ollama (`http://localhost:11434/api/generate`) running `qwen3:1.7b` with wall-clock response latency tracking.

---

## System Architecture

```text
+-----------------------------------------------------------------------+
|                     Presentation Tier (Flask Web UI)                  |
|   Raw Learner Prompt + Knowledge Level (Beginner / Inter. / Adv.)     |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|                 Analysis & Optimization Tier (Python)                 |
|  1. analyzer.py  -> Task Classification & 5-Slot Pedagogical Audit    |
|  2. optimizer.py -> Level-Calibrated Rewriting + Itemized Change Log  |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|                  Evaluation & Explainability Tier                     |
|  3. scorer.py    -> Pre/Post Prompt Quality Score (0–100 Breakdown)   |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|                     Local Inference Tier (Ollama)                     |
|  4. slm_client.py -> REST POST to localhost:11434 (qwen3:1.7b)        |
|                   -> Personalised Tutoring Response + Latency (s)     |
+-----------------------------------------------------------------------+
```

---

## Project Structure

```text
adaptive-prompt-optimization-slm/
├── app.py                 # Flask web server & end-to-end pipeline controller
├── analyzer.py            # Educational task classifier & missing-context auditor
├── optimizer.py           # Level-adaptive prompt rewriter & change log generator
├── scorer.py              # Multi-criteria heuristic prompt quality evaluator
├── slm_client.py          # Ollama REST API client (qwen3:1.7b) & latency timer
├── templates/
│   └── index.html         # Unified explainable tutoring & quality comparison UI
├── requirements.txt       # Python dependencies (flask, requests)
└── README.md              # Project documentation
```

---

## How It Works

### 1. Pedagogical Depth Calibration

Depending on the learner's selected proficiency level, `optimizer.py` injects tailored scaffolding while preserving the exact core topic:

- **Beginner:** Uses accessible terminology, begins with a foundational definition, includes an everyday analogy, and avoids heavy mathematical notation.
- **Intermediate:** Provides structured technical details, core mechanisms, and practical real-world applications.
- **Advanced:** Incorporates formal terminology, edge cases, and implementation-level trade-offs.

### 2. Multi-Criteria Prompt Quality Score (PQS)

`scorer.py` evaluates both the raw input prompt ($P_{\text{raw}}$) and optimized prompt ($P_{\text{opt}}$) across four equally weighted structural dimensions ($0.25$ each) normalized to a `0–100` scale:

$$\text{PQS}(P) = 0.25 \cdot S_{\text{Clarity}} + 0.25 \cdot S_{\text{Specificity}} + 0.25 \cdot S_{\text{Completeness}} + 0.25 \cdot S_{\text{Alignment}}$$

---

## Installation & Setup

### Prerequisites

- **Python 3.10+**
- **Ollama** installed locally ([ollama.com](https://ollama.com/))

### Step 1: Pull the Local SLM in Ollama

Ensure the Ollama background service is running and download the `qwen3:1.7b` model:

```bash
ollama pull qwen3:1.7b
```

Verify that the model is available locally:

```bash
ollama list
```

### Step 2: Set Up the Python Environment & Dependencies

Navigate to your local project directory, create a virtual environment, and install the required packages:

```bash
cd adaptive-prompt-optimization-slm

# Create and activate a virtual environment
python -m venv venv

# Windows:
venv\Scripts\activate

# Linux / macOS:
source venv/bin/activate

# Install dependencies
pip install flask requests
```

### Step 3: Run the Flask Application

```bash
python app.py
```

Open your browser and visit:

```text
[http://127.0.0.1:5000](http://127.0.0.1:5000)
```

---

## Usage

1. Enter a natural-language study query in the prompt box (for example, `Explain neural networks`).
2. Select your current knowledge level (**Beginner**, **Intermediate**, or **Advanced**).
3. Submit the query to view:
   - **Detected Educational Task Type** (e.g., `Concept Explanation`)
   - **Optimized Tutoring Prompt** with preserved topic intent
   - **Itemized Optimization Rationale** explaining every pedagogical enhancement
   - **Before vs. After Prompt Quality Score** breakdown across Clarity, Specificity, Completeness, and Task Alignment
   - **Personalised SLM Output** generated locally by `qwen3:1.7b` along with wall-clock inference latency

---

## Verification & Test Cases

| Test ID | Module | Input Scenario | Expected Behavior | Status |
| :--- | :--- | :--- | :--- | :---: |
| **TC-01** | Input Validation (`app.py`) | Blank or whitespace-only query | Displays validation warning without invoking SLM inference | Pass |
| **TC-02** | Intent Analysis (`analyzer.py`) | `"Explain neural networks"` (`Beginner`) | Classifies as `Concept Explanation` & flags missing depth, analogy, and format | Pass |
| **TC-03** | Adaptive Rewriting (`optimizer.py`) | Raw prompt + `Beginner` selection | Produces structured tutor prompt preserving topic without heavy math | Pass |
| **TC-04** | Quality & Explainability (`scorer.py`) | Raw vs. optimized prompt pair | Computes multi-criteria score delta & lists itemized enhancements | Pass |
| **TC-05** | Local SLM Inference (`slm_client.py`) | Optimized prompt sent to `qwen3:1.7b` | Returns coherent level-adapted tutoring response & logs latency | Pass |

---

## Hardware & Software Environment

- **Processor:** Intel Core i5 / i7 (64-bit)
- **GPU:** NVIDIA GeForce MX550 (2 GB Dedicated VRAM)
- **Memory:** 16 GB DDR4 RAM
- **Operating System:** Windows 11 (64-bit)
- **Backend & Frontend:** Python 3.10+, Flask, HTML5, CSS3, JavaScript
- **Local Inference Runtime:** Ollama REST API (`http://localhost:11434/api/generate`) with `qwen3:1.7b`

---

## Roadmap

- [x] **Review 1:** Literature survey, problem formulation, and system design (
