# Skill: Cloud Infrastructure Audit

**Trigger:** Activate this skill when the Security Reviewer needs to audit active cloud configurations (IAM roles, storage buckets) for compliance leaks or misconfigurations.

## 1. Capabilities
- Orchestrate configuration extraction commands.
- Parse extracted cloud details for vulnerability audits.
- Map cloud security posture against internal policies.

## 2. Delegation Pattern
When requested to perform a cloud security audit:
1. **Generate Query:** Trigger the `cloud_operator` worker agent to generate the exact, read-only CLI command needed to inspect the target configuration.
2. **Execute & Retrieve:** Prompt the user (or sandbox script) to run the generated command and pipe the output text back to the agent session.
3. **Filter Secrets:** Trigger the `credential_scanner` worker agent to scan the command output for any exposed credentials or hardcoded keys.
4. **Evaluate Risk:** Take the sanitized, filtered configuration details and apply your `security_reviewer_directives.md` to flag policy drifts and compile the final audit report.

## 3. Benefits
- **No Command Hallucinations:** The cloud operator generated CLI commands are inspected by the user before execution.
- **Role Isolation:** The query engine is kept separate from the risk assessor, ensuring clear separation of concerns.
