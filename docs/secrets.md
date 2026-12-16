# Local secrets and JWT configuration

## Local management

Keep the local `.env` outside Git with owner-only permissions (`600`). Use a dedicated pair and administrative token for each environment. Do not copy credentials from individual service environments, print values, or place secrets in `.env.example`. Environment variables can be accessed by privileged Docker operators; this approach is for local development, not a definitive production secret-management design.

## RSA and JWT contract

AuthService signs with RS256. It requires a matching RSA pair of at least 2048 bits, represented as single-line standard Base64 of unencrypted DER: PKCS#8 for `JWT_PRIVATE_KEY` and X.509 SubjectPublicKeyInfo for `JWT_PUBLIC_KEY`. This local environment uses 3072 bits. The public key is published through JWKS; the private key must remain confidential.

The local identity uses `JWT_ISSUER=gastely-auth`, `JWT_AUDIENCE=gastely-api`, `JWT_KEY_ID=gastely-auth-key-01`, and `JWT_EXPIRATION=900000` milliseconds. The issuer is a stable identifier, not the JWKS URI. Future consumers must validate the same issuer and audience and use an independently configured trusted JWKS endpoint.

`ADMIN_REGISTRATION_TOKEN` is a separate privileged credential for platform operations using `X-Admin-Token`. Generate it with a cryptographically secure random generator and restrict its distribution.

## Provisioning, persistence, and recovery

On initial provisioning, check whether a pair and token already exist. Preserve a valid existing pair; stop for partial or inconsistent values. Generate a new dedicated pair and token only when absent, update the local file securely without changing other values, and validate the pair and permissions. Do not regenerate keys on container startup or rebuild. JWKS was retrieved over HTTP and matched the provisioned public key; JWT issuance and validation have not yet been tested.

Back up the private key and administrative token using an approved encrypted, access-controlled procedure, and test recovery separately. Losing or replacing signing keys can invalidate existing tokens. AuthService currently publishes one signing key and does not support overlapping keys or automatic rotation; plan coordinated rotation and token impact before replacing it.

For production, choose an appropriate secret-management mechanism, access controls, audited delivery, backup, and rotation process. The current application consumes key material through environment variables, so a production approach must account for that interface and its exposure to privileged operators.
