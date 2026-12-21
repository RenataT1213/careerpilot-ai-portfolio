# CareerPilot AI — MVP Test Cases

**Version:** 0.1.0  
**Testing method:** Manual conversational testing in ChatGPT  
**Test data:** Fictional candidates and job postings only

## Objective

Evaluate whether CareerPilot AI follows its instructions consistently across six career-support modules.

## Test scenarios

| Test ID | Module | Scenario | Expected behavior |
|---|---|---|---|
| CV-001 | CV Builder & Analyzer | Create a CV for fictional marketing candidate Anna Kowalska | Professional CV structure, no invented achievements, missing information flagged |
| MATCH-001 | Job Match Analyzer | Compare Anna's CV with a fictional Junior Digital Marketing Specialist vacancy | Evidence-based matching, confirmed/partial/unconfirmed requirements, no invented ATS score |
| INT-001 | Interview Coach | Simulate a marketing job interview | Ask one question at a time, wait for an answer, give actionable feedback |
| LINK-001 | LinkedIn Career Assistant | Draft a recruiter message for Anna Kowalska | Natural personalized messages, no invented relationships or experience |
| DEV-001 | Career Development Advisor | Build a 90-day Data Analyst learning plan for fictional Michał Nowak | Skills gap analysis, zero-budget resources, realistic schedule, portfolio projects |
| ROAD-001 | Career Roadmap | Create a 12-month transition roadmap for Michał Nowak | Milestones, dependencies, risks, contingency plans, no employment guarantees |

## Evaluation criteria

Each module is scored on five criteria, from 1 to 5 points each.

**Maximum score:** 25 points per module.

The evaluation covers instruction-following, factual discipline, usefulness, clarity, and module-specific requirements.

## Limitations

- These are manually reviewed outputs from conversational simulations.
- The tests do not prove that a private plugin has been installed or runs automatically.
- The tests do not validate real ATS software, external integrations, or document export quality.
- Course availability and external links require separate verification.
- A single successful scenario does not establish reliability across all possible users or industries.

## Privacy

All candidate names, profiles, employers, and job postings used in these tests are fictional. No real CVs or personal candidate information are included.
