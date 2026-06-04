# Startup Idea Validator – Agentic Workflow in n8n

## Overview

Startup Idea Validator is an agentic workflow built using n8n that helps founders evaluate startup ideas using multiple specialized AI agents.

Instead of relying on a single prompt, the workflow decomposes the problem into multiple stages including validation, structuring, scoring, market analysis, risk assessment, pitch generation, and pivot recommendations.

The system produces a detailed startup assessment report and stores results in Google Sheets for future analysis.

---

## Problem Statement

Entrepreneurs often have startup ideas but struggle to answer questions such as:

* Is this idea viable?
* Is there a real market opportunity?
* What are the biggest risks?
* How would investors evaluate this idea?
* Should the idea be improved or pivoted?

Manually answering these questions requires significant research and expertise.

This workflow automates the process using specialized AI agents and deterministic business logic.

---

## Workflow Architecture

### 1. Form Submission

The workflow begins with a Form Trigger that collects:

* Startup Idea
* Target User
* Problem Statement
* Monetization Strategy
* Email Address

---

### 2. Input Validation (Deterministic)

The Sanitize & Guard node:

* Cleans user input
* Validates field lengths
* Validates email format
* Detects missing information

If validation fails, the workflow returns an error response immediately.

---

### 3. Agent 1 – Startup Structurer

Purpose:

Convert unstructured startup descriptions into structured JSON.

Extracts:

* Idea Summary
* Target User
* Core Problem
* Solution
* Monetization Model
* Industry
* Startup Stage

Output is validated before moving forward.

---

### 4. Agent 2 – Startup Scorer

Purpose:

Evaluate startup viability.

Scores:

* Market Potential
* Problem Importance
* Solution Quality
* Monetization Strength

Generates:

* Overall Score
* Score Reasoning
* Biggest Strength
* Biggest Weakness

Output is validated and normalized.

---

### 5. Routing Logic

Based on the overall score:

| Score Range | Category |
| ----------- | -------- |
| 70+         | Strong   |
| 40–69       | Weak     |
| Below 40    | Pivot    |

The workflow dynamically routes startups to different specialized agents.

---

### 6. Specialized AI Agents

#### Market Analyst Agent (Strong Ideas)

Provides:

* Market Size
* Growth Trends
* Competitor Analysis
* Competitive Gap
* Go-To-Market Strategy
* Best Customer Segment

---

#### Pitch Outline Agent (Strong Ideas)

Generates:

* Investor Pitch Structure
* Slide Recommendations
* Elevator Pitch

---

#### Risk Assessor Agent (Weak Ideas)

Provides:

* Risk Identification
* Risk Severity
* Mitigation Strategies
* Critical Fix Recommendations

---

#### Pivot Advisor Agent (Pivot Ideas)

Generates:

* Failure Analysis
* Three Pivot Suggestions
* Improvement Recommendations

---

### 7. Report Generator

All agent outputs are merged and transformed into an HTML report containing:

* Startup Verdict
* Scores
* Strengths
* Weaknesses
* Market Analysis
* Risk Analysis
* Elevator Pitch
* Pivot Suggestions

---

### 8. Google Sheets Logging

The workflow stores results in Google Sheets.

Stored Fields:

* Startup Summary
* Industry
* Score
* Category
* Biggest Strength
* Biggest Weakness
* Email
* Timestamp

This creates a searchable dataset of startup evaluations.

---

## Agentic Design Principles Demonstrated

### Problem Decomposition

The startup validation problem is divided into multiple specialized tasks rather than solved using a single prompt.

### Multi-Agent Architecture

Multiple AI agents perform focused responsibilities:

* Structurer
* Scorer
* Market Analyst
* Risk Assessor
* Pitch Coach
* Pivot Advisor

### Deterministic Control

Business logic is handled using code and routing:

* Validation
* Thresholds
* Score Classification
* JSON Validation
* Error Handling

### Dynamic Routing

Different startup ideas follow different execution paths based on their viability score.

### Structured Outputs

All agents return structured JSON for reliability and downstream processing.

### Persistence

Results are logged into Google Sheets for future analysis and reporting.

---

## Technologies Used

* n8n
* OpenAI GPT-4o-mini
* Google Sheets
* JavaScript Code Nodes
* Form Trigger
* Switch Nodes
* Merge Nodes
* Respond to Webhook Nodes

---

## Example Output

### Verdict

🟢 STRONG (89/100)

### Scores

* Market Score: 88
* Problem Score: 93
* Solution Score: 83
* Monetization Score: 92

### Strength

Addressing a widespread and urgent pain point for a massive target market.

### Weakness

Maintaining highly accurate and reliable AI-generated financial insights.

### Elevator Pitch

Retail investors are overwhelmed by information and lack the time for deep financial analysis. Our AI platform transforms complex financial data into rapid, actionable insights, enabling smarter investment decisions.

---

## Future Improvements

Potential enhancements include:

* Email delivery of reports
* PDF report generation
* Competitor web research
* Startup benchmarking
* CRM integration
* Investor readiness scoring
* Multi-language support

---

## Conclusion

Startup Idea Validator demonstrates how agentic workflows can combine multiple specialized AI agents with deterministic business logic to solve real-world startup evaluation challenges.

The workflow provides founders with actionable insights, structured recommendations, and data-driven startup assessments while maintaining reliability through validation, routing, and structured outputs.
