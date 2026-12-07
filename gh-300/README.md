# GitHub Copilot Certification (GH-300) — Study Guide & Practice Repository

Welcome to the **GH-300 GitHub Copilot Certification** study repository! This folder organizes exam domains, practice questions, study cards, published video walkthroughs, and hands-on VS Code / CLI demonstrations into six structured modules aligned with the official GH-300 exam curriculum.

---

## 🎥 Published Video Walkthroughs

Watch the live VS Code demos and exam breakdowns mapped to each module:

| Topic & Video Link | Related Module | What You'll See |
| :--- | :--- | :--- |
| [Master GitHub Copilot Ghost Text & FIM in VS Code (Real Python Demo) \| GH-300 Certification](https://youtu.be/tqhbzktAc3I) | `03_How_GitHub_Copilot_Works_and_Handles_Data` / `02_GitHub_Copilot_Plans_and_Features` | Real-time inline completions, Ghost Text, and Fill-in-the-Middle (FIM) context in Python |
| [Stop Context Switching: How to Use GitHub Copilot Inline Chat for Faster Coding](https://youtu.be/HKOwt2uwE1Q) | `05_Developer_Use_Cases_for_AI` / `02_GitHub_Copilot_Plans_and_Features` | Staying inside the editor with Inline Chat to speed up coding and edits |
| [Stop Writing Long Prompts! GitHub Copilot Slash Commands Explained](https://youtu.be/6pq4zWYzKmE) | `02_GitHub_Copilot_Plans_and_Features` / `04_Prompt_Crafting_and_Prompt_Engineering` | Fast built-in slash commands for common developer workflows |
| [Stop Getting Generic AI Answers! GitHub Copilot Context Variables Explained (GH-300 Prep)](https://youtu.be/mjthohi-TnQ) | `04_Prompt_Crafting_and_Prompt_Engineering` | Grounding Copilot responses with `#` context variables instead of vague prompts |
| [Unlock Better AI Code with GitHub Copilot Role Prompting! (GH-300 Exam Prep)](https://youtu.be/KcE_3E6auuM) | `04_Prompt_Crafting_and_Prompt_Engineering` | Assigning personas/roles to get sharper, domain-focused answers |
| [Catch Bugs Before You Merge! GitHub Copilot Code Review Explained (GH-300 Prep)](https://youtu.be/SKw29BqhNDA) | `05_Developer_Use_Cases_for_AI` / `06_Testing_Content_Exclusions_and_Troubleshooting` | Catching issues early with AI-assisted code reviews before merging |


---

## 📚 Exam Domains & Repository Structure

Click any module below to jump directly to its domain notes, practice question breakdowns, and hands-on checklists:

| Module | Domain Folder | Core Focus Areas |
| :--- | :--- | :--- |
| **01** | [`01_Responsible_AI`](./01_Responsible_AI) | AI ethics, hallucinations, bias, insecure code risks, human-in-the-loop validation, and public code duplication filters |
| **02** | [`02_GitHub_Copilot_Plans_and_Features`](./02_GitHub_Copilot_Plans_and_Features) | Individual vs. Business vs. Enterprise plans, IDE features, Copilot Chat, Code Reviews, and Copilot CLI |
| **03** | [`03_How_GitHub_Copilot_Works_and_Handles_Data`](./03_How_GitHub_Copilot_Works_and_Handles_Data) | Context gathering (FIM), Azure proxy lifecycle, zero data retention, privacy policies, and Usage Metrics API |
| **04** | [`04_Prompt_Crafting_and_Prompt_Engineering`](./04_Prompt_Crafting_and_Prompt_Engineering) | The 4 S's, zero-shot vs. few-shot prompting, role prompting, context variables (`#file`, `#codebase`), and custom instructions |
| **05** | [`05_Developer_Use_Cases_for_AI`](./05_Developer_Use_Cases_for_AI) | Minimizing context switching, code scaffolding, refactoring, debugging (`@terminal`), documentation, and onboarding |
| **06** | [`06_Testing_Content_Exclusions_and_Troubleshooting`](./06_Testing_Content_Exclusions_and_Troubleshooting) | Generating unit tests (`/tests`), `fnmatch` content exclusion rules, and troubleshooting IDE/network issues |

---

## 🗂️ How Each Folder Is Organized

Inside each domain directory, resources follow a consistent structure for fast revision:
* **`README.md`** — Domain overview, key GH-300 exam takeaways, and a practical hands-on checklist.
* **`GH-300 Question XX - <Topic>`** — Standalone practice questions with explanations and exam-vs-reality notes (e.g., legacy `gh copilot` syntax vs. modern standalone `copilot` CLI behavior).
* **Reference PDFs & Code Demos** — Supporting question cards and runnable VS Code / Python snippets used to verify concepts live.

---

## 🛠️ Hands-On Lab Setup

To run the practical demos alongside your study notes:
1. **IDE:** Visual Studio Code with the **GitHub Copilot** and **GitHub Copilot Chat** extensions signed into an active Copilot seat.
2. **Terminal / CLI:** GitHub CLI (`gh`) and/or the standalone **GitHub Copilot CLI** (`copilot`) for testing prompt-driven command suggestions and explanations.
3. **Runtime:** Python 3.x for running local metric-parsing and prompt-testing demo scripts.

---

## 🎯 Exam Readiness Checklist

- [ ] Watch the published walkthroughs and pair them with the corresponding domain folders
- [ ] Review all domain summaries and checklists across folders `01` through `06`
- [ ] Practice identifying **Context Variables (`#`)** vs. **Chat Participants (`@`)** vs. **Slash Commands (`/`)**
- [ ] Memorize **Content Exclusion** rules (`fnmatch` patterns, repo/org admin configuration, no `.copilotignore` file)
- [ ] Distinguish **Plan & Billing** differences (Individual monthly/annual subscriptions vs. Business/Enterprise organization policies)
- [ ] Verify **Data Lifecycle & Telemetry** details (Azure-hosted proxy, HTTPS/TLS encryption, zero data retention for Business/Enterprise, Usage Metrics API acceptances)
