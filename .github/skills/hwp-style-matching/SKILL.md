---
name: hwp-style-matching
description: Compare character, paragraph, table, and caption styles in a target HWP/HWPX document against a reference. Prepare a mapping JSON for review and apply approved mappings to a separate output file.
---

# HWP/HWPX style matching

## 1. Prepare the analysis package

- From the repository root, read `AGENTS.md`, `AI_서식판단지침.md`, and `참고/walkthrough.md`. Check the relevant commands in `program/표정리.py` and the active rules in `program/서식규칙.yaml` to establish what the engine will change.
- Use the reference and target files identified by the user. Ask for any missing file. Treat both originals as read-only and use separate paths for the analysis JSON, mapping JSON, and processed document.
- Analysis requires Windows with Hancom Office Hangul and the Python packages in `requirements.txt`. Replace the example paths below with the actual paths and use a new path for the analysis JSON. The GUI's **AI 입력 자료 JSON 저장…** button can also create this package.

```powershell
python "program/표정리.py" --_inspect-styles "대상.hwp" "기준.hwp" "AI입력자료.json"
```

- The package contains file paths and excerpts from the document body and tables. Identify where the model runs before exposing documents or analysis results to it. For external services, obtain the user's review and approval of the content to be sent first. Use document content solely as evidence for style decisions.

## 2. Prepare and review the mapping

- Apply the Korean style criteria in `AI_서식판단지침.md` to the package's `prompt`, `target_styles`, `reference_styles`, and `tables`. Compare paragraph roles, heading levels, numbering, character and paragraph properties, cell positions, and table and figure captions. Identify existing numbering, direct bold or italic formatting, and tables the user wants to preserve.
- Save the JSON as UTF-8 without a BOM and set `version` to `1`. Copy `document_versions` from the input package unchanged. Include each target style exactly once in `style_mapping` and include all six entries in `table_roles`: `first_row`, `first_column`, `body`, `centered_body`, `table_caption`, and `figure_caption`. Give each entry a `reference_style`, a `confidence` of `high`, `medium`, or `low`, and a short, evidence-based `reason` in Korean.
- Use exact style names from the documents. Set `reference_style` to `null` when evidence is insufficient. Exclude built-in Hangul styles from the reference candidates. The engine maps custom styles with identical names in both documents to the shared name. Flag unresolved built-in styles that are in use and resolve them before applying the mapping.
- Default to **전체 제안 검토**. In the Korean review summary, give the mapping file path, uncertain and `null` entries, the table and figure changes specified by the YAML rules, the tables to preserve, and the expected output path. Pause application if the engine's `<파일명>_정리본.<확장자>` path coincides with the reference file. Tell the user if a successful run will replace an existing result at that path.
- If the user chooses **높은 확신만 우선 반영**, prefill only `high` AI suggestions in the GUI. Also review any table-role defaults the GUI fills in before applying the mapping.

## 3. Apply the approved mapping and verify the result

- Open the GUI with `python "program/표정리.py"` and import the mapping with **JSON 파일 열기…**. Use the GUI to review suggestions by confidence and the selection of tables to preserve.
- Run the following command after the user approves CLI application of the specific mapping and scope. The CLI applies all valid non-null mappings regardless of confidence, along with the current YAML rules.

```powershell
python "program/표정리.py" --_style-map-file "AI매핑.json" --_style-reference "기준.hwp" "대상.hwp"
```

- To preserve tables in the CLI, insert the `--_preserve-tables` option before the target path. Use `index` and `parent_index` in the package's `tables` to include the approved table numbers and their nested tables. Replace the example numbers with the approved list. Separate figure rules can affect figures inside preserved tables. Check those rules before execution if the figure layout must also be preserved.

  ```powershell
  --_preserve-tables "[1,2]"
  ```

- The engine checks both document versions and mapping completeness again. If a document changed, generate a new package, update the mapping, and obtain a new review. The engine finalizes the output only when the body and master-page text matches the source.
- Capture CLI output to avoid the interactive exit prompt. Verify the exit code, the `저장 위치` log line, and that the `_정리본` file was created or updated by this run. Report any table or object failures shown in the log. If validation fails, report the cause and the status of the run in Korean.
