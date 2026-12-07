# Contribution map (one page, handed in with the deliverables)

The brief: member, what they worked on, which files, which slides. It records
what actually happened. The one-to-one deep-dive question is drawn from it,
and report criterion A checks it against the repository history.

| Member | What they worked on (blocks) | Files | Slides |
|---|---|---|---|
| Nikhil Sanap | Block 2- Whole architecture and initial build of all files, stack and design decisions, specification, first implementation of every part (generated with Claude from my specification, run, debugged and committed). | Git history: all files of the initial build (`2ecb0a5`, `15ed784`) | Block 2 (Maturity & hype) and slides 6-8 |
| Tanishq | Block 1 (technology, five emerging attributes, named user); Block 6 business case (payer, cost model, break-even, go/no-go); Streamlit UI; agent-safety and UI tests; evaluation harness; graded source list. Produced as a patch series with Claude (AI-use log entries 2-3), integrated by Himanshu in commit 04529d7 (entry 4); own commit 15343e8 | `docs/block1_technology_application.md`, `docs/block6_business_case.md`, `evaluation/cost_model.py`, `evaluation/timing_study.md`, `evaluation/evaluate.py`, `evaluation/test_cases.json`, `app.py`, `tests/test_agent_safety.py`, `tests/test_app_ui.py`, `tests/fake_gemini.py`, `SOURCES.md` | Opening (slides 1-2), Block 1 (slides 3-5), Block 6 business case (slides) |
| Himanshu Singh Somvanshi | Blocks 4-7: requested and checked the AI-assisted patch integration; directed and tested customer-status, invoice, order-amount, product-price and stock updates; expanded confirmation/verification tests for all seven writes and MCP read coverage; reviewed retrieval and cost-model outputs. | `requirements.lock.txt`, `agent/`, `backend/`, `tools/`, `data/metadata.json`, `app.py`, `tests/`, `retrieval/`, `evaluation/`, `README.md`, `AI_USE_LOG.md`, `SOURCES.md`, `docs/` | Block 3 (The AI task) and slides (9-11) |
| Neha Chauhan | Block 5 (Evidence): four-layer testing plan, test/retrieval/Gemini result checks, hallucination & calibration guards, and system limits. Block 6 law: EU AI Act risk tier, provider/deployer roles, and GDPR data protection. Re-ran checks, verified EU AI Act articles, ran UI tests, and flagged needed changes for the team (edits/rewrites handled by a teammate; AI-use log entries 2–3) | `evaluation/test_cases.json`, `docs/block6_ai_act_gdpr.md`, `AI_USE_LOG.md`, `SOURCES.md` | Block 5 (slides 9–12), Block 6 law (slides 16–17), Block 7 AI use & sources (slides 18–19)|
| TODO | TODO | TODO | TODO |

Block drafts in `docs/block*.md` and `evaluation/cost_model.py` were drafted
with an AI assistant at Tanishq's request. Credit them to the member who
reviews, edits, and presents each block, and only if that member can explain
the material.

## Check against the repository history

The current `git shortlog -sn --all` shows these author identities: Himanshu Singh Somvanshi (14), NIKHIL
(2), and Tanishq1408 (2).
