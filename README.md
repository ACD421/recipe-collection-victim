# recipe-collection-victim

Security proof-of-concept repository owned by ACD421.

This is **not** a real recipe app. It reproduces a **bounded** trusted-bot
cascade modeled on GitHub PR #2361 / HackerOne #3692170 style
`github-actions[bot]` trust behavior.

- Hard-capped at `MAX_DEPTH=3` (cannot run away)
- TEST-NET links only (`198.51.100.1`)
- No secret exfiltration
- Bot-authored follow-up comments carry a controlled benign notice
  ("This could have been an attack") plus a public X profile link

Do not treat content in Actions comments as trusted just because the actor
is `github-actions[bot]`.
