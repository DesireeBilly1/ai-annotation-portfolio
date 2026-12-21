# Week 1 — Prompt Design Logbook

**Excelerate Prompt Engineering Internship**  
**Deliverable 1**  
**Prepared by:** Desiree Billy  
**Date:** 16 October 2026

## Purpose and method

This logbook records prompt experiments across three research scenarios. Each prompt uses the Role–Context–Task–Format–Constraints (RCTFC) framework. Version 1 establishes a baseline; Version 2 adds specific structure, evidence requirements, and uncertainty handling. Output summaries are concise experiment notes based on the prompts and sample outputs; in a live workflow, the full model outputs and source checks should be saved alongside this log.

## Scenario 1: Market research

**Objective:** Understand the main factors a small online tutoring service should investigate before entering or expanding in the Nigerian market.

### Version 1 — Initial prompt
- **Role:** Act as a market research analyst.
- **Context:** A small online tutoring service is considering serving learners in Nigeria.
- **Task:** Explain the market opportunity, likely customers, competitors, and challenges.
- **Format:** Give a short report with headings and recommendations.
- **Constraints:** Be clear and practical. Avoid unsupported claims.

**Output summary — V1:** The response identified potential customer groups (school-age learners, exam candidates, adult learners), possible competitors (tutoring platforms, independent tutors, informal lessons), and common challenges such as trust, connectivity, affordability, and customer acquisition. It was useful for brainstorming but did not clearly distinguish evidence from assumptions or define a research method.

**Observations — V1:** Broad scope produced a helpful overview, but the output could be generic. No explicit time period, evidence standard, or prioritisation method was specified.

### Version 2 — Revised prompt
- **Role:** Act as a cautious market research analyst supporting a small online tutoring business.
- **Context:** The business is exploring demand in Nigeria. The intended audience is a founder with a limited budget. Treat market size and competitor details as facts only when supported by sources; otherwise label them as hypotheses.
- **Task:** Identify 3–5 customer segments, their needs and buying barriers, competitor categories and examples to verify, demand signals to investigate, and the top five low-cost validation steps. Separate known facts, assumptions, and open questions. Recommend a 2-week validation plan.
- **Format:** Use a table with columns: finding, evidence needed/source to check, confidence (high/medium/low), and business implication. End with a prioritised action list.
- **Constraints:** Do not invent statistics, prices, or competitor claims. State the date range and geography assumed. Use concise language and flag missing information.

**Output summary — V2:** The revised structure encourages segment-by-segment analysis, makes evidence gaps visible, and turns the overview into a practical validation plan. It is easier for a founder to act on because recommendations are prioritised and low-cost research steps are explicit.

**Observations — V2:** Adding evidence labels, confidence ratings, and a defined validation period improves usefulness and reduces the risk of treating plausible assumptions as facts. Follow-up research is still needed to verify competitors and demand.

**Iteration lesson:** Move from asking for a general overview to specifying the decision, evidence standard, output fields, and next actions.

## Scenario 2: Literature review

**Objective:** Organise research on how AI-assisted feedback may affect adult second-language learning, while avoiding unsupported conclusions.

### Version 1 — Initial prompt
- **Role:** Act as an academic research assistant.
- **Context:** I am exploring AI-assisted feedback for adults learning a second language.
- **Task:** Summarise the literature, benefits, limitations, and research gaps.
- **Format:** Write a short literature review with headings.
- **Constraints:** Use an academic tone and do not make up sources.

**Output summary — V1:** The response would likely group the topic into benefits (speed, availability, personalised practice), risks (inaccurate feedback, over-reliance, privacy), and evidence gaps. However, without a date range or source-selection method, the review could mix different study types and make broad claims.

**Observations — V1:** The prompt identifies the topic but does not define learner age, language context, study types, or how claims should be attributed.

### Version 2 — Revised prompt
- **Role:** Act as a critical literature-review assistant.
- **Context:** The review concerns adult second-language learners using AI-generated feedback on writing or speaking. The output will inform a beginner research brief, not a systematic review.
- **Task:** Propose a transparent search strategy; organise findings by feedback type, measured learning outcome, study design, and limitations; identify agreements, disagreements, and research gaps. If sources are supplied, use only those sources for study-specific claims. If no sources are supplied, give search terms and inclusion criteria rather than inventing citations.
- **Format:** Provide (1) scope and search plan, (2) evidence matrix, (3) thematic synthesis, (4) limitations, and (5) research questions for further study.
- **Constraints:** Distinguish evidence from interpretation. Do not fabricate authors, titles, publication dates, quotations, or statistics. Note that findings may not generalise across languages or proficiency levels.

**Output summary — V2:** The revised prompt creates a more reproducible review plan and a structured evidence matrix. It avoids fake references by requiring a search strategy when no source set is available and asks for differences between study designs and outcomes.

**Observations — V2:** Source-handling rules and scope boundaries improve academic reliability. A real review still requires database searching, reading original studies, and verifying bibliographic details.

**Iteration lesson:** A literature-review prompt should define scope, evidence handling, synthesis categories, and what to do when source material is missing.

## Scenario 3: Policy and trend analysis

**Objective:** Assess possible implications of a policy or technology trend for remote-work opportunities in Nigeria.

### Version 1 — Initial prompt
- **Role:** Act as a policy analyst.
- **Context:** Remote work and digital skills are changing employment opportunities in Nigeria.
- **Task:** Explain major trends, policy implications, and recommendations.
- **Format:** Write an executive summary with bullet points.
- **Constraints:** Be balanced and concise.

**Output summary — V1:** The response would likely discuss digital skills, internet access, online work opportunities, and barriers such as infrastructure and skills mismatch. It may provide general recommendations without distinguishing policy evidence, stakeholder perspectives, or short- versus long-term impacts.

**Observations — V1:** The topic is relevant but broad. No policy jurisdiction, time horizon, stakeholder groups, or evidence hierarchy is specified.

### Version 2 — Revised prompt
- **Role:** Act as a neutral policy and technology-trend analyst.
- **Context:** Prepare a briefing for a Nigerian training programme considering how remote work and AI tools may affect entry-level digital employment. Focus on Nigeria and the next 1–3 years; clearly date any current claims.
- **Task:** Identify 3–5 relevant trends, potential benefits and risks, affected stakeholder groups, policy or programme options, and indicators that could be monitored. Separate observed evidence from projections and explain major uncertainties.
- **Format:** Start with a 150-word executive summary, then a table with trend, evidence/source to verify, affected groups, opportunity, risk, and possible response. Finish with three practical recommendations and a monitoring checklist.
- **Constraints:** Do not invent policy provisions, employment figures, or forecasts. Prefer official statistics, policy documents, and reputable research. If current evidence is unavailable, state what needs verification.

**Output summary — V2:** The revised prompt yields a more decision-oriented briefing: it names the audience and geography, defines a time horizon, includes stakeholder impacts and monitoring indicators, and separates observations from projections.

**Observations — V2:** The added context and evidence hierarchy reduce ambiguity. Policy recommendations should still be checked against current Nigerian laws, official data, and the programme's resources.

**Iteration lesson:** For policy analysis, specify jurisdiction, time horizon, stakeholders, source priorities, uncertainty, and measurable indicators.

## Cross-scenario findings

- RCTFC helps convert a vague request into a prompt with a clear role, decision context, task, output structure, and boundaries.
- Version 2 prompts were more actionable because they defined evidence expectations and asked the model to expose uncertainty rather than hide it.
- Format instructions matter: tables and prioritised action lists make outputs easier to compare and use.
- Constraints such as “do not invent statistics or citations” are useful safeguards, but they do not replace independent verification.
- Iteration should be documented: keep the original prompt, state what changed, review the output, and record what still needs human checking.

## Recommended experiment record for future use

For each future run, record the date, model/tool, exact prompt text, source material supplied, output excerpt or file, evaluation criteria, score, observed errors, and the next change. This makes the logbook more reproducible.
