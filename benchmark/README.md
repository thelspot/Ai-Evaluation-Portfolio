# LLM Evaluation Benchmark

## Problem
AI support assistants can answer confidently while making calculation errors, violating output instructions or inventing missing information.
## Solution
A 50-item benchmark with reference answers, item-specific criteria and a consistent four-dimension rubric. The five categories contain 10 items each.
## Method
Collect three models’ raw outputs using identical prompts and conditions; score blindly against gold answers and record disagreement. Compare pass rates by category with denominators.
## Evidence
Question set and scorer are original, synthetic, reproducible work samples. Actual ChatGPT, Claude and Gemini results have not been collected. No model ranking is claimed.
## Next validation
Run the prompts, verify the scoring decisions, and publish real comparison results with model versions and dates.
