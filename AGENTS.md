# AGENTS.md: instructions for the coding agent (read this first, every session)

Project: AI Consumer Refund Dispute Assistant for India (Kuku assignment, Problem 2).

## Documentation
Read README.md and SUBMISSION_NOTES.md for the current implementation. Historical specifications are available in the [original snapshot](https://github.com/mrityunjaykamlapuri007-coder/AI---Lawyer/tree/cbb1cbfa12a98e0bb21d518320e65745ca331d8d).

## Hard rules
- Never write legal text, section numbers, deadlines, fees, case names or URLs from memory. Real law comes only from `ai_lawyer/legal_corpus/provisions.json` supplied by the user. Tests use the fake fixture corpus.
- Do not claim anything works unless you ran it. After every task, run the task's test command and paste the real result. Label status: IMPLEMENTED_AND_TESTED / IMPLEMENTED_NOT_TESTED / MOCKED_FOR_TESTING / DESIGN_ONLY / BLOCKED.
- One task at a time. Do not start the next task until the current task's "Done when" is true. If a task fails twice, stop and report the blocker instead of working around it.
- Do not modify the original research-RAG files. Work on a dedicated development branch. No push, force-push, history rewrite or public deploy without asking the user.
- Never print or reuse any token found in old notebooks or files. Secrets only via `.env` (git-ignored). `.env.example` has placeholders only.
- No model download, network call or GPU use in unit tests. Modules must import without loading any model (lazy loaders).
- Python owns workflow gates and the final assessment outcome. The LLM drafts and extracts; it cannot override guards.
- Do not expand scope beyond unresolved e-commerce refund disputes in India (English, text).
- Document changes, test results and blockers in commits or pull requests.

## Commands (create and keep these working)
- Install: `python -m venv .venv && pip install -r requirements.txt`
- Tests: `pytest -q`
- API: `uvicorn ai_lawyer.backend.main:app --reload`
- UI: `streamlit run ai_lawyer/frontend/app.py`
- Build index: `python -m ai_lawyer.legal_rag.index_manager build`
- Retrieval eval: `python -m ai_lawyer.evaluation.run_retrieval_eval`
- Behaviour eval: `python -m ai_lawyer.evaluation.run_behavior_eval`
