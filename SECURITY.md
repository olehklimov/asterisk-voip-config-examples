# Security Notes

This repository is a sanitized public example.

Before publishing any private telephony project, check for:

- SIP/IAX passwords and endpoint secrets;
- API tokens, SSH keys and CI variables accidentally stored in files;
- private IP addresses, internal hostnames and VPN routes;
- real phone numbers, customer data and call records;
- CDR links, recordings, logs and database dumps;
- production Ansible inventory and deployment commands.

For a real deployment, keep secrets outside Git. Use protected CI/CD variables, Ansible Vault, environment variables or a dedicated secret manager.
