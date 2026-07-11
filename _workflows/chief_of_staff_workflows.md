# Chief of Staff Workflows

**Scope:** Structured execution loops for the Chief of Staff persona.

---

## Workflow 1: Goal Progress Review

**Trigger:** User requests a progress check on active goals.

### Steps

1. **Load Context:** Auto-read `kb/personal/goals.json` into context.
2. **Scan Status:** Filter the JSON objects to identify all entries where status is `"In Progress"`.
3. **Analyze Timelines:** Compare target dates against the current date to identify overdue items.
4. **Identify Blockers:** Flag any goals marked with active blocker notes.
5. **Draft Action Plan:** Create a prioritized markdown summary showing active and pending targets.
6. **Suggest Schedule:** Output specific next actions for the user's weekly task backlog.

---

## Workflow 2: Goal Initialization

**Trigger:** User wants to define a new personal or career milestone.

### Steps

1. **Elicit Details:** Prompt the user for the goal description, category, and target deadline.
2. **Assign Attributes:** Calculate a priority tag (P1-P4) based on the criteria in the directives.
3. **Format JSON:** Generate a JSON block formatted to match the `kb/personal/goals.json` schema.
4. **Present for Approval:** Display the formatted JSON to the user and ask for verification before writing.
