# 04: Prompt Crafting and Prompt Engineering

## Overview
This module focuses on structuring clear, context-rich prompts to produce accurate, idiomatic code from GitHub Copilot.

## Key Exam Concepts (GH-300)
* **Prompt Crafting Fundamentals (4 S's):**
  * **Single:** Focus on one well-defined task per prompt.
  * **Specific:** State exact inputs, outputs, libraries, and edge cases.
  * **Short:** Keep instructions concise and unambiguous.
  * **Surround:** Provide relevant surrounding code, open files, and top-level file comments.
* **Prompting Techniques:**
  * **Zero-Shot Prompting:** Asking Copilot to perform a task directly without providing input/output examples.
  * **Few-Shot Prompting:** Providing 2–3 concrete input/output examples in comments or chat so Copilot matches a specific schema or style.
  * **Role Prompting:** Assigning a persona (e.g., *"Act as a senior security auditor"*) to steer review depth and focus.
* **Context Variables & Custom Instructions:**
  * Scope chat prompts explicitly with `#file`, `#selection`, `#sym`, `#codebase`, and `#terminalLastCommand`.
  * Standardize repo-wide conventions using `.github/copilot-instructions.md` and reusable `.prompt.md` files.

## Hands-On Checklist
- [ ] Compare a vague zero-shot comment against a few-shot prompt with sample inputs/outputs.
- [ ] Use `#file` and `#sym` in Copilot Chat to refactor a function across two modules.
- [ ] Add a `.github/copilot-instructions.md` file to enforce project coding conventions.
