# 06: Testing, Content Exclusions, and Troubleshooting

## Overview
This module covers generating automated tests with GitHub Copilot, configuring privacy safeguards via content exclusions, and troubleshooting common IDE issues.

## Key Exam Concepts (GH-300)
* **Testing with GitHub Copilot:**
  * Use `/tests` in Copilot Chat to generate unit and integration tests matching your project's test framework (e.g., `pytest`, `Jest`, `JUnit`).
  * Prompt Copilot to identify boundary conditions, null inputs, and error-handling edge cases.
* **Content Exclusions (Privacy Safeguards):**
  * Available on **Copilot Business** and **Copilot Enterprise**; configured by admins in **Repository** or **Organization Settings** on GitHub.com.
  * Uses case-insensitive `fnmatch` wildcard patterns (`*`, `**`, `?`, `[abc]`, `{a,b}`)—GitHub Copilot does **not** use a local `.copilotignore` file.
  * Excluded files are blocked from inline completions, Copilot Chat context, and code review indexing.
* **Safeguards & Troubleshooting:**
  * **Public Code Filter:** Blocks suggestions matching public GitHub code (~150+ characters).
  * **Troubleshooting Checklist:** Verify active Copilot license/seat assignment, check corporate firewall/proxy allowlists (`*.githubcopilot.com`), inspect the VS Code **GitHub Copilot** Output channel, and reload the window after updating content exclusions.

## Hands-On Checklist
- [ ] Generate a unit test suite with edge-case assertions using `/tests`.
- [ ] Write valid `fnmatch` exclusion rules for `.env` files and a `/secrets/**` directory.
- [ ] Inspect the **GitHub Copilot** log output panel in VS Code to diagnose connection or exclusion status.
