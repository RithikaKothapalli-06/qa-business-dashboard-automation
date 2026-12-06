
# Technology Decisions

## Overview

The project used technologies that connected the existing software testing workflow with an AI-assisted reporting capability.

The following decisions reflect the confirmed technology stack and the role of each component.

## Technology Stack

| Technology | Role | Reason for Use |
|---|---|---|
| Azure DevOps | CI/CD | Existing pipeline environment for integrating the workflow |
| Allure | Test Reporting | Source of automated test execution reports |
| Azure OpenAI | LLM Integration | AI-assisted interpretation of technical test information |

## Technology Considerations

### Azure DevOps

The integration was implemented within the existing CI/CD environment.

This allowed the AI-assisted reporting capability to form part of the software delivery workflow.

### Allure

Allure was used as the test reporting source.

Keeping the existing reporting layer allowed the project to build on available test execution information rather than introduce a replacement reporting system.

### Azure OpenAI

Azure OpenAI provided the LLM capability required for transforming technical test information into more accessible summaries.

Its integration demonstrated the application of enterprise LLM services to an engineering workflow.

## Architectural Principle

The main architectural consideration was to extend the existing testing and reporting process with AI-assisted interpretation rather than replace the underlying testing infrastructure.
