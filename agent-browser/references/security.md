# Security features

All security features are opt-in (disabled by default).

## Contents
- Content boundaries
- Domain allowlist
- Action policy
- Action confirmation
- Output truncation
- Credential protection
- Production config example

---

## Content boundaries

Wraps page output with random-nonce boundary markers, helping distinguish tool output from page content (prevents prompt injection):

```bash
agent-browser --content-boundaries open example.com
```

## Domain allowlist

Restricts navigation, sub-resources, WebSockets, and data exfiltration to approved domains:

```bash
agent-browser --allowed-domains "*.example.com,api.service.com" open example.com
```

## Action policy

Controls which operations agents can perform via JSON policy file:

```json
{
  "eval": "deny",
  "download": "confirm",
  "upload": "confirm",
  "navigate": "allow",
  "snapshot": "allow"
}
```

```bash
agent-browser --action-policy ./policy.json open example.com
```

## Action confirmation

Requires explicit human approval for sensitive actions:

```bash
agent-browser --confirm-actions "navigate,eval,download" open example.com

# Approve or deny pending actions
agent-browser confirm <id>
agent-browser deny <id>
```

Pending actions auto-deny after 60 seconds. Non-TTY contexts auto-reject.

## Output truncation

Caps page-sourced content to prevent context window flooding:

```bash
agent-browser --max-output 50000 snapshot
```

## Credential protection

Auth vault passwords are AES-256-GCM encrypted and never included in LLM context. See [sessions.md](sessions.md) for auth vault usage.

## Production config example

```json
{
  "contentBoundaries": true,
  "maxOutput": 50000,
  "allowedDomains": ["*.yourdomain.com"],
  "actionPolicy": "./production-policy.json"
}
```
