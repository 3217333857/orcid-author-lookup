# ORCID Author Lookup

Personal non-commercial tooling for querying public ORCID author metadata.

This repository is used as the public application page for an ORCID Public API
client. The client is intended for personal research data enrichment and only
reads public ORCID record data through the `/read-public` scope.

## ORCID Application Settings

- Application URL: `https://github.com/3217333857/orcid-author-lookup`
- Redirect URI: `https://3217333857.github.io/orcid-author-lookup/orcid/callback/`

The redirect page is a static GitHub Pages endpoint for OAuth callback
registration. The current script usage is machine-to-machine public record
lookup with client credentials, so the redirect endpoint is only provided for
ORCID application registration compatibility.

## Scope

- Search public ORCID registry data.
- Read public ORCID record summaries.
- Do not request limited-access data.
- Do not write to ORCID records.
- Do not store or publish ORCID API secrets in this repository.
