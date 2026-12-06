
# Challenges and Engineering Considerations

## 1. Technical Reports vs. Business Communication

**Challenge**

Automated test reports contain technical information that is useful to engineering teams but may not be easy for business stakeholders to interpret.

**Approach**

Integrated Azure OpenAI into the reporting workflow to support the transformation of technical testing information into business-readable summaries.

## 2. Integrating AI into an Existing CI/CD Workflow

**Challenge**

Introducing AI capabilities into an existing software delivery process requires consideration of how the additional processing fits into the established pipeline.

**Approach**

Integrated Azure OpenAI within Azure DevOps CI/CD pipelines, connecting the AI-assisted reporting process with the existing Allure reporting workflow.

## 3. Maintaining the Meaning of Test Results

**Engineering Consideration**

AI-generated summaries should communicate the original testing outcomes accurately. A readable explanation should not change the meaning of the underlying test information.

**Consideration**

The relationship between the original Allure report and its generated business-readable representation is an important aspect of the system design.

## 4. Different Stakeholder Requirements

**Challenge**

Developers, QA engineers and business stakeholders consume testing information at different levels of technical detail.

**Approach**

The project focused on making QA information more accessible to non-technical stakeholders through automated dashboard generation.

## Lessons Learned

- LLMs can be integrated into existing engineering workflows.
- The usefulness of AI-generated output depends on the quality and context of the source information.
- Reporting systems need to consider the needs of their intended audience.
- AI-assisted engineering tools should complement existing processes rather than unnecessarily replace them.
