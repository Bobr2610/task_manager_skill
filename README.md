# Project Task & Role Distributor Skill

[![Skill Status](https://img.shields.io/badge/skill-active-success)](#) 
[![Format](https://img.shields.io/badge/format-Markdown-blue)](#)

A powerful skill designed to autonomously structure, estimate, and distribute technical and product workloads equally among any team size. It transforms vague project requests or documentation into rigorously balanced role assignments, completely eliminating guesswork in project planning.

## Key Features

*   **Deep Architectural Analysis:** Acts as a Senior Technical Architect and Product Manager. If provided brief requirements, it proactively uses deep reasoning (and search, if applicable) to uncover explicit and implicit technical components like database schemas, API architecture, infrastructure, and third-party integrations.
*   **Explicit Workload Estimation:** Breaks down every piece of work and assigns explicit **Time to Complete** (hours/days) and **Complexity Points** (Fibonacci/1-10 scale).
*   **Rigorous Mathematical Distribution:** Distributes tasks into roles iteratively, creating hybrid or cross-functional positions if needed, to guarantee that the absolute sum of tasks, complexity points, and estimated time is strictly equal for each team member.
*   **Built-in Verification (Variance Check):** Always outputs a Variance Table, explicitly proving the distribution is perfectly balanced or documenting negligible variance.

## When to Use This Skill
Use this skill whenever you have product requirements, technical specifications, or a simple feature request and you want the AI to:
*   "distribute tasks in this project"
*   "create roles"
*   "break down project work equally"
*   Establish fair workload mapping for developers in sprint planning.

## How It Works

The AI executes a robust 3-step pipeline:

1.  **Deep Analysis & Research:**
    *   Reads requirements thoroughly.
    *   Proactively fills in architecture gaps for complex unstated requirements.
    *   Creates a Master Task List covering all implicit and explicit needs (QA, documentation, deployment).
2.  **Role Definition:**
    *   Synthesizes the needed roles based *strictly* on the generated tasks.
3.  **Equitable Distribution Algorithm:**
    *   Distributes tasks to ensure perfect mathematical equality across roles based on complexity points and estimated time.

## Example Output Format

The output is generated strictly as Markdown, containing:
1.  **Role Definitions** 
2.  **Master Task List Table**
3.  **Equitable Distribution Groupings** (Proof of balance for each role)
4.  **Variance Check Table** (Final proof of an equitable workload)

---

## Setup & Installation
Simply copy the contents of `SKILL.md` into your AI assistant workspace instructions or import it natively if using a compatible tool workflow.

---
*Generated mathematically fair, every time.*
