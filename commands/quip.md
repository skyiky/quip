---
description: Save a quick excerpt or takeaway to Obsidian AI Discussion
subtask: false
---

Save a quick excerpt, quote, or takeaway from this conversation to the Obsidian vault.

## Instructions

1. The user provided this context: `$ARGUMENTS`

2. Based on the argument, extract the relevant excerpt from the conversation. This could be:
   - A specific answer or explanation the assistant gave
   - A decision that was made
   - A useful code snippet or command
   - A recommendation or insight

3. **Determine today's date** in `YYYY-MM-DD` format.

4. **Append** to `<VAULT_PATH>/Quips.md`. If the file doesn't exist, create it with a `# Quips` heading first.

5. Append in this format:

```markdown

---

### <short title based on the excerpt>
**Date:** <YYYY-MM-DD>

<the relevant excerpt, cleaned up for readability — include code blocks if relevant>
```

Rules:
- Keep it short. This is a quick save, not a full transcript.
- If `$ARGUMENTS` names a specific topic (e.g. "the cors fix"), find that part of the conversation and extract just that.
- If `$ARGUMENTS` is vague (e.g. "that last thing"), grab the most recent substantive exchange.
- Preserve code blocks and commands verbatim.
- After appending, confirm what was saved in one sentence.
