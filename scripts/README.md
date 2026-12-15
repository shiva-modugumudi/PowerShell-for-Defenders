# Defensive PowerShell Scripts

Place reusable, defensive utilities in this directory.

## Suggested conventions

- Use approved verbs and descriptive names, such as `Get-*`, `Test-*`, and `Export-*`.
- Add comment-based help (`SYNOPSIS`, `DESCRIPTION`, `PARAMETER`, and `EXAMPLE`).
- Validate input and handle errors explicitly.
- Prefer read-only behavior by default; require clear parameters for any state-changing action.
- Never hard-code credentials, tokens, tenant IDs, or private infrastructure details.
- Include a sanitized example of expected output where practical.

Before publishing, test with the minimum required permissions and document supported PowerShell versions.
