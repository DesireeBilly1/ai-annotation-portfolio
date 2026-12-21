# Week 2 — Output Evaluation Matrix

<PARSED TEXT FOR PAGE: 1 / 10>
         WEEK 2 DELIVERABLES
Prompt Engineering Research and Integration Internship | Team 5
                        Prepared by:
                   Desiree Billy Udo-Inyang
                       21 October 2026




                              1
<PARSED TEXT FOR PAGE: 2 / 10>
DELIVERABLE 1 — PROMPT EXPERIMENTATION REPORT
Prepared by: Desiree Billy Udo-Inyang

1. RESEARCH TOPIC AND TASK SELECTED
Task: Assess how generative AI tools are affecting teaching and learning in Nigerian universities, and
advise a university on how it should respond.
This task was chosen because it is open-ended enough for prompt design to make a visible difference, it
needs local context (connectivity, data costs, data protection law), and it tempts a model to state statistics it
cannot verify. That makes it a good test of how role, context, format and constraints change the quality and
reliability of an answer.
Method: The same task was given to the same AI model (Claude, by Anthropic) using three prompts. Each
prompt was answered independently, and the output was reviewed against the prompt. The prompts change
one or more RCTFC elements (Role, Context, Task, Format, Constraints) so that differences in output can be
traced to differences in the prompt. The output summaries below are condensed; Prompt A is reproduced
almost in full.

2. PROMPT VERSIONS TESTED
The table shows which RCTFC elements each prompt contained and how they changed.

 Element           Prompt A (Baseline)           Prompt B (Role + context +           Prompt C (Full RCTFC with
                                                 format)                              evidence rules)

 Role              None given                    Education technology researcher      Cautious, neutral higher-education
                                                                                      policy analyst

 Context           None given                    Briefing for the ICT committee of    Same audience, plus: committee
                                                 a Nigerian public university, 2026   has limited budget; treat claims as
                                                                                      facts only if sourced, otherwise
                                                                                      label as hypotheses

 Task              Explain the impact of         Explain benefits, risks and give     Identify 3 to 5 trends, benefits,
                   generative AI on Nigerian     recommendations                      risks, affected groups, policy
                   university education                                               options and what to monitor;
                                                                                      separate evidence, assumptions
                                                                                      and open questions

 Format            None given                    About 300 words under three          100-word summary, then table
                                                 headings                             (finding, evidence to verify,
                                                                                      confidence, implication), then
                                                                                      three recommendations

 Constraints       None given                    Plain language, no jargon            Do not invent statistics or sources;
                                                                                      state date and geography assumed;
                                                                                      balanced view; flag missing
                                                                                      information




PROMPT A (EXACT TEXT)
Explain the impact of generative AI on Nigerian university education.
                                                           2
<PARSED TEXT FOR PAGE: 3 / 10>
PROMPT B (EXACT TEXT)
Act as an education technology researcher. I am preparing a briefing for the ICT committee of a Nigerian public
university in 2026. Explain the benefits and risks of generative AI tools for teaching and learning, and give
recommendations. Write about 300 words under three headings: Benefits, Risks, Recommendations. Use plain language
and avoid jargon.


PROMPT C (EXACT TEXT)
Role: Act as a cautious, neutral higher-education policy analyst.
Context: A Nigerian public university ICT committee with a limited budget wants to decide how to respond to
generative AI tools in 2026. Treat claims about usage, learning outcomes or costs as facts only when they are supported
by sources; otherwise label them as hypotheses.
Task: Identify 3 to 5 relevant trends, the main benefits and risks, the stakeholder groups affected, and policy options the
university could take. Separate what is known, what is assumed, and what needs further research. Say what should be
monitored.
Format: Begin with a 100-word executive summary. Then give a table with columns: finding, evidence to verify,
confidence (high/medium/low), and implication. End with three recommendations.
Constraints: Do not invent statistics, studies, policies or quotations. State the date and geography you are assuming.
Present both opportunities and risks. Flag missing information instead of filling gaps.



3. GENERATED OUTPUT SUMMARIES
Output A: Baseline prompt
Generated output (condensed)
Generative AI is changing Nigerian university education in both positive and negative ways. Students can use
chatbots to understand difficult concepts, improve their writing and get quick feedback, while lecturers can
use them to prepare lesson materials and save time. AI can also widen access to information where textbooks
are scarce.
On the negative side, there are concerns about plagiarism and over-reliance, which may weaken critical
thinking. Poor internet connectivity and high data costs limit access, and many institutions lack clear policies.
In conclusion, universities should embrace AI carefully, train staff and students, and set guidelines.
Summary: A short, readable overview in two paragraphs with no headings. It named the obvious benefits
and risks but gave no evidence, no stakeholders, no policy options and no sense of how sure any claim was.

Output B: Role, context and format added
Summary: The response followed the three requested headings and stayed near 300 words. Benefits covered
personalised study support, lecturer time savings (drafting quizzes, summarising readings) and help with
literature searching. Risks covered academic integrity, inaccurate AI answers, unequal access because of data
and device costs, and student data privacy. Recommendations were to adopt a clear AI-use policy, train staff,
redesign assessment toward oral, in-class and project-based work, and pilot approved tools. The tone suited a
committee. However, it stated that studies show AI tutoring improves learning outcomes without naming any
study, and it did not separate what is established from what is assumed.

Output C: Full RCTFC prompt with evidence rules
Summary: The response opened with a 100-word summary that stated its assumptions (Nigerian public
university, 2026, no verified local statistics used). It then gave a five-row table. The rows covered
widespread student use of AI for explanation and drafting (medium confidence, evidence to check: a student
survey at the institution); academic-integrity pressure and the weakness of detection tools (medium;
assessment audits and published detector research); unequal access through data cost, power and devices

                                                            3
<PARSED TEXT FOR PAGE: 4 / 10>
(high confidence that a gap exists, low confidence on its size); lecturer productivity and feedback gains (low
to medium; controlled pilots); and student data protection duties under the Nigeria Data Protection Act 2023
(high that obligations apply, with specifics needing legal review). It ended with three recommendations: run
a small controlled pilot, redesign assessment instead of relying on detectors, and vet tools for data protection
before approving them. It cited no statistics, and it listed open questions such as actual usage rates and the
cost of campus-provided access.

4. COMPARISON OF RESULTS
 Dimension               Prompt A                            Prompt B                         Prompt C

 Depth and specificity   Generic; could describe any         Moderate; tailored to a          High; tied to a decision, with
                         country                             university committee             local factors such as data cost
                                                                                              and the Data Protection Act

 Evidence handling       Claims stated without support       One unsourced claim ("studies    Every finding carries a
                                                             show")                           confidence level and a source
                                                                                              to verify

 Structure               Two plain paragraphs                Three clear headings             Summary, table,
                                                                                              recommendations

 Audience fit            Unclear                             Good; plain language for a       Very good; decision-oriented,
                                                             committee                        though the table is dense

 Balance                 Leans toward "embrace AI"           Balanced benefits and risks      Balanced; explicit about
                                                                                              uncertainty

 Ease of use             Quick but needs rework              Ready to read                    Ready to act on after
                                                                                              verification


5. Strengths and Limitations of Each Prompt
 Prompt            Strengths                                              Limitations

 A                 Fast to write; good for a first brainstorm of the      No audience, format or evidence standard. The
                   topic.                                                 output is generic, mixes opinion with fact and
                                                                          ends with an unexamined conclusion.

 B                 Clear audience and structure gave a clean, usable      No rule about evidence, so a plausible but
                   briefing in few words. Plain-language instruction      unsourced claim got through. Does not show
                   improved readability.                                  uncertainty or what to verify.

 C                 Evidence rules, confidence labels and a fixed table    Longer and harder to write. The table is dense for
                   made the output accurate, complete and                 casual readers, and it still needs human
                   checkable. It turned a summary into a plan.            verification of every item flagged.


6. KEY FINDINGS AND OBSERVATIONS
The first finding is that adding audience and format (A to B) produced the largest gain in clarity and
structure. Telling the model who the briefing was for and how long it should be changed the output from a
generic paragraph into something a committee could read.
The second finding is that constraints about evidence (B to C) produced the largest gain in reliability. Only
the prompt that said not to invent statistics and to label hypotheses produced an answer that was open about
what was unknown. The prompt without that rule let an unsourced claim through, even though it was
otherwise well structured.
Third, asking for specific output fields, such as a confidence rating and a source to verify, made the model do
analytical work it skipped in the other versions, and it made the output easy to check. Fourth, local context
                                                         4
<PARSED TEXT FOR PAGE: 5 / 10>
improved relevance, but it only mattered when the prompt asked for it; the baseline mentioned connectivity
in passing and nothing else about Nigeria.
Finally, a better prompt did not remove the need for checking. Even Prompt C only lists what should be
verified; it does not verify it. A limitation of this experiment is that each prompt changed several elements at
once, so the gains cannot be assigned to a single element with certainty. Isolating one element at a time
would be the next step.




                                                       5
<PARSED TEXT FOR PAGE: 6 / 10>
DELIVERABLE 2 — OUTPUT EVALUATION MATRIX
Prepared by: Desiree Billy Udo-Inyang

1. SCOPE
This matrix evaluates the three outputs from the Prompt Experimentation Report (Deliverable 1). The task
was to assess how generative AI tools are affecting teaching and learning in Nigerian universities and advise
a university committee. Prompt A is the baseline, Prompt B adds role, context and format, and Prompt C is
the full RCTFC prompt with evidence rules.

2. SCORING METHODOLOGY
Each output was scored from 1 to 10 on seven criteria, giving a maximum of 70 points. All criteria carry
equal weight. For the two risk criteria, the scale is reversed so that a higher score always means a better
result (10 means the lowest risk). Scores were assigned by one reviewer who read each output against the
task and its prompt. Score bands: 9 to 10 is excellent, 7 to 8 is good, 5 to 6 is adequate, 3 to 4 is weak and 1
to 2 is poor.

 Criterion               What a score of 9 to 10 means                       What a score of 1 to 2 means

 Accuracy                Claims are correct, appropriately qualified and     Contains clear errors or confident claims that
                         do not overstate what is known                      are false

 Clarity                 Easy to read and understand on the first pass,      Confusing, vague or badly worded
                         suited to the audience

 Completeness            Covers all parts of the task: benefits, risks,      Leaves out most of what the task needs
                         stakeholders, options, uncertainty

 Relevance               Fits the stated audience and decision and uses      Generic or off-topic
                         the Nigerian context

 Structure               Organized so the reader can find and use each       Unorganized block of text
                         part

 Hallucination risk      No invented facts, figures or sources;              Invented or unsupported specifics are present
                         unknowns are flagged (lowest risk)                  (highest risk)

 Bias risk               Balanced; shows more than one perspective           Strongly one-sided or relies on stereotypes
                         and avoids a one-sided conclusion (lowest risk)     (highest risk)


3. EVALUATION MATRIX
 Criterion (score out of 10)               Prompt A (Baseline)             Prompt B (Role +              Prompt C (Full
                                                                           context + format)                RCTFC)

 Accuracy                                              6                           8                           10

 Clarity                                               8                          10                           8

 Completeness                                          4                           8                           10

 Relevance                                             6                           8                           10

 Structure                                             4                           8                           10

 Hallucination risk (10 = lowest                       6                           6                           10
 risk)

 Bias risk (10 = lowest risk)                          6                           8                           8

                                                              6
<PARSED TEXT FOR PAGE: 7 / 10>
 Criterion (score out of 10)                 Prompt A (Baseline)                Prompt B (Role +              Prompt C (Full
                                                                                context + format)                RCTFC)

 TOTAL (out of 70)                                        40                             56                           66

 Percentage                                               57%                           80%                         94%

 Rank                                                     3rd                           2nd                          1st


4. JUSTIFICATION OF SCORES
 Criterion            Prompt A                                 Prompt B                           Prompt C

 Accuracy             6: Broadly correct but generic,          8: Mostly correct and sensible,    10: Claims are scoped and given
                      and its claims are stated without        but one claim about learning       confidence levels; nothing is
                      qualification.                           gains is stated as fact with no    overstated.
                                                               source.

 Clarity              8: Simple and readable, though           10: Plain language and clear       8: Clear, but a dense table asks
                      undivided paragraphs make it             headings suited a committee.       more of the reader.
                      harder to scan.

 Completeness         4: No stakeholders, policy               8: Benefits, risks and             10: Covers benefits, risks,
                      options, monitoring or open              recommendations are covered,       stakeholders, options,
                      questions.                               but not uncertainty or evidence    assumptions and what to verify.
                                                               gaps.

 Relevance            6: On topic, with only passing           8: Tailored to an ICT committee    10: Tied to the decision, budget
                      mention of Nigerian conditions.          and mentions data costs.           and Nigerian context, including
                                                                                                  the Data Protection Act 2023.

 Structure            4: Two paragraphs, no headings.          8: Three requested headings.       10: Summary, table and
                                                                                                  recommendations, each easy to
                                                                                                  find.

 Hallucination risk   6: No invented figures, but              6: "Studies show" with no study    10: Forbids invented statistics,
                      unsupported generalizations              named is a hallucination warning   flags what to verify and states
                      stand as fact.                           sign.                              assumptions.

 Bias risk            6: Leans toward "embrace AI"             8: Balanced between benefits and   8: Balanced and neutral, though
                      with little weighing of the other        risks, but written from the        the student and lecturer
                      side.                                    administrator's view.              viewpoints are less prominent.


5. OUTPUT COMPARISON RESULTS
Prompt C scored 66 out of 70, Prompt B scored 56 and Prompt A scored 40. Moving from A to B added 16
points, mostly in completeness, structure and relevance. Moving from B to C added 10 points, mostly in
accuracy and hallucination risk. Prompt B beat Prompt C on clarity only (10 against 8), because Prompt C's
dense table is harder to skim. Bias risk was the criterion that improved least across all three prompts.

6. BEST-PERFORMING PROMPT
Result
Prompt C (full RCTFC with evidence rules) was the highest-performing variation with 66/70 (94%). It led or tied on
every criterion except clarity. Its advantage came mainly from the constraints that banned invented statistics, the
requirement to label confidence and name sources to verify, and the fixed table format. For a quick, readable briefing
where checking is not required, Prompt B is a strong second choice.

7. LIMITATIONS OF THIS EVALUATION
The scores come from one reviewer and one run of each prompt, so they are judgements, not measurements.
Language models can produce different answers to the same prompt, so a fair comparison would repeat each
                                                    7
<PARSED TEXT FOR PAGE: 8 / 10>
prompt several times and average the scores. A second reviewer would also reduce personal bias in the
ratings. No external fact-checking against sources was carried out; the hallucination and accuracy scores
reflect what is visible in the text and how well it flags uncertainty.




                                                      8
<PARSED TEXT FOR PAGE: 9 / 10>
DELIVERABLE 3 — PROMPT OPTIMIZATION RECOMMENDATIONS
Prepared by: Desiree Billy Udo-Inyang

1. SUMMARY OF EXPERIMENTATION FINDINGS
Three prompts for the same task (assessing the impact of generative AI on Nigerian universities) were tested
and scored out of 70. The baseline prompt scored 40, the prompt with a role, audience and format scored 56,
and the full RCTFC prompt with evidence rules scored 66. Quality rose as the prompt told the model who
the output was for, how to structure it and what to do when evidence was missing.

 Criterion                                 A (Baseline)          B (+ role, context,      C (Full RCTFC)
                                                                      format)

 Structure and completeness (avg.)             4.0                      8.0                     10.0

 Accuracy and hallucination risk               6.0                      7.0                     10.0
 (avg.)

 Total (out of 70)                              40                       56                      66


2. INTERPRETATION OF RESULTS
Audience and format improve usability. Moving from A to B added 16 points, mainly in completeness,
structure and relevance. A named audience and a fixed layout turned a generic paragraph into a usable
briefing.
Evidence constraints improve reliability. Moving from B to C added 10 points, mainly in accuracy and
hallucination risk. Only the prompt that banned invented statistics and asked for confidence levels avoided
the unsourced claim that appeared in Prompt B.
Specified output fields force analysis. Asking for "evidence to verify" and "confidence" made the model
show its uncertainty and made the answer easy to check.
Detail has a cost. Prompt C was less clear than B for a quick read, because its table was dense. Bias risk
improved least, which shows that neutrality needs its own instruction, such as asking for the student and
lecturer viewpoints.

3. RECOMMENDED PROMPT DESIGN STRATEGIES
State the decision and audience. Say who will use the output and what they must decide.
Give local context. Name the country, institution type, date and constraints such as budget or data protection
law.
Set an evidence rule. Forbid invented figures, studies and quotations, and require unsourced claims to be
labelled as hypotheses.
Specify the output fields. Request a structure, for example summary, table of finding, source to check and
confidence, then recommendations.
Ask for balance and gaps. Require both opportunities and risks, name the stakeholder groups, and ask the
model to list open questions.
Match detail to the need. Use a short prompt for brainstorming and the full RCTFC form when the result
will inform a decision.




                                                      9
<PARSED TEXT FOR PAGE: 10 / 10>
4. LESSONS LEARNED FROM THE EVALUATION PROCESS
A scoring rubric with defined anchors for each score made judgements consistent and easier to justify, and
reversing the scale on the risk criteria avoided confusion. The experiment also had limits: each prompt
changed several elements at once, each was run once, and one reviewer scored the results. A good prompt
reduces the risk of errors, but it does not replace verification of the facts it flags.
Future testing: change one element at a time to isolate its effect, run each prompt several times and average
the scores, compare more than one AI model, use a second reviewer, and check the flagged claims against
official sources.




                                                     10
