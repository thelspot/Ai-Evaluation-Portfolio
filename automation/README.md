# AI Evaluation Workflow Automation

## Problem
Manual score sheets can contain invalid records, inconsistent pass rules and missing responses.
## Solution
Proposed n8n flow: manual trigger → sample records → code validation → score/pass output. Human evaluators supply scores; automation checks ranges and applies rules. No API keys or paid service required.
## Results
Standalone JavaScript logic passed five assertions using synthetic fixtures, including rejected missing responses and invalid scores.
## Limitation
The n8n JSON is a prototype; it has not been imported or executed in n8n. The workflow does not call AI models or substitute for human judgment.
