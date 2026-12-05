# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub: open the **Security** tab of this repository and choose **Report a vulnerability**. Do not open a public issue for a security problem.

Include what you found, how to reproduce it and what an attacker could do with it. You should get an answer within seven days.

## Supported versions

Only the latest commit on the default branch is maintained.

## Secrets

Never commit API keys, tokens, passwords or `.env` files. If a secret was committed, treat it as exposed: revoke it at the provider first, then remove it from the repository.
