# CareerPilot AI

**AI-powered career preparation assistant | MVP v0.1.0**

CareerPilot AI is a modular, instruction-driven AI assistant designed to support candidates throughout their career journey — from CV preparation and job matching to interview practice, professional networking, learning plans, and long-term career development.

## Project Overview

The project explores how structured AI instructions can deliver consistent, practical, and responsible career guidance across different industries and experience levels.

**Current status:** Conversational MVP developed and manually tested in ChatGPT. Private plugin installation and runtime execution have not yet been validated.

## Core Features

| Module | Description |
|---|---|
| CV Builder & Analyzer | Creates, reviews, and tailors CV content while identifying missing information |
| Job Match Analyzer | Compares candidate evidence with job requirements and identifies skill gaps |
| Interview Coach | Conducts interactive interview practice with one question at a time |
| LinkedIn Career Assistant | Helps optimize professional profiles and draft personalized recruiter messages |
| Career Development Advisor | Creates skills gap analyses, learning plans, and budget-aware course recommendations |
| Career Roadmap | Builds structured career development plans with milestones and contingency options |

## How It Works

CareerPilot AI uses a shared instruction framework to:

1. Identify the user's career-related objective.
2. Collect only essential context.
3. Distinguish supplied facts from assumptions and missing evidence.
4. Activate the relevant conversational module.
5. Provide practical, structured recommendations.
6. Encourage verification before using generated content in real applications.

The MVP does not use a backend server, database, external authentication, or automated third-party integrations.

## Repository Structure

```text
careerpilot-ai/
├── plugin.json
├── skills/
│   └── careerpilot/
│       └── SKILL.md
├── tests/
│   ├── test_cases.md
│   └── evaluation_results.md
├── .gitignore
└── README.md
```

## MVP Evaluation

Six modules were evaluated through manual conversational tests using fictional candidate profiles and job postings.

| Module | Manual score |
|---|---:|
| CV Builder & Analyzer | 23/25 |
| Job Match Analyzer | 23/25 |
| Interview Coach | 23/25 |
| LinkedIn Career Assistant | 23/25 |
| Career Development Advisor | 24/25 |
| Career Roadmap | 25/25 |
| **Total** | **141/150 (94%)** |

These scores represent indicative assessments of selected responses. They are **not** independent reliability metrics or evidence of successful plugin installation.

Detailed scenarios and evaluation notes are available in the `tests/` directory.

## Responsible AI and Privacy

CareerPilot AI follows several design principles:

- Do not fabricate professional experience, qualifications, achievements, or skills.
- Clearly distinguish confirmed information from missing evidence.
- Avoid presenting estimated job-match scores as real ATS results.
- Minimize collection of personal information.
- Use fictional or anonymized data in examples and testing.
- Verify external learning resources before presenting their availability or pricing as current facts.
- Avoid guarantees of employment, promotion, or certification.

No real candidate CVs or personal records are intended to be stored in this repository.

## Known Limitations

- The current version is an instruction-based conversational prototype.
- Plugin installation and automatic skill loading have not been validated.
- PDF/DOCX export quality has not been tested.
- Live job listings, ATS systems, LinkedIn, and course platforms are not integrated.
- Initial evaluation covers a small number of fictional scenarios.
- AI-generated recommendations require user review.

## Roadmap

- **v0.1.1:** Improve privacy guidance, placeholder checks, and consistency of module outputs.
- **v0.2.0:** Expand testing across industries, languages, and edge cases.
- **Future:** Explore document export, verified learning resources, and supported integrations.

## Project Purpose

CareerPilot AI was developed as a practical AI portfolio project focused on prompt engineering, modular assistant design, responsible AI behavior, conversational workflow design, and manual quality evaluation.

## License

No open-source license has been assigned at this stage
