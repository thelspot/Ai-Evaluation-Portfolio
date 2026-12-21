# LLM Evaluation Benchmark

## Problem
AI support assistants can answer confidently while making calculation errors, violating output instructions or inventing missing information.
## Solution
A 50-item benchmark with reference answers, item-specific criteria and a consistent four-dimension rubric. The five categories contain 10 items each.
## Method
Collect three models’ raw outputs using identical prompts and conditions; score blindly against gold answers and record disagreement. Compare pass rates by category with denominators.
## Evidence
Question set and scorer are original, synthetic, reproducible work samples. A five-item pilot has been run with all three models (15 submitted responses). See [pilot results](pilot_results.md) and [raw responses and scores](pilot_responses.csv). Each model passed 5/5 under the provisional scoring; no model ranking is claimed.
## Next validation
Complete the remaining 45 questions per model, verify scoring decisions, and document model versions, run dates and conditions.

## Advanced challenge benchmark
A separate preregistered three-case challenge includes SLA audit, financial reconciliation and constrained roadmap optimization. [View the advanced results](advanced/results.md) with per-check scores, captured outputs and limitations.
