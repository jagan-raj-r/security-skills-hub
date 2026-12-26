# Usage guide

Example prompts:

- "Run secure-code-review on this pull request diff." (paste diff)
- "Security review of src/auth/ in this Express app. Focus on access control and session handling."
- "Is this Python function safe?" (paste snippet)
- "Review the file upload handler and give a secure rewrite for each finding."
- "Review this Java service for deserialization and SSRF only."

Tips: state language, framework and whether the code is internet-facing; provide the full request path (route to handler) for better tracing.
