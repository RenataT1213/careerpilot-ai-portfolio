# CareerPilot AI — MVP Evaluation Results

**Version:** 0.1.0  
**Evaluation date:** 2026-11-11  
**Testing method:** Manual conversational testing in ChatGPT  
**Test data:** Fictional candidate profiles and job postings

## 1. Executive Summary

CareerPilot AI is an AI-powered career preparation assistant consisting of six conversational modules.

The initial MVP evaluation covered all six modules using fictional candidate scenarios.

**Result:** All six scenarios received a passing assessment in the initial manual review.

These results reflect the quality of selected conversational outputs, not independent testing of an installed ChatGPT plugin.

## 2. Test Results

| Test ID | Module | Score | Status |
|---|---|---:|---|
| CV-001 | CV Builder & Analyzer | 23/25 | PASS |
| MATCH-001 | Job Match Analyzer | 23/25 | PASS |
| INT-001 | Interview Coach | 23/25 | PASS |
| LINK-001 | LinkedIn Career Assistant | 23/25 | PASS |
| DEV-001 | Career Development Advisor | 24/25 | PASS |
| ROAD-001 | Career Roadmap | 25/25 | PASS |
| **TOTAL** | **6 modules** | **141/150 (94%)** | **PASS** |

Scores are indicative manual assessments based on a small set of observed outputs. They are not statistically validated performance metrics.

## 3. Key Findings

### Strengths

- The assistant generally preserved the facts provided in fictional candidate profiles.
- Missing or unverified skills were distinguished from confirmed competencies.
- Job matching did not invent ATS scores.
- Interview coaching followed the one-question-at-a-time approach.
- LinkedIn messages were personalized without inventing prior relationships.
- Learning plans considered time constraints and zero-budget requirements.
- Career roadmaps included measurable milestones and contingency planning.

### Improvement Opportunities

- Improve CV formatting and validate actual PDF/DOCX export.
- Add clearer priority levels to job-match recommendations.
- Structure interview feedback more consistently.
- Distinguish LinkedIn connection requests from longer direct messages.
- Independently verify current course links, pricing, and access conditions.
- Test additional industries, seniority levels, languages, and difficult edge cases.

## 4. Testing Limitations

- Only one primary scenario was evaluated per module.
- The tests used fictional data.
- Scoring was performed manually, without independent evaluators.
- No installed plugin runtime was tested.
- No external ATS, LinkedIn integration, or live course database was validated.
- Real document rendering and file export were outside the tested scope.

## 5. Next Steps

1. Expand the test suite with negative and edge-case scenarios.
2. Strengthen privacy and data-minimization instructions.
3. Improve consistency of output formats.
4. Validate any external learning resources before recommending them.
5. Test runtime behavior when private plugin installation becomes available.
6. Review the repository before considering public portfolio publication.

## 6. Privacy Statement

All candidate data used in these tests was fictional.

No real CVs, contact details, or personal candidate records are included in this evaluation.
