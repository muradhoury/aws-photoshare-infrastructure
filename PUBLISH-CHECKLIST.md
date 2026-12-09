# Before publishing

- Create a GitHub repository named `aws-photoshare-infrastructure` (suggested name), initially private.
- Review README.md and architecture diagram for accuracy; the diagram is a logical reconstruction, not a live export.
- Review all evidence crops for residual identifiers and confidential details. The scaling evidence contains instance IDs (resource identifiers, not credentials); redact them if preferred.
- The gallery screenshot is supplied separately for private review only. Do not publish photographs without appropriate permission. It is not linked in README.md.
- Do not include the original email screenshot, unsubscribe URL, account ID, credentials, private keys, `.env` contents, or raw alarm backups.
- Add actual sanitized scripts only after verifying functionality and licensing. Do not add a license for third-party code without permission.
- Confirm the high CPU alarm is back to OK and update its stale description.
- Review current AWS billing and decide whether to keep resources running.
