# Aangan Capital – LAP Voice Agent

An AI voice agent built using Retell AI for preliminary qualification of customers interested in a Loan Against Property (LAP) offer from Aangan Capital.

## Approach

- **Platform:** Retell AI
- **Agent type:** Single Prompt
- **LLM:** Tell 1
- **Purpose:** Explain the LAP offer, collect customer details, and perform preliminary eligibility checks.
- **Language:** English and Hindi

## Project Structure

```text
.
├── prompts/
│   └── system_prompt.md
├── tests/
│   ├── scenarios.md
│   └── edge_cases.md
├── CHANGELOG.md
└── README.md
```

## Testing

The agent has been tested against different customer scenarios, including:

- Normal qualification flow
- Out-of-order answers
- Agricultural property disqualification
- Missing property documents
- Loan amount exceeding ₹75 lakh
- Cash-based income
- Existing loan / balance transfer
- Busy customer and callback request

Testing is ongoing. More scenarios will be added as the agent is improved.

## Test Recordings

Audio recordings and their corresponding transcripts are maintained on Google Drive.

**[Google Drive – Test Recordings and Transcripts](https://drive.google.com/drive/folders/110e1Jyvd5rzfjnV3KPI0_MCmE34jHlR-?usp=drive_link)**

## Prompt

The current system prompt used by the agent is available in [`prompts/system_prompt.md`](prompts/system_prompt.md).

## Notes

This is a prototype built as part of a voice agent design assignment. The agent performs preliminary qualification and does not provide final loan approval or interest rates.

The agent testing is in progress some few scenarios are remaning
