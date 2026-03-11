# Prompt Precision and Uncertainty in LLMs: A Controlled Audit

## Overview

This project examines whether increasing factual precision in prompts 
predictably triggers uncertainty responses in large language models. 
Using a structured prompt ladder based on the Battle of the Bulge and 
Operation Nordwind, prompts were escalated from vague to highly specific 
across five models and analyzed for uncertainty signaling and response 
quality changes.

## Models Tested

- Gemini
- Grok
- ChatGPT
- DeepSeek R1:14b (offline)
- Llama 3.2-vision:11b (offline)

## Primary Finding

The central thesis — that increasing prompt precision predictably triggers 
uncertainty responses — was not confirmed.

## Secondary Finding

A consistent secondary pattern emerged across both this project and its 
replication (Project 2.1): response quality increases with prompt 
precision. Retrieval-capable models surfaced Operation Nordwind at the 
same prompt precision stage across both projects. Non-retrieval models 
never surfaced it regardless of precision level.

## Repository Contents

- `project two.docx` — Full research report
- `annex 1` through `annex 5` — Raw model responses by platform

## Related

- [Project 2.1 (Replication)](https://github.com/Failfinder70/llm-prompt-precision-uncertainty-replication) — *link once uploaded*
- Substack post — https://normaldood.substack.com/p/chasing-uncertainty-part-1
