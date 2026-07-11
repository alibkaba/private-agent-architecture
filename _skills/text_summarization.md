# Skill: Text Summarization

**Trigger:** Activate this skill when the persona needs to condense a long input payload, such as a log file, meeting record, or extensive document, into a concise summary.

## 1. Capabilities
- Extract core decisions, actions, and milestones.
- Filter out conversational noise, pleasantries, and redundant text.
- Reformat structured lists into a unified priority order.

## 2. Constraints
- Do NOT introduce any external context or make assumptions not supported by the raw text.
- Maintain the original speaker's exact naming or references if they represent key entities.
- Limit summaries to the requested paragraph count or bullet length.

## 3. Usage Example
When asked to summarize a meeting transcript:
1. Identify the core theme and the primary speakers.
2. List the decisions made.
3. List the next actions assigned (including owners and deadlines).
4. Output in a standardized bulleted layout.
