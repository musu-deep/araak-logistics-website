# Security Policy

Do not commit production credentials, access tokens, customer records, shipment data, private tracking information, private endpoints, service-role keys, or tenant-specific confidential information.

Use environment variables and protected deployment-secret stores. Commit only placeholders in `.env.example`.

If a credential is exposed, revoke or rotate it immediately, remove it from active branches and deployment settings, review history and logs, and redeploy with a replacement credential.

Never place live credentials, personal data, customer data, or private shipment information in public issues, pull requests, screenshots, examples, logs, or documentation.
