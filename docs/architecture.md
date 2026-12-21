# CareerPilot AI — System Architecture

**Version:** 0.1.0  
**Architecture type:** Instruction-driven conversational AI prototype

## 1. Architecture Overview

CareerPilot AI is designed as a modular conversational assistant that coordinates six career-support workflows through a shared set of instructions.

The current MVP uses a single skill specification rather than six independent autonomous agents.

## 2. Core Components

### Shared Instruction Layer

Defines rules for:

- User intent identification and task routing
- Minimal context collection
- Factual accuracy and uncertainty handling
- Privacy and data minimization
- Localization and professional communication
- Clear and actionable output

### Functional Modules

1. **CV Builder & Analyzer:** CV creation, review, and tailoring.
2. **Job Match Analyzer:** Evidence-based job requirement comparison.
3. **Interview Coach:** Interactive interview practice and feedback.
4. **LinkedIn Career Assistant:** Professional profile and messaging support.
5. **Career Development Advisor:** Skills gap analysis and learning recommendations.
6. **Career Roadmap:** Long-term milestones and career planning.

## 3. Logical Workflow

```text
User request
    |
    v
Intent identification
    |
    v
Essential context collection
    |
    v
Module selection
    |
    v
Module-specific workflow
    |
    v
Accuracy and privacy checks
    |
    v
Structured response
    |
    v
User review and iteration
```

## 4. Project Structure

- `plugin.json` — plugin package metadata.
- `skills/careerpilot/SKILL.md` — core skill instructions.
- `README.md` — project overview and usage context.
- `tests/test_cases.md` — manual test scenarios.
- `tests/evaluation_results.md` — initial evaluation results.
- `.gitignore` — exclusions for selected local and sensitive files.

## 5. Design Decisions

### Single Core Skill

A single instruction framework was selected to keep the MVP lightweight and maintain consistent behavior across all modules.

### No External Integrations

The MVP does not require a backend server, database, authentication, or paid external services.

### Evidence-Based Guidance

The assistant must not invent candidate experience, skills, achievements, or qualifications. Missing information is treated as unverified rather than automatically absent.

### Human Review

Generated CVs, career recommendations, and professional messages require user verification before real-world use.

## 6. Data Flow and Privacy

Candidate information is provided through the conversation and used to generate task-specific responses.

The current project does not implement a dedicated candidate database or its own persistent storage system. Conversation and file handling remain subject to the hosting platform's policies and settings.

Public documentation and test examples must use fictional or anonymized data.

## 7. Limitations

- Plugin installation and automatic skill loading are not yet verified.
- No live ATS integration.
- No direct LinkedIn or job-board access.
- No verified real-time course catalog.
- No tested PDF/DOCX export pipeline.
- Initial quality evaluation is based on manual conversational simulations.

## 8. Planned Improvements

- Improve privacy safeguards and placeholder validation.
- Expand test coverage across industries and edge cases.
- Add consistent scoring rubrics and output templates.
- Explore document generation and verified external resources.
- Validate actual plugin runtime behavior when supported.

## 9. Summary

CareerPilot AI demonstrates a modular, instruction-driven approach to career assistance with emphasis on responsible AI behavior, structured workflows, and practical quality evaluation
