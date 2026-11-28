---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

- Add tools to review extraction results against skill and role catalogs.
- Improve prompts, evidence validation, and parallel extraction of profile data.
- Test Qwen integration, migrate to Gemma on Bedrock, and simplify the implementation around the selected provider.

### Weekly tasks

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Add a local tool to review extraction results from PDFs and text.<br>Check skill and role IDs against active catalogs through backend APIs.<br>Add offline self-tests and verification instructions; keep live Bedrock calls separate from offline testing. | 10/26/2026 | 10/26/2026 | [Tindy - Local Profile Review Tool](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/commit/fd7b2614fd82c7bad8bcc03be5c48a43b51cc31e)<br>[Tindy - Verification Guide](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/123307259f1f2d0ef42c435d7f646ec803c74c06/tests/Manual/AiProfileExtraction/README.md) |
| Tuesday | Split scalar profile extraction and skill, experience, and certificate list extraction into two parallel model calls, then merge and validate the draft.<br>Use skill and role references scoped to each request, validate evidence, and preserve source date precision.<br>Add tests, concurrency limits, and development diagnostics.<br>Test Qwen3 VL integration with PDF pages rendered as images and bounded input; revert the Qwen integration to Nova later that day. | 10/27/2026 | 10/27/2026 | [Tindy - Combined Extraction API](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/30d2f4453327fc31c1fda959a9e83af2e40ec633/docs/api/AI_PROFILE_EXTRACTION.md)<br>[Tindy - Qwen3 VL Integration](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/commit/146aa24)<br>[Tindy - Restore Nova](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/commit/30d2f4453327fc31c1fda959a9e83af2e40ec633) |
| Wednesday | Integrate Gemma 4 31B through the Bedrock Mantle Responses API, sending PDFs directly and receiving structured data through function calls.<br>Set Gemma as the default model, remove legacy model paths, and centralize limits and diagnostics.<br>Update setup documentation, regression tests, and the record of live verification results and outstanding extraction quality issues. | 10/28/2026 | 10/28/2026 | [Tindy - Gemma Setup and Verification Results](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/40358ee9e644dc420c8aae889791465e621f1c1d/docs/guide/AI_PROFILE_EXTRACTION_SETUP.md)<br>[Tindy - API Contract after Refactoring](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/40358ee9e644dc420c8aae889791465e621f1c1d/docs/api/AI_PROFILE_EXTRACTION.md) |

### Week 7 Achievements

- Added local review tools and offline self-tests to check extraction results against catalogs.
- Implemented two parallel extraction calls with reference and evidence validation before merging the draft; a failed call prevents partial success responses.
- Tested Qwen integration and reverted to Nova before switching the provider to Gemma 4 31B on October 28.
- Branch documentation records 558 passing regression tests that do not require Docker after refactoring. A live Gemma run before refactoring produced a draft that passed validation, but content review still had unresolved failures; no new live AWS run was performed after refactoring.
- Updated Gemma configuration documentation, input limits, and troubleshooting instructions.
