# Usage guide

Example prompts:

- "Turn these incident notes into a post-incident report: <paste chat log and alerts>"
- "Build a UTC timeline from this Slack export and flag conflicting times"
- "Write a postmortem for the phishing incident. Root cause is not known yet."
- "Summarise this incident for the leadership team, facts separate from guesses"
- "Here are the responder notes and the alert export; what is still unknown?"

Optional context.md: for a more accurate report, put a context.md next to your notes (systems and owners, time zone of your tools, severity SLAs, data classes, team roles). The skill reads it first and lists what it used under Assumptions. It works without it.

Always recheck the output against your own records. Each run can differ, and the skill only reports what the notes contain.

Install the skill folder in your tool's skills directory (see the main README).
