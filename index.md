# Token-based Rucio Deployment at the UK IDAC

```{abstract}
This technote describes deploying a Rucio server and its daemons on Kubernetes using the Rucio Helm charts. Authentication is provided by IRIS IAM, which uses INDIGO IAM as its OpenID Connect provider. PostgreSQL and Traefik are deployed and managed separately.

The example configuration also enables OIDC-based interaction with FTS and WebDAV storage. It reflects the UKDAC test deployment and should be adapted to the issuer, audiences, scopes, storage endpoints, and security policies of the target environment.

Moving Rucio towards OIDC based Authentication and IAM Groups based setups helps move away from x509 and its limitations, which are prone to renewal issues and constant CRL updates. X509 based Authentication management is messier long-term.

```

## Scope

This document covers:

- Rucio server and daemons deployment with Helm.
- PostgreSQL connectivity to an existing database service.
- OIDC client configuration for IRIS IAM.
- Mounting the Rucio `idpsecrets.json` file into server and daemon pods.
- External access through an existing Traefik installation.
- Linking IRIS IAM identities to Rucio accounts.
- Basic authentication and token-validation checks.

It does not cover:

- Installing or operating IRIS IAM itself.
- PostgreSQL installation, high availability, or backup.
- Installing Traefik or managing its certificates.
- Deploying the separate Rucio WebUI.
- Detailed RSE, storage, or FTS provisioning (yet).

