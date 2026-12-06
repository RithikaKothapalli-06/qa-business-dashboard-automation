
# Technical Methodology

## Overview

The implementation followed an integration-oriented approach, connecting an existing CI/CD workflow with an AI-assisted QA reporting process.

Rather than changing the underlying test execution process, the focus was on making the resulting test information easier to interpret.

## Methodology

### 1. CI/CD Integration

Azure DevOps was used as the execution environment for integrating the QA reporting workflow.

The AI-assisted reporting capability was incorporated into the existing pipeline.

### 2. Test Report Integration

Allure test reports served as the source of testing information.

These reports provided the technical context required for the subsequent reporting process.

### 3. AI-Assisted Processing

Azure OpenAI was integrated to support the transformation of technical test information into business-readable summaries.

This introduced an LLM-based interpretation layer into the reporting workflow.

### 4. Dashboard Presentation

The processed information was used to generate QA dashboards intended to make test outcomes easier to understand for non-technical stakeholders.

## Methodological Considerations

The approach highlights several considerations when applying LLMs to software quality reporting:

- Preserving the meaning of the original test results.
- Making generated summaries understandable without losing important technical context.
- Integrating AI capabilities into an existing development workflow.
- Ensuring that generated information remains useful to its intended audience.

## Implementation Boundary

This document describes the confirmed high-level methodology.

Specific prompt structures, report parsing logic, data transformations and dashboard implementation details are not included because they have not been independently documented here.
