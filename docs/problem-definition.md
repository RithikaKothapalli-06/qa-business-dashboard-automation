
# Problem Definition

## Background

Automated testing is an important part of modern software development. CI/CD pipelines generate test execution reports that help engineering teams understand application quality and identify issues.

However, technical test reports are primarily designed for developers and QA engineers. Stakeholders from business or operations teams may not have the technical context required to interpret detailed test results.

This creates a communication gap between software testing activities and business-level visibility into application quality.

## Problem

The project addressed the difficulty of translating technical QA reports into information that could be understood by non-technical stakeholders.

The existing reporting process provided test execution information, but making that information accessible to a broader audience required an additional interpretation layer.

## Objective

The objective was to integrate Azure OpenAI into Azure DevOps CI/CD pipelines to automate the transformation of Allure test reports into business-readable QA dashboards.

## Scope

The project focused on:

- Integrating Azure OpenAI into an existing Azure DevOps pipeline.
- Working with Allure test execution reports.
- Transforming technical testing information into understandable summaries.
- Automating the generation of business-readable QA dashboards.
- Improving the accessibility of QA information for non-technical stakeholders.

## Expected Engineering Value

The approach demonstrates how generative AI can be incorporated into existing software delivery workflows to improve the communication and accessibility of engineering information.
