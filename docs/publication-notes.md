# Publication Notes

This public version was prepared from a private Asterisk Helpdesk configuration project.

Sanitization performed:

- removed the original `.git` directory and history;
- removed production deployment logic from CI/CD;
- replaced internal IP addresses with documentation-only networks;
- replaced real SIP endpoint secrets with placeholders;
- replaced real DID/routing identifiers with example values;
- removed internal CDR links and organization-specific operational notes;
- removed comments that were not suitable for a public portfolio repository.

Recommended before publishing:

- review every file manually;
- create a new empty public repository;
- push this sanitized tree only;
- do not push the original private repository history.
