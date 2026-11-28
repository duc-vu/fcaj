---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

- Practice with AWS Lambda and explore using Lambda functions to automate tasks on AWS.
- Build an API that extracts profile drafts from PDF CVs or text for Tindy.
- Integrate Amazon Bedrock with Amazon Nova 2 Lite and validate output against active skill and role catalogs.
- Design the flow so users review suggestions before saving their profiles.

### Weekly tasks

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Practice with AWS Lambda.<br>Explore task automation with Lambda functions, referring to the example of starting and stopping EC2 instances to optimize costs. | 10/19/2026 | 10/19/2026 | [FCJ - Optimizing EC2 Costs with Lambda](https://000022.awsfcaj.com/) |
| Friday | Build `POST /api/ai/extract-profile` to accept PDF CVs or text, with authentication and input validation.<br>Integrate Amazon Nova 2 Lite through Amazon Bedrock to extract profile information, skills, experiences, and certificates.<br>Validate drafts against the schema and active catalogs; return warnings for missing or conflicting information.<br>Add configuration instructions and document the review-before-save workflow. | 10/23/2026 | 10/23/2026 | [Tindy - Profile Extraction API on October 23](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/71590d85524e47b07d01254d00a7d7dba9344101/docs/api/AI_PROFILE_EXTRACTION.md)<br>[Tindy - Nova and Bedrock Setup](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/71590d85524e47b07d01254d00a7d7dba9344101/docs/guide/AI_PROFILE_EXTRACTION_SETUP.md) |

### Week 6 Achievements

- Practiced with AWS Lambda and gained initial familiarity with its use in automating tasks on AWS.
- Built the initial profile extraction API, returning drafts containing profile information, experiences, certificates, and warnings.
- Integrated Nova 2 Lite with Bedrock and added input, output, skill, and role validation against active catalogs.
- Returned extraction results for user review without automatically persisting drafts to the database.
- Added setup documentation and an API contract to support integration and verification.
