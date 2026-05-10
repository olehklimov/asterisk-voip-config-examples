# Asterisk Helpdesk Call Queue — Public Demo

This repository contains a sanitized public example of a legacy Asterisk-based helpdesk / call queue configuration.

The project demonstrates how a small helpdesk telephony node can be managed through version-controlled configuration files and a CI/CD workflow.

## What this project shows

- SIP endpoint template for helpdesk agents.
- IAX2 trunk definitions for upstream PBX routing.
- Dialplan logic for incoming DID routing, local extension routing, call recording and fallback routing.
- Asterisk Queue configuration for a helpdesk support line.
- GitLab CI/CD pipeline in **simulation mode**: it validates repository structure and checks for accidentally committed private data, but does not deploy anything.

## Important public-safety note

This is a public, sanitized version. Production identifiers were removed or replaced with documentation-only examples:

- real SIP passwords were replaced with `CHANGE_ME_*` placeholders;
- private IP addresses were replaced with documentation networks such as `192.0.2.0/24` and `198.51.100.0/24`;
- real phone numbers, internal URLs and organization-specific notes were removed;
- the original `.git` directory and production CI/CD deployment commands were removed.

Do **not** use this repository as-is in production. Treat it as a portfolio/demo project and adapt it to your environment.

## Repository layout

```text
.
├── configs/
│   └── asterisk/
│       ├── extensions.conf
│       ├── iax.conf
│       ├── iaxprov.conf
│       ├── queuerules.conf
│       ├── queues.conf
│       └── sip.conf
├── docs/
│   ├── ci-cd.md
│   └── publication-notes.md
├── .gitignore
├── .gitlab-ci.yml
├── README.md
└── SECURITY.md
```

## Asterisk files

| File | Purpose |
|---|---|
| `sip.conf` | SIP endpoint template and demo helpdesk extensions |
| `extensions.conf` | Dialplan for incoming calls, local calls, queue entry and trunk fallback |
| `iax.conf` | Example IAX2 upstream PBX/trunk definitions |
| `queues.conf` | Helpdesk queue configuration and static queue members |
| `queuerules.conf` | Optional queue penalty rules |
| `iaxprov.conf` | Placeholder for IAX provisioning notes |

## Demo extension plan

| Range | Purpose |
|---|---|
| `6330–6360` | Helpdesk SIP endpoints / queue agents |
| `0911` | Internal short code to enter the helpdesk queue |
| `18005550100` | Example public DID routed into the queue |

## CI/CD mode

The included `.gitlab-ci.yml` intentionally does not deploy to a real PBX. It only:

1. checks that required Asterisk configuration files exist;
2. runs a simple public-safety scan for private IPs and hardcoded production-style secrets;
3. creates a small artifact archive for review.

This keeps the repository safe for GitHub/GitLab publication while still showing the CI/CD approach.

## Production idea

In a private repository, the pipeline can be extended to:

- validate Asterisk syntax on a staging node;
- copy selected `.conf` files to `/etc/asterisk/`;
- reload only the affected modules: SIP, IAX2, dialplan or queues;
- use Ansible inventory and protected CI variables;
- require manual approval before production reload.

## Status

Portfolio/demo project. Sanitized for public indexing and technical review.

---

## Author / Public Links

**Oleh Klimov** — IT / Telecom Engineer, VoIP / SIP / Asterisk / Network Automation

Public profiles and related project collections:

- GitLab public examples: https://gitlab.com/public-examples-all
- LinkedIn profile: https://www.linkedin.com/in/oleh-klimov-it-telecom
- Personal portfolio page: https://oklimov.asuscomm.com/

This repository is part of my public portfolio with sanitized examples of telecom, VoIP and infrastructure automation projects.

