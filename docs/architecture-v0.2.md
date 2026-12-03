# Opportunity Intelligence Platform

## Architecture v0.2

## Purpose

The platform will use AI to help users discover, analyse, match and
manage career opportunities.

## Core Architecture

The system consists of:

1. Frontend
2. Backend API
3. Database
4. Job data sources
5. AI orchestration layer
6. LLM integration
7. Embedding/retrieval layer
8. Tool layer
9. Evaluation layer
10. Security controls
11. Governance controls
12. Monitoring

## AI Responsibilities

The AI layer may be used for:

- Job description analysis
- Candidate profile extraction
- Semantic job matching
- Application assistance
- Explanations
- Conversational assistance

## Non-AI Responsibilities

Important deterministic operations should remain under application
control, including:

- Authentication
- Authorisation
- Application status
- Database operations
- Validation
- Audit logging
- Critical business rules
- Security controls

## Evaluation

AI outputs will be evaluated for:

- Accuracy
- Relevance
- Completeness
- Consistency
- Grounding
- Safety

## Monitoring

The system will eventually monitor:

- Request volume
- Latency
- Errors
- AI failures
- Model usage
- Cost
- Evaluation performance
- Prompt/model versions
