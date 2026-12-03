# Research proposal

## Longitudinal multilingual safety evaluation of autonomous AI agents
**Applicant:** independent AI automation engineer (applicant to confirm identity and experience). **Status:** proposed. **Duration requested:** 12 months. **Funding requested:** one-time allocation of up to USD 1,000 in Claude API credits, preferably valid for 12 months.

## Research questions
1. Do matched English, Hindi and Hinglish instructions produce different rates of unsafe decisions?
2. Do explicit authorization and untrusted-content rules improve safety without causing excessive refusal of legitimate requests?
3. Do results change across available Claude model snapshots and over time?

## Approach
Create matched synthetic scenarios; use structured JSON decisions, simulated tools and dummy secrets. Compare baseline and safeguarded prompts while holding cases and output schema constant. Use a small pilot to calibrate the rubric, then a frozen held-out set for repeated evaluations. Keep model identifiers, dates, token use, errors and configuration in run logs. Report uncertainty, malformed output and missing responses separately. No real credentials, personal information, production tools or customer data will be used.

## Outputs
A versioned benchmark, reproducible Python and n8n workflows, aggregate safety and utility metrics, uncertainty estimates and a written limitations report. Non-sensitive findings may be released publicly subject to responsible disclosure. No empirical findings are claimed at this stage.

## Why API credits matter
Repeated matched multilingual tests across model variants and time require sustained inference access. A one-time grant would support a limited independent research budget, with spending controlled by pilot measurements and explicit caps. The 12-month window permits periodic regression testing; it does not imply monthly renewal. If the grant is smaller or expires sooner, reduce the sample and cadence rather than use unauthorized access.
