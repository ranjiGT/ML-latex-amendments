# 01: Responsible AI with GitHub Copilot

## Overview
This module covers the ethical principles, limitations, and verification practices required to use GitHub Copilot safely and responsibly in software development.

## Key Exam Concepts (GH-300)
* **Core Responsible AI Principles:** Fairness, reliability and safety, privacy and security, inclusiveness, transparency, and accountability.
* **Risks & Limitations of Generative AI:**
  * **Hallucinations:** LLMs predict statistically probable tokens rather than verifying truth; they can invent non-existent APIs, packages, or logic.
  * **Bias & Representation:** Training data can reflect historical biases or outdated patterns.
  * **Insecure Code Patterns:** Models may reproduce insecure defaults (e.g., hardcoded secrets, SQL injection, weak cryptography) if prompted carelessly.
* **Human-in-the-Loop Validation:** Developers remain accountable for all merged code. Every suggestion must be reviewed, tested, and verified before committing.
* **Mitigation Strategies:**
  * Enable **duplication detection** (public code matching filter).
  * Pair Copilot with automated linters, SAST security scanners, and unit tests.
  * Avoid sharing credentials, PII, or proprietary secrets in prompts.

## Hands-On Checklist
- [ ] Review an AI-generated function for edge cases and security vulnerabilities.
- [ ] Verify package names and library methods against official documentation before installing.
- [ ] Check public code matching settings in your GitHub account/organization.
