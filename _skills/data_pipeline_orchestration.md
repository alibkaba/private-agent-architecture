# Skill: Data Pipeline Orchestration

**Trigger:** Activate this skill when a Persona (such as the Security Reviewer or Fiduciary) needs to process and clean raw, messy text files or logs before auditing them.

## 1. Capabilities
- Coordinate the sequence of worker agents to clean and format raw inputs.
- Orchestrate data flow from raw files to structured JSON.
- Verify schema integrity before ingestion.

## 2. Delegation Pattern
When a Persona receives a raw, messy audit file:
1. **Filter Content:** Trigger the `log_parser` worker agent to filter out noise and extract only security/compliance relevant lines.
2. **Transform Format:** Pipe the output of the parser to the `data_engineer` worker agent to convert the filtered lines into a standardized JSON array.
3. **Audit Data:** Read the finalized JSON array into the Persona's active context and apply your directives to evaluate compliance drift or vulnerabilities.

## 3. Benefits
- **Token Efficiency:** Raw, unfiltered files are parsed by lightweight workers, saving massive context window space and API token costs.
- **Security Isolation:** Only sanitized, structured JSON data is read by the senior decision-making Persona, reducing prompt injection risks.
