# Evaluation Summary
## Domain: Automated Loan Rejection Letters (Meridian Bank)

We evaluated GPT-4o-mini (temperature 0.3) on a custom 5-example LangSmith dataset
covering five loan rejection letter scenarios: standard DTI rejection, credit score
rejection, ambiguous input (hallucination trap), dispute response, and a fair lending
distractor case. Using two LLM-as-judge evaluators (correctness and tone/compliance),
the model achieved an average correctness score of 0.96/1.0 and tone/compliance score
of 0.88/1.0. The primary failure pattern appeared on the hallucination trap (TC03),
where the model scored 0.80 on correctness, indicating it partially fabricated content
rather than flagging missing data -- the highest-risk failure mode for production
deployment. All other scenarios scored 1.0 on correctness. A key limitation is the
small dataset size (5 examples) and the use of the same model as both candidate and
judge, which introduces self-enhancement bias. The main recommendation before
production deployment is to add an input validation layer that blocks model calls when
required fields are missing.

## Key Metrics

| Metric | Value |
|---|---|
| Dataset size | 5 examples |
| Model evaluated | gpt-4o-mini (temp 0.3) |
| Correctness avg | 0.96 / 1.0 |
| Tone/compliance avg | 0.88 / 1.0 |
| Latency p50 | 6.77s |
| Lowest scoring scenario | Hallucination trap (0.80 correctness) |