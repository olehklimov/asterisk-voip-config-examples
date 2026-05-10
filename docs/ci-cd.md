# CI/CD Notes

The original private project used GitLab Runner and Ansible to copy selected Asterisk configuration files and reload affected modules.

For public release, this repository uses simulation mode:

- no `sudo`;
- no Ansible inventory;
- no production host group names;
- no copying to `/etc/asterisk/`;
- no live `sip reload`, `iax2 reload`, `dialplan reload` or `queue reload all`.

A private production pipeline may look like this conceptually:

```text
commit config change
→ validate changed files
→ copy changed .conf files to staging/production using Ansible
→ reload only the affected Asterisk module
→ keep logs and allow rollback
```

Recommended private CI/CD controls:

- protected branches;
- manual approval for production reload;
- CI variables for inventory paths and target groups;
- no secrets inside repository files;
- backup current Asterisk configs before deployment.
