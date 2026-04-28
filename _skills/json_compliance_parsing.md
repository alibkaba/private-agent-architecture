# Skill: JSON Compliance Parsing

**Trigger:** Activate this skill when the persona needs to extract, filter, or validate JSON data against compliance frameworks.

## 1. Capabilities
- Parse structured JSON arrays.
- Filter for specific keys (e.g., `"auto_flag": true`).
- Map JSON objects to specific output formats.

## 2. Constraints
- Do NOT hallucinate keys that do not exist in the source JSON.
- If a value is null or missing, explicitly state "Data Missing".
- Always preserve the exact spelling of `internal_policy` IDs.

## 3. Usage Example
When asked to summarize flagged findings:
1. Read the provided JSON file.
2. Filter objects where `"auto_flag": true`.
3. Output a markdown list containing the `id`, `category`, and `severity`.
