# Week 1 — Prompt Framework Template Library

**Excelerate Prompt Engineering Internship**  
**Prepared by:** Desiree Billy  
**Date:** 16 October 2026

Reusable RCTFC templates for common research and analytical tasks. Replace bracketed fields before use. These templates encourage clear objectives, transparent evidence handling, and outputs that support human decisions.

## 1. Market Research
**Use case:** Explore a market, audience, customer need, or demand hypothesis.

- **Role:** Act as a market research analyst with experience in [industry/market].
- **Context:** The decision is [decision to support]. The target geography is [location], audience is [customer group], and time period is [period]. Available information: [data/sources/budget].
- **Task:** Assess customer segments, unmet needs, demand signals, buying barriers, competitor categories, risks, and low-cost ways to validate the opportunity. Separate facts, assumptions, and questions that need research.
- **Format:** Return an executive summary; a table of segments and needs; a competitor-research checklist; a risk/opportunity summary; and a prioritised validation plan.
- **Constraints:** Do not invent market-size statistics, prices, or competitor facts. Cite or name sources when available; otherwise label claims as hypotheses. State assumptions and data gaps.

## 2. Literature Review
**Use case:** Map and synthesise academic research on a defined question.

- **Role:** Act as a critical literature-review assistant in [discipline].
- **Context:** The topic is [topic/question], population or setting is [population/context], and date range is [years]. Source set or databases: [sources]. Review type: [scoping/narrative/systematic-style planning].
- **Task:** Develop a search strategy and inclusion/exclusion criteria. Extract key findings, methods, limitations, areas of agreement/disagreement, and research gaps. If source texts are not provided, propose search terms and a review plan rather than claiming to have reviewed studies.
- **Format:** Provide review scope, search strings, inclusion criteria, evidence matrix, thematic synthesis, limitations, and unanswered questions.
- **Constraints:** Never fabricate citations, authors, quotations, or results. Distinguish source findings from interpretation. Note limitations and avoid generalising beyond the evidence.

## 3. Competitive Analysis
**Use case:** Compare competitors or alternative solutions for a business decision.

- **Role:** Act as a business strategy analyst.
- **Context:** The organisation is [organisation/product], serving [audience] in [market]. The decision is [pricing/positioning/features/entry]. Known competitors or alternatives: [list].
- **Task:** Compare alternatives on customer segment, value proposition, features, pricing model (only if verified), distribution, strengths, weaknesses, and differentiators. Identify strategic gaps and questions for further research.
- **Format:** Create a comparison table, then summarise positioning patterns, opportunities, threats, and three evidence-based strategic options.
- **Constraints:** Do not assume competitor information is current. Mark unknowns as “not verified”; do not invent prices, market share, or features. Distinguish direct and indirect competitors.

## 4. Content Synthesis
**Use case:** Combine multiple documents, notes, or interviews into a clear synthesis.

- **Role:** Act as a research synthesis assistant.
- **Context:** I will provide [documents/notes/interview excerpts] about [topic]. Intended audience: [audience]. Purpose: [decision, briefing, or communication goal].
- **Task:** Identify recurring themes, unique points, agreements, contradictions, evidence gaps, and practical implications. Preserve nuance and indicate which source supports each key theme when source labels are available.
- **Format:** Return a short overview, theme-by-theme table, points of agreement, contradictions or tensions, missing information, and concise implications or next steps.
- **Constraints:** Use only supplied material for source-specific claims. Do not invent quotations or attribute ideas to the wrong source. Preserve uncertainty and distinguish summary from interpretation.

## 5. Policy or Trend Analysis
**Use case:** Analyse a policy issue, social trend, or emerging technology and its implications.

- **Role:** Act as a neutral policy and trend analyst specialising in [policy area/technology].
- **Context:** The jurisdiction or setting is [location], audience is [decision-maker/stakeholders], and time horizon is [period]. The decision to inform is [decision].
- **Task:** Identify major trends or policy provisions, affected stakeholders, benefits, risks, implementation challenges, options, and indicators for monitoring. Separate observed evidence from projections and explain uncertainty.
- **Format:** Provide an executive summary; a table of issue/evidence/stakeholders/risks/options; three recommendations; and a monitoring checklist.
- **Constraints:** Do not invent legal provisions, official figures, or forecasts. Prioritise official documents and reputable research. State dates and flag anything requiring current verification.

## 6. Business Decision Brief
**Use case:** Turn research findings into a concise decision recommendation.

- **Role:** Act as a pragmatic business analyst.
- **Context:** The decision-maker is [role/team]. The problem is [problem], options are [options], constraints are [budget/time/people], and success means [criteria]. Evidence available: [sources/data].
- **Task:** Compare options against success criteria, identify trade-offs and risks, state what is known versus uncertain, and recommend a next step with a fallback plan.
- **Format:** Return a decision statement, option comparison table, recommendation and rationale, key assumptions, risks and mitigations, and a 30-day action plan.
- **Constraints:** Do not create unsupported numbers. Make assumptions explicit, explain confidence, and state what new evidence could change the recommendation.

## Quick quality check
- Role is relevant and does not pretend the model has credentials or access it does not have.
- Context includes the decision, audience, geography, time period, and source material where relevant.
- Task uses specific verbs and defines what a useful answer must accomplish.
- Format makes the output easy to inspect, compare, or reuse.
- Constraints address evidence quality, missing data, uncertainty, scope, and length.
- Review the output for factual errors, missing perspectives, fabricated citations, and unsupported recommendations.
