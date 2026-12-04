# 02: GitHub Copilot Plans and Features

## Overview
This module compares GitHub Copilot subscription tiers and demonstrates core features across the IDE, GitHub.com, and the Command Line Interface (CLI).

## Key Exam Concepts (GH-300)
* **Plan Comparison:**
  * **Individual (Pro / Pro+):** Billed monthly or annually as a personal subscription; includes IDE completions, Chat, CLI, and monthly AI credits.
  * **Business:** Centralized seat assignment and policy management for organizations, IP indemnity, zero data retention on prompts/suggestions, and content exclusions.
  * **Enterprise:** Includes all Business features plus Knowledge Bases, Pull Request summaries, Copilot Chat on GitHub.com, and fine-tuned custom models.
* **IDE & Workflow Features:**
  * **Inline Suggestions & Ghost Text:** Real-time code completions triggered as you type or via comments.
  * **Copilot Chat & Slash Commands:** `/explain`, `/fix`, `/tests`, `/doc`, `/clear`, and chat participants (`@workspace`, `@terminal`, `@vscode`).
  * **Agent Mode & Copilot Edits:** Multi-file autonomous edits, terminal command execution, and iterative refactoring.
  * **Code Review & PR Summaries:** Automated inline review comments in VS Code (`Review and Comment`) and on GitHub Pull Requests (`@copilot`).
* **GitHub Copilot CLI:**
  * **Exam Baseline (`gh copilot`):** `gh copilot suggest`, `gh copilot explain`, and `gh copilot config` (default execution confirmation and usage analytics).
  * **Modern Standalone CLI (`copilot`):** Interactive terminal agent supporting `/settings`, `/usage`, `/chronicle`, and `Shift + Tab` execution modes.

## Hands-On Checklist
- [ ] Trigger inline completions, Inline Chat (`Ctrl+I` / `Cmd+I`), and Chat View in VS Code.
- [ ] Run a local code review on uncommitted changes using Copilot.
- [ ] Test one-shot and interactive prompts in the terminal using Copilot CLI.
