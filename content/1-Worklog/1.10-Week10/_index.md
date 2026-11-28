---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

- Study queues and notifications after Lambda, IAM, and CloudFormation foundations.
- Relate asynchronous processing, validation, and monitoring to Tindy.

### Weekly tasks

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Study producers, consumers, queues, and topics; distinguish SQS from SNS.<br>Review sending, receiving, and deleting messages, plus retries, visibility timeouts, and dead-letter queues. | 11/16/2026 | 11/16/2026 | [FCJ - SNS and SQS](https://000077.awsfcaj.com/) |
| Tuesday | Office session: outline Tindy's document processing flow and identify possible queue boundaries.<br>Discuss status tracking, duplicate messages, and user-facing errors; record options requiring verification. | 11/17/2026 | 11/17/2026 | [FCJ - SNS and SQS](https://000077.awsfcaj.com/) |
| Thursday | Review the extraction output schema and evidence validation.<br>Prepare missing-data, conflicting-data, and oversized-input cases for prompt evaluation; distinguish offline tests from live Bedrock calls. | 11/19/2026 | 11/19/2026 | [Tindy - Testing guide](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/123307259f1f2d0ef42c435d7f646ec803c74c06/tests/Manual/AiProfileExtraction/README.md) |
| Friday | Review CloudWatch logs and metrics after mapping the application flow.<br>Propose extraction diagnostics such as duration, status, and error type, without logging CV content or secrets. | 11/20/2026 | 11/20/2026 | [FCJ - CloudWatch](https://000008.awsfcaj.com/) |

### Week 10 Achievements

- Distinguished SQS queues from SNS notifications, including retries and dead-letter queues.
- Outlined Tindy document processing and discussed status tracking.
- Prepared extraction evaluation cases and diagnostic log fields.
