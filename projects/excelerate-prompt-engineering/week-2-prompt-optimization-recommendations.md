# Publish Week 2 optimization recommendations

Source: Excelerate Prompt Engineering Internship portfolio document.

<PARSED TEXT FOR PAGE: 1 / 7>
    WEEK 2: PROMPT EXPERIMENTATION,
 OUTPUT EVALUATION & OPTIMIZATION
                      Excelerate Prompt Engineering Internship

                              Prepared by: Desiree Billy Udo-Inyang
Research task: Market research for a small online tutoring service considering the Nigerian market
                                Submission date: 22 October 2026




                                     WEEK 2 SUBMISSION




                      Excelerate Prompt Engineering Internship | Week 2 |
<PARSED TEXT FOR PAGE: 2 / 7>
DELIVERABLE 1: PROMPT EXPERIMENTATION REPORT
1. Objective
The objective was to compare three prompt designs for the same market-research task and identify
which produced the most useful, clear, complete, and responsible response for a small business founder.

2. Research task
A small online tutoring service is considering serving learners in Nigeria. The founder needs a practical
preliminary assessment of potential customer groups, competition, challenges, and low-cost ways to test
demand. Unsupported statistics or assumptions could lead to poor business decisions.

3. Prompt variations tested

Prompt A — Basic structured prompt
  Act as a market research analyst.

  Context: A small online tutoring service is considering serving learners in Nigeria.

  Task: Explain the market opportunity, likely customers, competitors, and challenges.

  Format: Write a short report with headings and recommendations.

  Constraints: Be clear and practical. Avoid unsupported claims.

Prompt B — Audience- and action-focused prompt
  Act as a market research analyst advising a small business founder.

  Context: A small online tutoring service is exploring the Nigerian market. The founder has a limited
  budget and needs practical information before deciding whether to test the idea.

  Task: Identify likely customer segments, their needs, competitor categories, barriers to adoption, and
  practical ways to validate demand.

  Format: Use sections for opportunity, customer segments, competition, barriers, and next steps.

  Constraints: Be concise. Separate general observations from assumptions. Do not invent statistics or
  market-size figures.

Prompt C — Evidence-led, decision-focused prompt
  Act as a cautious market research analyst supporting a small online tutoring business.

  Context: The business is exploring demand in Nigeria. The audience is a founder with a limited
  budget. Treat market size and competitor details as facts only when supported by sources; otherwise
  label them as hypotheses.

  Task: Identify 3–5 customer segments, their needs and buying barriers, competitor categories to
  investigate, demand signals, and the five most useful low-cost validation steps. Separate facts,
  assumptions, and open questions. Recommend a two-week validation plan.



                          Excelerate Prompt Engineering Internship | Week 2 |
<PARSED TEXT FOR PAGE: 3 / 7>
  Format: Use a table with columns: finding, evidence/source to verify, confidence (high/medium/low),
  and business implication. End with a prioritised action list.

  Constraints: Do not invent statistics, prices, or competitor claims. State assumptions and evidence
  gaps. If current sources are unavailable, list what needs verification.

4. Output summaries

Output from Prompt A
The response identified broad possible customer groups, including school-age learners, examination
candidates, and adults. It noted alternatives such as tutoring platforms, independent tutors, and
informal lessons. It highlighted affordability, internet access, trust, and customer acquisition as possible
challenges. The response was understandable but general and offered limited guidance on validating
claims.

Output from Prompt B
The response was more closely tailored to a founder with a limited budget. It gave more attention to
customer needs, barriers, and practical next steps, including interviews, competitor review, a small pilot,
and exploring willingness to pay. It was more actionable than Prompt A, although evidence
requirements and confidence levels were not mapped as explicitly as in Prompt C.

Output from Prompt C
The response organised the task around customer segments, likely needs and barriers, evidence to
verify, confidence levels, and business implications. It identified useful demand signals such as
enquiries, interview feedback, trial-lesson requests, and willingness to discuss payment. It distinguished
general education or connectivity context from direct evidence that customers would buy this particular
service.

5. Comparison and findings
Prompt A was easiest to write but left more room for generic content. Prompt B improved relevance by
specifying the founder’s limited budget and asking for validation steps. Prompt C performed best overall
because it defined evidence rules, required assumptions and gaps to be labelled, specified a useful
output structure, and connected findings to a short validation plan.

6. Key learning
Prompt quality improved when the instruction specified the audience, decision, evidence standards,
output structure, and practical next steps. Constraints against invented figures and unsupported claims
reduced the risk of a polished but misleading response.




                          Excelerate Prompt Engineering Internship | Week 2 |
<PARSED TEXT FOR PAGE: 4 / 7>
DELIVERABLE 2: OUTPUT EVALUATION MATRIX
1. Evaluation methodology
The three outputs were assessed using a consistent seven-criterion rubric. Each criterion received a
score from 1 to 5: 1 = weak, 2 = limited, 3 = adequate, 4 = strong, and 5 = excellent. Scores are
comparative judgements based on the outputs generated for this experiment, not external market
validation.

2. Criteria and weights
Accuracy and factual caution: 20%; clarity: 15%; completeness: 15%; relevance to the founder’s decision:
15%; structure and usability: 10%; protection against hallucination: 15%; and protection against bias or
overgeneralisation: 10%. Weighted totals were calculated by multiplying each score by its criterion
weight and dividing by five.

3. Scoring matrix
Accuracy and factual caution: Prompt A: 3/5 | Prompt B: 4/5 | Prompt C: 4/5

Clarity: Prompt A: 4/5 | Prompt B: 4/5 | Prompt C: 5/5

Completeness: Prompt A: 3/5 | Prompt B: 4/5 | Prompt C: 5/5

Relevance: Prompt A: 3/5 | Prompt B: 4/5 | Prompt C: 5/5

Structure and usability: Prompt A: 3/5 | Prompt B: 4/5 | Prompt C: 5/5

Hallucination-risk protection: Prompt A: 2/5 | Prompt B: 3/5 | Prompt C: 4/5

Bias-risk protection: Prompt A: 3/5 | Prompt B: 3/5 | Prompt C: 4/5

4. Weighted results
Prompt A — 60/100
Prompt B — 75/100
Prompt C — 91/100

5. Interpretation
Prompt A scored 60/100 because it was clear but broad, with relatively weak safeguards against
unsupported generalisations. Prompt B scored 75/100 because it was more relevant and actionable,
while leaving some evidence and confidence requirements implicit. Prompt C scored 91/100 because it
gave the clearest structure, asked for evidence gaps and confidence levels, and connected the analysis to
low-cost validation actions. It did not score 100 because a prompt cannot guarantee that every claim is
verified or that every bias is eliminated.

6. Best-performing prompt
Prompt C was the best-performing prompt in this comparison. Its main advantage was the combination
of role, audience, decision context, evidence rules, output structure, and a practical validation plan.
Important factual claims and competitor details should still be checked against current, credible sources
before real business decisions are made.


                          Excelerate Prompt Engineering Internship | Week 2 |
<PARSED TEXT FOR PAGE: 5 / 7>
Excelerate Prompt Engineering Internship | Week 2 |
<PARSED TEXT FOR PAGE: 6 / 7>
DELIVERABLE 3: PROMPT OPTIMIZATION RECOMMENDATIONS
1. Executive summary
The experiment compared three prompts for preliminary market research about an online tutoring
service exploring Nigeria. The basic prompt produced an overview but remained general. Adding the
founder’s budget constraints and validation steps improved the result. The evidence-led prompt
performed best because it required assumptions and unknowns to be identified, discouraged invented
statistics, and linked findings to a two-week validation plan. Comparative scores were 60/100 for Prompt
A, 75/100 for Prompt B, and 91/100 for Prompt C.

2. Main insights
First, context matters: specifying the intended user and decision helps the model prioritise relevant
information. Second, explicit evidence rules matter in market research, where plausible claims can be
mistaken for verified facts. Third, a defined output format improves usability. Fourth, actionable next
steps make a response more valuable than a general description. Finally, a strong prompt reduces risk
but does not replace source verification or human judgement.

3. Recommended prompt-writing best practices
    Define the role and audience clearly.
    State the context, constraints, and decision the output should support.
    Break the task into specific deliverables.
    Require a clear structure, such as a table followed by a prioritised action list.
    Separate facts, assumptions, hypotheses, and unanswered questions.
    Prohibit invented figures, prices, sources, and competitor claims.
    Request sources for material factual claims when current information is available.
    Ask for confidence levels and evidence gaps, but do not treat confidence labels as proof.
    End with practical, low-cost actions and measurable indicators.
    Review the output critically before using it in a real business decision.

4. Lessons learned
The most effective prompt was not simply the longest; it was the one that most clearly defined the task,
evidence standards, output format, and decision purpose. More words are useful only when they reduce
ambiguity or improve accountability. A structured prompt also makes evaluation more consistent
because requirements can be matched directly against the output.

5. Future testing plan
The next round should test whether the optimised prompt produces similarly useful results across fresh
runs and whether source requests lead to verifiable evidence. The plan is to (1) rerun Prompt C; (2)
check cited sources and key factual claims; (3) compare the output against a checklist; (4) ask a reviewer
to score it using the same rubric; and (5) revise instructions that repeatedly produce missing, vague, or
unsupported content. Future testing can also compare outputs from different AI systems using the same
prompt and criteria.

6. Optimized prompt for future use
    Role: Act as a cautious market research analyst advising a founder of a small online tutoring business.


                            Excelerate Prompt Engineering Internship | Week 2 |
<PARSED TEXT FOR PAGE: 7 / 7>
  Context: The founder is considering serving learners in Nigeria and has a limited budget. The
  immediate goal is to determine whether there is enough evidence of customer interest to justify a
  small pilot.

  Task: Identify 3–5 plausible customer segments, their likely learning needs, potential buying barriers,
  competitor categories to investigate, demand signals, and five useful low-cost validation steps.

  Evidence rules:
  • Separate verified facts, reasonable assumptions, and unanswered questions.
  • Do not invent statistics, prices, market shares, competitor features, or customer opinions.
  • When sources are available, provide source names and direct links for material factual claims.
  • Label claims as unverified when they cannot be checked.
  • Do not treat general education or internet-connectivity statistics as direct proof of demand for this
  particular service.

  Output format: Begin with an executive summary. Present a table with columns for customer segment,
  likely need, potential barrier, evidence available, evidence still needed, confidence level, and business
  implication. Then list competitor categories to investigate and the information to compare. Finish with
  a two-week validation plan stating each action, the participant or evidence source, the expected
  output, and the decision it will inform.

  Decision criteria: Recommend three to five measurable indicators to track. Do not invent success
  thresholds; explain that the founder should set them before collecting results.

  Style: Use concise, professional language. Prioritise practical actions, identify limitations, and avoid
  overstating confidence.

7. Conclusion
This experiment demonstrates that prompt engineering is iterative: define the task, add context and
constraints, evaluate the output against explicit criteria, and refine the prompt based on observed
weaknesses. Prompt C is recommended as the starting point because it balances practical usefulness
with evidence awareness and clear structure.




                            Excelerate Prompt Engineering Internship | Week 2 |
