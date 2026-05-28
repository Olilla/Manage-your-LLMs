# Optimization Summary
## Model Comparison: GPT-4o-mini temp 0.3 vs temp 0.7

We ran the same 5-example dataset against GPT-4o-mini at two temperature settings to
assess the trade-off between consistency and quality. Temperature 0.7 scored marginally
higher on correctness (0.973 vs 0.96) but lower on tone/compliance (0.853 vs 0.88),
with slightly lower latency (6.62s vs 6.77s p50). The differences are small and within
expected variance for a 5-example dataset. For a regulated financial writing task where
consistency and compliance matter more than creativity, temperature 0.3 is the
recommended setting -- higher temperature introduces unnecessary variability in tone
and compliance without a meaningful correctness gain.

## Cost-Performance Comparison

| Configuration | Correctness avg | Tone/compliance avg | Latency p50 |
|---|---|---|---|
| gpt-4o-mini temp 0.3 | 0.96 | 0.88 | 6.77s |
| gpt-4o-mini temp 0.7 | 0.973 | 0.853 | 6.62s |

## Recommendation

| Priority | Recommended setting |
|---|---|
| Maximum compliance consistency | temp 0.3 |
| Slightly higher correctness | temp 0.7 |
| Production deployment | temp 0.3 |