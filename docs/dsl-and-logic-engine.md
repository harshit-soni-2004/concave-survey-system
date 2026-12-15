# Questionnaire DSL, Validator & Logic Engine

This document explains how Concave turns plain-text tag questionnaires into validated, versioned ASTs and executes branching logic, rotations, and quality checks at runtime.

---

## 1. Two-Stage Authoring Pipeline (Parse → Validate)

```mermaid
flowchart LR
    Raw["Plain-text / .docx Tag DSL"] --> Parser["parse_questionnaire() (parser.py)"]
    Parser --> AST["Canonical JSON AST (id, title, target, questions, quotas, rotations)"]
    AST --> Pass1["Pass 1: Collect question IDs, check duplicates & valid types"]
    Pass1 --> Pass2["Pass 2: Check forward/backward refs, conditions, options, quotas"]
    Pass2 -->|"Errors > 0"| Errors["Return line-numbered errors [{line, message}]"]
    Pass2 -->|"Errors = 0"| Freeze["Ready for SurveyVersion storage"]
```

### Supported Question Types (`VALID_QUESTION_TYPES`)
13 question types defined in [backend/app/parser/validator.py](../backend/app/parser/validator.py):
`info`, `consent`, `single`, `multi`, `dropdown`, `yesno`, `rating`, `nps`, `matrix`, `number`, `text`, `longtext`, `formatted`.

### Line-Aware Validation Rules
- **Header checks:** Requires survey `id`, `title`, and positive integer `target`.
- **Pass 1 (Identity & Type):** Rejects missing/duplicate question IDs and unknown question types with exact source line numbers.
- **Pass 2 (Semantic & Reference Integrity):**
  - `show-if` expressions are parsed by `parse_condition()` ([conditions.py](../backend/app/parser/conditions.py)) and checked so referenced question IDs exist **earlier** in the questionnaire (no forward references or cycles).
  - `skip-to` targets must point **forward** to an existing question ID.
  - `options-from` must reference an earlier choice question.
  - `quota` definitions must reference categorical questions (`single`, `dropdown`, `multi`, `yesno`) and valid option values (supporting both single and nested 2-question quotas).

---

## 2. Condition Expression Parser ([conditions.py](../backend/app/parser/conditions.py))

`parse_condition()` implements a recursive-descent parser for `show-if` rules:
- **Grammar precedence:** Comparisons (`q3 = Male` or `q4 = 'New Delhi'`) bind tightest, `AND` binds tighter than `OR` (`AND > OR`).
- **Evaluation (`evaluate_condition`):**
  - If the referenced question's stored answer is a `list` (e.g., `multi` select), equality checks membership (`value in answer`).
  - Otherwise it compares stringified values (`str(answer) == str(value)`).

---

## 3. Runtime Logic Engine ([logic.py](../backend/app/engine/logic.py))

At runtime, `respondent.py` delegates answer validation, dynamic rendering, and navigation to `app/engine/logic.py`:

1. **Answer Validation (`validate_answer`):**
   - Enforces `required`, `consent` (`Yes`/`No`), `single`/`dropdown` valid option membership, `multi` (`max` limit + `exclusive` option rules + `other_text` requirement), `rating` bounds (`min`..`max`), `nps` (`0`..`10`), `number` bounds, `text`/`longtext` `minlength`, `formatted` (`pincode` 6 digits, etc.), and `matrix` row completeness.
2. **Dynamic Rendering (`format_session_response`):**
   - **Piping (`resolve_piping`):** Substitutes `[q7]` tokens in question text with the respondent's earlier answer (or `other_text` when `"Other (specify)"` was selected).
   - **Dynamic Options (`resolve_question_options`):** Pulls selected options from an earlier question via `options-from` and applies deterministic per-respondent shuffling (`random.Random(f"{respondent_id}_{question_id}")`) while keeping `fixed="true"` options anchored at the end.
   - **Matrix Row Shuffle:** On first encounter of a `shuffle="true"` matrix, shuffles rows once and persists the order in `respondents.meta["matrix_row_order"][qid]` so Back/resume preserves the exact layout.
   - **Balanced Concept Rotation (`get_or_assign_rotation_arm` & `get_effective_questions`):** Assigns `AB` or `BA` to whichever arm currently has fewer non-test `COMPLETED + IN_PROGRESS` respondents, stores it in `respondents.meta["rotation_arm"]`, and swaps the two arm questions when `rotation_arm == "BA"`.
3. **Navigation & Consecutive Screeners (`get_next_question_info`):**
   - **Consent exception:** Answering `"No"` to a `consent` question terminates immediately (`Consent declined`).
   - **Consecutive screener chaining:** Failing a `terminate-on` question logs a `RespondentTermination` row and allows immediately following screener questions (that also define `terminate-on`) to execute before ending the session, joining reasons as `"q4: ... | q5: ..."`.
   - **Skip-to + Show-if:** Applies option-level or question-level `skip-to` jump index, then scans forward for the first question whose `show-if` evaluates to `True`.
4. **Back-Navigation Pruning (`POST /respondent/{token}/back`):**
   - Pops `prev_qid` from `resp.path`, deletes all `Answer` and `RespondentTermination` rows at or after `prev_qid` in question order, calls `rebuild_termination_reason()`, and resets `TERMINATED` back to `IN_PROGRESS`.

---

## 4. On-the-Fly Quality Flags & Standardized Exports ([export_service.py](../backend/app/services/export_service.py))

- **`compute_quality_flags()`:**
  - **`speeder`:** Flagged when `completion_duration < median_duration / 3` (only computed once `>= 5` non-test completes exist).
  - **`straight-liner`:** Flagged when a respondent picks the exact same answer across all rows of a multi-row `matrix` question.
  - Flags annotate dashboard summaries and the `"Quality flag"` export column without deleting or excluding responses from quotas.
- **`build_export_columns()`:** Iterates all `SurveyVersion` records in ascending version order to build a unified superset of columns (expanding `multi` questions into one column per option and `matrix` questions into one column per row), then writes consistent CSV or formatted `.xlsx` workbooks.
