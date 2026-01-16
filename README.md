# RLM Prompting Guide

Apply Recursive Language Model principles for better AI results. Based on [MIT CSAIL research](https://arxiv.org/html/2512.24601v1).

---

## 30-Second Version

**Old way:** Paste everything, hope the AI figures it out.
**RLM way:** Guide the AI to explore, decompose, and verify.

```
# Before
"Here's 10,000 lines of code. Find the bug."

# After
"Login is failing with 'invalid credentials' error.
1. Find the auth handlers
2. Trace the credential validation flow
3. Check for recent changes to auth logic
4. Verify your hypothesis before proposing a fix"
```

---

## Core Principles

| Principle                    | What It Means                          | Why It Works                              |
| ---------------------------- | -------------------------------------- | ----------------------------------------- |
| **Externalize Context**      | Point to files, don't paste everything | Avoids context window degradation         |
| **Programmatic Interaction** | Ask AI to search, trace, examine       | Selective attention beats linear scanning |
| **Recursive Decomposition**  | Break into steps, solve incrementally  | Each sub-problem gets focused reasoning   |
| **Strategic Chunking**       | Separate concerns clearly              | Deep processing of bounded pieces         |
| **Verification Loops**       | Build in "verify" and "check" steps    | Catches errors, reduces hallucination     |

---

## Claude Code Templates

### Bug Investigation

```
I'm seeing [ERROR/SYMPTOM].

1. Find where the error originates
2. Trace backwards to the root cause
3. Check related error handling
4. Verify hypothesis against the code
5. Propose fix with explanation
```

### Codebase Understanding

```
I need to understand how [FEATURE] works.

1. Find the entry points
2. Trace the code paths
3. Identify key files and dependencies
4. Summarize the architecture
```

### Feature Implementation

```
Add [FEATURE] to this project.

1. Explore how similar features are implemented here
2. Identify where new code should live
3. Implement incrementally, matching existing patterns
4. Verify it works by [TEST METHOD]
```

### Code Review

```
Review [FILE/CHANGES] for issues.

1. Understand the intent
2. Check correctness and edge cases
3. Look for security/performance concerns
4. Verify consistency with codebase patterns
```

### Refactoring

```
Refactor [COMPONENT] to [GOAL].

1. Identify all affected files
2. Map dependencies
3. Plan change order to avoid breaks
4. Execute incrementally, verify after each step
```

---

## Chat Interface Templates

> **Note:** Chat lacks file access and tools. These patterns simulate RLM benefits but are more limited than Claude Code.

### Context Structuring

```
## Context
[Background info]

### File: [name]
[Relevant snippet only]

## Task
[What you need]

## Approach
1. [Step]
2. [Step]
3. [Verify]
```

### Decomposition

```
Help me with [COMPLEX TASK].

Before answering:
1. Break into sub-problems
2. Solve each with explanation
3. Combine into final answer
4. Verify against original request
```

### Verification

```
[Your request]

After completing:
- Verify against requirements
- Note assumptions made
- Identify unhandled edge cases
```

---

## Quick Reference

### Key Phrases

| Instead of...       | Say...                                             |
| ------------------- | -------------------------------------------------- |
| "Here's my code"    | "Explore the codebase starting with..."            |
| "Fix this"          | "Investigate why X happens, then propose a fix"    |
| "What does this do" | "Trace the execution flow of..."                   |
| "Write a function"  | "Check how similar functions are written, then..." |

### When to Use RLM Patterns

```
Complex or multi-step task?
├─ No → Direct prompt is fine
└─ Yes → Use decomposition
   │
   Large context (multiple files)?
   ├─ No → Include inline
   └─ Yes → Use exploration + externalization
      │
      Correctness critical?
      ├─ No → Basic approach
      └─ Yes → Add verification loop
```

---

## Integration

### CLAUDE.md Snippet

```markdown
## Working on this codebase

- Explore relevant files before proposing solutions
- Trace code paths to understand context
- Verify changes don't break existing tests
- Match established code patterns
```

### By Project Type

**Backend/API:** Trace request→response flows, verify against API contracts
**Frontend:** Explore component hierarchy, verify user interaction flows
**Data/ML:** Trace data pipelines, verify with sample inputs/outputs

---

## Summary

Three shifts that improve results:

1. **Explore, don't dump** — Guide investigation instead of pasting everything
2. **Process, don't answer** — Ask for systematic approaches
3. **Verify, don't hope** — Build in checkpoints

---

## Example: The Prompt That Generated This README

This guide was created using an RLM+XML prompt. Here it is in full—demonstrating the principles it teaches:

```xml
 <task>
  Create a README that teaches me how to apply Recursive Language Model (RLM)
  principles to get better results from AI tools like Claude Code.
 </task>


  <exploration>
  First, read the research paper to understand:
  <research_paper_link>https://arxiv.org/html/2512.24601v1</research_paper_link>
  1. What is the core innovation of RLMs?
  2. How do they differ from traditional LLM prompting?
  3. What are the key principles that make them effective?
  4. What results/improvements did they achieve?
  </exploration>

  <requirements>
  The README should include:

  1. Quick start
     - 30-second explanation of RLM principles
     - Before/after example showing the difference

  2. Core concepts (the "why")
     - Explain each principle with practical implications
     - Help me understand when and why to use each

  3. Practical templates for Claude Code
     - Bug investigation
     - Codebase understanding
     - Feature implementation
     - Code review
     - Refactoring

  4. Practical templates for chat interfaces
     - Acknowledge the limitations vs CLI tools
     - Provide patterns that simulate RLM benefits

  5. Quick reference
     - Key phrases that trigger good behavior
     - Decision tree for when to use which approach

  6. Integration tips
     - How to use with CLAUDE.md files
     - Adapting for different project types
  </requirements>

  <constraints>
  - Make it scannable/brief - developers skim documentation
  - Templates should be copy-paste ready with clear placeholders
  - Be honest about what works in chat vs CLI (chat is more limited)
  - Focus on coding/development use cases
  - Include the "why" so I internalize the patterns, not just copy them
  </constraints>

  <output_format>
  - Use markdown with clear headers
  - Code blocks for all templates
  - Tables for quick reference sections
  - Keep explanations concise but substantive
  </output_format>

  <verification>
  After drafting, verify:
  - Templates follow the RLM principles they teach
  - Examples are realistic coding scenarios
  - The quick reference actually captures the key patterns
  - Both CLI and chat users are served appropriately
  </verification>
```

**What makes this prompt effective:**

- `<exploration>` — Forces research before writing
- `<requirements>` — Decomposes the task into clear sections
- `<constraints>` — Sets boundaries on style and approach
- `<verification>` — Builds in a quality check

---

_Reference: [Recursive Language Models](https://arxiv.org/html/2512.24601v1) — Zhang, Kraska, Khattab (MIT CSAIL)_
