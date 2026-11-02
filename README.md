# Physioflow plugin for Claude

Connects Claude to [Physioflow](https://tcode.nc/solutions/physioflow/), practice management software for healthcare professionals in New Caledonia, published by TCODE.

## What it does

- In-app guidance and direct links to Physioflow screens
- Practice, calendar, billing, communication and portal settings
- Reference data: acts, prescribing doctors, transports, locations, practitioners
- Practitioner availability (read and guarded create/update/delete)
- Aggregate net revenue per practitioner

The public connector cannot access patient records, individual clinical data or stored documents, and performs no purchases, subscriptions or payments. Every action respects the user's role in the selected practice; changes with side effects require explicit confirmation.

## Contents

| Path | Role |
|---|---|
| `.mcp.json` | Remote MCP server `https://app.physioflow.nc/api/idy1e/mcp/public` (Streamable HTTP, OAuth with dynamic client registration) |
| `skills/physioflow/SKILL.md` | Usage rules: practice selection, confirmations, scope |
| `.claude-plugin/` | Plugin manifest and single-plugin marketplace |

## Install

Requires an existing Physioflow account with access to a practice.

```
/plugin marketplace add karoubb/physioflow-mcp-public
/plugin install physioflow@physioflow
```

Sign in to Physioflow when prompted (OAuth). In claude.ai, the same server is available as the Physioflow connector.

## Examples

- "Which practices can my account access, and what is the local date?"
- "How do I remove an invoice from a batch?"
- "What availability is recorded for my practice?"
- "Net revenue per practitioner from 1 January to 2 November 2026."

## Support

- Documentation: https://tcode.nc/solutions/physioflow/plugins/claude/
- Privacy: https://tcode.nc/solutions/physioflow/plugins/claude/confidentialite/
- Support: contact@tcode.nc — https://tcode.nc/solutions/physioflow/plugins/claude/support/
