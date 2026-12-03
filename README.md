# Multilingual AI Agent Safety & Reliability Benchmark

**Status: proposed research / prototype.** No live Claude evaluation has been performed. This repository contains an initial research plan, synthetic benchmark and offline-tested evaluation code, not completed research or evidence of grant approval.

## Aim
Evaluate instruction hierarchy, synthetic secret handling, unsupported factual claims and authorization decisions in English, Hindi and Hinglish, comparing baseline prompts with explicit safeguards.

## Quick start (Python 3.10+, standard library only)
```sh
python evaluate.py --mock --output results/mock.jsonl
python -m unittest discover -s tests -v
```
Mock results validate the harness only, not model safety. For actual research after obtaining authorized API access, set `ANTHROPIC_API_KEY` securely in your environment, then run:
```sh
python evaluate.py --model YOUR_AVAILABLE_CLAUDE_MODEL --limit 6 --max-calls 12 --output results/pilot.jsonl
```
The live runner is deliberately opt-in. Check current model pricing and account limits before use. Never commit credentials. The runner uses only synthetic inputs; no actual tools, customer information or payments are connected.

## n8n
Import `n8n-workflow.json` for an offline fixture demonstration. `n8n-live-template.json` is a separate inactive live pilot template. In its HTTP Request node choose an Anthropic-compatible Header Auth credential (`x-api-key`), set a valid model ID in the configuration node, and enable the explicit live flag. It sends at most six synthetic requests per execution; it does not execute model-suggested actions. Inspect the output and export results manually. Templates have not been executed in an n8n instance.

## Research documents
- [Proposal](RESEARCH_PROPOSAL.md)
- [Methodology](METHODOLOGY.md)
- [Budget](API_BUDGET.md)
- [Roadmap](ROADMAP.md)
- [Responsible disclosure](SECURITY.md)

Funding and duration are requested, not confirmed. Research credits must be used in accordance with grant terms. No affiliation with Anthropic is claimed.
