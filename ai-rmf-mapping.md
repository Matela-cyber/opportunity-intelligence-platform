# NIST AI RMF Mapping

## 1. Purpose

This document maps the NIST AI Risk Management Framework
to the Opportunity Intelligence Platform.

The objective is to identify, assess and manage risks
throughout the AI system lifecycle.

The framework is used as voluntary risk-management
guidance. This document does not claim legal compliance
or NIST certification.

## 2. GOVERN

### Objective

Establish accountability, policies and oversight.

### Project controls

- Define who is responsible for AI system decisions.
- Keep users in control of application submissions.
- Require human review of generated CV and cover-letter drafts.
- Establish privacy and data-handling rules.
- Maintain records of important AI decisions and incidents.

### Evidence

- AI governance requirements.
- Privacy and data-handling policy.
- Human oversight rules.
- Incident records.

## 3. MAP

### Objective

Understand the system, its context, users and risks.

### System context

The platform helps job seekers discover opportunities,
understand vacancy requirements, compare jobs against
their profiles and prepare application drafts.

### Main users

- Job seekers.
- System administrators.

### Important risk areas

- Incorrect vacancy extraction.
- Unfair job matching.
- False AI-generated information.
- Personal data exposure.
- Expired vacancy information.
- Prompt injection through external vacancy content.

### Evidence

- System architecture.
- Data-flow documentation.
- Risk register.
- Intended-use and limitation documentation.

## 4. MEASURE

### Objective

Evaluate AI performance and risk.

### Proposed measurements

- Vacancy extraction accuracy.
- Job matching precision.
- Unsupported claim rate.
- Recommendation explanation quality.
- Response failure rate.
- Prompt injection resistance.
- Data access control test results.

### Evaluation approach

Use test datasets containing known job descriptions
and candidate profiles. Compare AI outputs against
expected results and record failures.

### Evidence

- Test cases.
- Evaluation datasets.
- Evaluation reports.
- Defect records.
- Model performance results.

## 5. MANAGE

### Objective

Prioritise risks and implement appropriate controls.

### Planned controls

- Validate extracted vacancy information.
- Flag missing or uncertain information.
- Prevent AI from inventing candidate qualifications.
- Require user approval before application submission.
- Apply access controls to personal information.
- Detect expired vacancies.
- Treat external vacancy content as untrusted input.
- Log and investigate significant AI failures.

### Evidence

- Implemented safeguards.
- Risk treatment records.
- Incident reports.
- Monitoring results.

## 6. Continuous Improvement

AI risks will be reviewed as the platform changes.
New models, data sources, features and users may introduce
new risks.

Risk assessments and controls must therefore be updated
throughout development and operation.

## 7. Limitations

This mapping is an initial project exercise. It does not
establish that the platform conforms to every NIST AI RMF
recommendation or meets any legal or regulatory obligation.
