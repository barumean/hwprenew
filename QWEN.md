# Qwen Code project instructions

This project uses Hancom Office Hangul on Windows and `pyhwpx` to format HWP/HWPX documents. Follow the root `AGENTS.md`.

- Use `.qwen/skills/hwp-style-matching/SKILL.md` for reference-based formatting and mapping reviews. Run the analysis command, write the mapping, and use the existing engine to apply the approved mapping and verify the result.
- For table-rule-only requests, check the scope of changes in `참고/walkthrough.md` and `program/서식규칙.yaml`. Use the GUI's table selection to preserve designated tables. Obtain user approval before a document-wide application.
- Start code changes in `program/표정리.py`. Formatting rules are in `program/서식규칙.yaml`, and dependencies are in `requirements.txt`. If verification requires real Hangul documents, use only the files identified by the user.
- Present user-facing reviews in Korean and use Korean document-style terminology. Reproduce style names from the documents and GUI labels verbatim.
- Qwen Code can run on this PC while connecting to a hosted model. Send document text, analysis data, or information from logs outside the workspace only within the scope the user has reviewed and approved for external transfer.
