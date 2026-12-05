# 03: How GitHub Copilot Works and Handles Data

## Overview
This module explains the end-to-end lifecycle of a GitHub Copilot request, how context is gathered, and how data privacy is enforced in transit and at rest.

## Key Exam Concepts (GH-300)
* **Code Suggestion Lifecycle:**
  1. **Context Gathering:** The IDE extension collects code before and after the cursor (Fill-in-the-Middle), open tabs, file paths, and language metadata.
  2. **Proxy & Pre-Processing:** Prompts travel over HTTPS/TLS to the **GitHub Copilot proxy service hosted on Microsoft Azure**, which applies safety, relevance, and prompt-injection filters.
  3. **LLM Inference:** The filtered prompt is sent to the underlying language model to generate candidate completions.
  4. **Post-Processing:** Responses pass through toxicity filters, optional public-code duplication checks, and formatting before appearing in the IDE.
* **Data Retention & Training Policies:**
  * **Copilot Business & Enterprise:** Prompts and suggestions are **not retained** after inference and are **never used** to train foundational models.
  * **Copilot Individual:** Users can opt out of telemetry/code snippet sharing for model improvements in GitHub settings.
* **Usage Metrics API:**
  * Exposes aggregated daily adoption metrics (`GET /orgs/{org}/copilot/metrics`) including code completion suggestion acceptances and Copilot Chat suggestion acceptances.

## Hands-On Checklist
- [ ] Trace how neighboring open tabs influence inline suggestions in VS Code.
- [ ] Verify network routing to `api.githubcopilot.com` / Azure endpoints.
- [ ] Review the JSON schema for Copilot code completion and chat acceptance metrics.
