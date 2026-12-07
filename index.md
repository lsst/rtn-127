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


## Architecture

The deployment consists of the following components:
```{rst-class} technote-wide-content
```
```text
User browser or CLI
        |
        | HTTPS
        v
     Traefik (Traefik manages TLS termination)
        |
        | HTTP inside the cluster
        v
 Rucio server service ----> PostgreSQL
        |
        +----> IRIS IAM for OIDC authentication

 Rucio daemon pods --------> PostgreSQL
        |
        +----> IRIS IAM for service tokens
        |
        +----> FTS ----> OIDC-enabled storage
```

The Rucio server is exposed as a `ClusterIP` service. Traefik provides the public HTTPS endpoint. The server and daemon pods use the same PostgreSQL database and IRIS IAM configuration, but receive them through their respective Helm values.

INDIGO IAM acts as an OAuth 2.0 authorization server and OpenID Connect provider, issuing tokens that Rucio, FTS, and compatible storage services can consume.


## Deployment parameters

The example deployment uses these values:

| Parameter | Value |
|---|---|
| Rucio endpoint | `https://server.your.endpoint.com` |
| WebUI endpoint | `https://webui.your.endpoint.com` |
| Rucio server image | `rucio/rucio-server:release-41.1.1` |
| Rucio daemon image | `rucio/rucio-daemons:release-40.3.0` |
| OIDC provider nickname | `indigo` |
| Rucio VO | `def` |
| PostgreSQL service | `postgres-postgresql` |
| PostgreSQL database | `rucio` |
| Transfer tool | `fts3` |
| Transfer scheme | `davs` |
| FTS endpoint | `https://fts3-test.gridpp.rl.ac.uk:8446` |

The IRIS IAM issuer URL is not included here and must be obtained from the IAM service. Use the issuer exactly as advertised by its OIDC discovery document, including any trailing slash.


## Prerequisites

Before deploying Rucio, ensure that:

1. `kubectl` and Helm are configured for the target cluster.
2. A Kubernetes namespace has been selected for Rucio.
3. PostgreSQL is reachable from that namespace.
4. The PostgreSQL database has been initialized with a Rucio schema compatible with the Rucio images being deployed. Merely starting PostgreSQL is not sufficient.
5. DNS and TLS for the public Rucio endpoint are managed by Traefik.
6. The Rucio server and daemon pods can reach the IRIS IAM issuer.
7. An IRIS IAM user with permission to register OIDC clients is available.
8. If token-based transfers are required, FTS and the relevant storage endpoints support the required audiences and scopes.

If PostgreSQL is in another namespace, replace the short service name with its fully qualified Kubernetes DNS name.


## Register the OIDC client in IRIS IAM

Register the Rucio OIDC client according to the requirements of the Rucio release being deployed. The configuration used here has one client entry supporting both interactive authentication and daemon token requests.

Configure the following redirect URIs:

```text
https://server.your.endpoint.com/auth/oidc_token
https://server.your.endpoint.com/auth/oidc_code
```

These URIs must exactly match the public Rucio authentication endpoint. Do not use the internal Kubernetes service name or an HTTP URL.

Configure the grant types required by the deployment:

- `authorization_code` for interactive user authentication.
- `client_credentials` for daemon-to-IAM token requests.
- Refresh-token support and `offline_access` if long-lived user-delegated workflows require them.

The basic authentication scopes are:

```text
openid profile offline_access email
```

For FTS and storage operations, configure only the capabilities required by the deployment. The example configuration requests:

```text
fts
storage.read:/
storage.write:/
storage.modify:/
storage.create:/
```

Current Rucio documentation also describes `storage.create:/` for some transfer workflows. The exact set must agree with IRIS IAM scope policies and the storage implementation (!!!!! TODO: will add in RSE WebDAV with Oauth soon); it should not be copied without checking.

The user token audience is commonly `rucio`. Service tokens requested for FTS and storage use the corresponding FTS or storage hostname. Record the resulting client ID and client secret securely.


## Create the Rucio IdP secret

Create `idpsecrets.json` locally, replacing all placeholders:
```{rst-class} technote-wide-content
```
```json
{
  "indigo": {
    "issuer": "IRIS_IAM_ISSUER_URL", # your oidc provider Issuer URL eg: https://iris-iam.stfc.ac.uk
    "redirect_uris": [
      "https://server.your.endpoint.com/auth/oidc_token",
      "https://server.your.endpoint.com/auth/oidc_code"
    ],
    "client_id": "IRIS_CLIENT_ID",
    "client_secret": "IRIS_CLIENT_SECRET",
    "SCIM": {
      "client_id": "unused",
      "client_secret": "unused"
    }
  }
}
```

The top-level key, `indigo`, is the local Rucio nickname for the provider. It must match `oidc.admin_issuer` and the client’s configured OIDC provider name. The legacy `SCIM` object is retained for compatibility with Rucio versions that expect it.

Validate the JSON and create the Kubernetes Secret:
```{rst-class} technote-wide-content
```
```bash
python3 -m json.tool idpsecrets.json >/dev/null

kubectl create namespace rucio \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl -n rucio create secret generic idpsecrets \
  --from-file=idpsecrets.json=./idpsecrets.json \
  --dry-run=client -o yaml | kubectl apply -f -
```

Do not commit `idpsecrets.json` or a database connection string containing its real password to Git. Use the site’s approved secret-management system, such as Sealed Secrets, External Secrets, or an equivalent deployment pipeline.


## Helm values

The following excerpts show the deployment-relevant settings. They are **not complete replacements** for the operational values files: retain the required resource limits, certificate mounts, monitoring configuration, and daemon counts.

In particular, the standard daemon chart does not start every daemon by default. The daemon replica counts must therefore be preserved explicitly.

### Server values
```{rst-class} technote-wide-content
```
```yaml
# values-server.yaml — relevant excerpt
replicaCount: 1
serverType: "all"

useDeprecatedImplicitSecrets: false
useSSL: false

image:
  repository: rucio/rucio-server
  tag: release-41.1.1

service:
  type: ClusterIP
  port: 80
  targetPort: 80
  protocol: TCP
  name: http

config:
  database:
    # Inject the real DSN from a secret rather than committing it.
    default: "postgresql+psycopg://rucio:password@postgres-postgresql/rucio"
    schema: "production"

  common:
    logdir: "/var/log/rucio"
    loglevel: "DEBUG"

  policy:
    permission: "generic"
    schema: "generic"

additionalEnvs:
  - name: RUCIO_SERVER_TYPE
    value: "all"
  - name: RUCIO_HOSTNAME
    value: "server.your.endpoint.com"
  - name: RUCIO_SERVER_ADMIN
    value: "RUCIO_ADMIN_EMAIL" # just add your personal email if you are using that as an admin inside rucio

  - name: RUCIO_CFG_WEBUI_URLS
    value: "https://webui.your.endpoint.com"
  - name: RUCIO_CFG_WEBUI_AUTH_ISSUER
    value: "indigo"
  - name: RUCIO_CFG_WEBUI_AUTH_TYPE
    value: "oidc"
  - name: RUCIO_CFG_OIDC_ADMIN_ISSUER
    value: "indigo"
  - name: RUCIO_CFG_OIDC_IDPSECRETS
    value: "/etc/rucio/oidc/idpsecrets.json"
  - name: RUCIO_CFG_OIDC_EXPECTED_AUDIENCE # its important to include both the IAM audience and the FTS audience
    value: "rucio fts3-test.gridpp.rl.ac.uk"

secretMounts:
  - secretName: idpsecrets
    mountPath: /etc/rucio/oidc/idpsecrets.json
    subPath: idpsecrets.json
```

The `expected_audience` value is specific to this deployment. Rucio’s normal user-token default is `rucio`; any additional audience must be justified by the tokens actually issued by IRIS IAM. The tokens issued by Indigo usually comes without audience unless requested with a specific audience hence adding rucio will mean the token will be issued with the audience. 

The `RUCIO_CFG_WEBUI_URLS` setting informs Rucio about the WebUI endpoint. It does not deploy the WebUI itself.

### Daemon values
```{rst-class} technote-wide-content
```
```yaml
# values-daemons.yaml — OIDC and conveyor excerpt
useDeprecatedImplicitSecrets: false

image:
  # Version recorded in the source deployment.
  # Align with the server version after compatibility testing.
  tag: release-40.3.0

additionalEnvs:
  - name: RUCIO_CFG_DATABASE_DEFAULT
    value: "postgresql+psycopg://rucio:password@postgres-postgresql/rucio"
  - name: RUCIO_CFG_DATABASE_SCHEMA
    value: "production"

  - name: RUCIO_CFG_WEBUI_AUTH_ISSUER
    value: "indigo"
  - name: RUCIO_CFG_WEBUI_AUTH_TYPE
    value: "oidc"
  - name: RUCIO_CFG_OIDC_ADMIN_ISSUER
    value: "indigo"
  - name: RUCIO_CFG_OIDC_IDPSECRETS
    value: "/etc/rucio/oidc/idpsecrets.json"
  - name: RUCIO_CFG_OIDC_EXPECTED_AUDIENCE
    value: "rucio fts3-test.gridpp.rl.ac.uk"

  - name: RUCIO_CFG_CONVEYOR_SCHEME
    value: "davs"
  - name: RUCIO_CFG_CONVEYOR_TRANSFERTOOL
    value: "fts3"

secretMounts:
  - secretName: idpsecrets
    mountPath: /etc/rucio/oidc/idpsecrets.json
    subPath: idpsecrets.json

config:
  client:
    rucio_host: "https://server.your.endpoint.com"
    auth_host: "https://server.your.endpoint.com"
    auth_type: "oidc"
    vo: "def"
    account: "root"
    oidc_enabled: "True"
    oidc_providers: "indigo"

  database:
    default: "postgresql+psycopg://rucio:password@postgres-postgresql/rucio"
    schema: "production"

  oidc:
    idpsecrets: "/etc/rucio/oidc/idpsecrets.json"
    admin_issuer: "indigo"
    expected_audience: "rucio fts3-test.gridpp.rl.ac.uk"
    expected_scope: >-
      openid profile storage.read:/ storage.write:/ storage.modify:/

  conveyor:
    transfertool: "fts3"
    ftshosts: "https://fts3-test.gridpp.rl.ac.uk:8446"
    scheme: "davs"
    use_oidc: "True"
    allow_user_oidc_tokens: "True"
    request_oidc_scope: >-
      fts storage.read:/ storage.write:/ storage.modify:/
    request_oidc_audience: "fts3-test.gridpp.rl.ac.uk"
    poller_oidc_support: "True"

  policy:
    permission: "generic"
    schema: "generic"
    lfn2pfn_algorithm_default: "hash"

  monitor:
    enable_metrics: true
```

Configuration supplied through both `config:` and `RUCIO_CFG_*` environment variables should be reviewed periodically to ensure the two representations do not drift apart.

## Install or upgrade Rucio

Add the Rucio Helm repository:

```bash
helm repo add rucio https://rucio.github.io/helm-charts
helm repo update
```

Install the server using the completed values file:

```bash
helm upgrade --install rucio-server rucio/rucio-server \
  --namespace rucio \
  --values values-server.yaml \
  --wait --timeout 10m
```

Install the daemons:

```bash
helm upgrade --install rucio-daemons rucio/rucio-daemons \
  --namespace rucio \
  --values values-daemons.yaml \
  --wait --timeout 10m
```

For reproducible operations, pin the Helm chart versions tested with the selected Rucio images. Chart values and supported daemon names can differ between chart releases.

Check the resulting resources:

```bash
kubectl -n rucio get pods
kubectl -n rucio get services
helm -n rucio status rucio-server
helm -n rucio status rucio-daemons
```

## Configure Traefik

Configure the existing Traefik deployment to route:

```text
https://server.your.endpoint.com/
```

to the Rucio server Kubernetes service on port `80`.

With `useSSL: false`, Traefik must terminate TLS (or whatever ingress you use). It should forward the original Host header and the usual forwarding headers, including the client address and original protocol. The OIDC callback paths must remain publicly reachable:

```text
/auth/oidc_token
/auth/oidc_code
```

If TCP TLS passthrough is used instead, the Rucio server must be configured to terminate TLS itself, including appropriate certificates and service settings. That is a different configuration from the one shown here.

## Link IAM identities to Rucio accounts

OIDC authentication does not automatically authorize an arbitrary IRIS IAM user as a Rucio user. Each user must have a Rucio account and an OIDC identity linked to it.

The identity consists of:

- `SUB`: the IAM token’s `sub` claim.
- `ISS`: the IAM token’s `iss` claim.

Using an administrative Rucio identity, add the mapping:
```{rst-class} technote-wide-content
```
```bash
rucio-admin identity add \
  --account RUCIO_ACCOUNT \
  --type OIDC \
  --id "SUB=IAM_SUBJECT, ISS=IRIS_IAM_ISSUER_URL" \
  --email USER_EMAIL
```

The issuer string must match the token exactly, including a trailing slash where present. Preserve the comma and single space between the `SUB` and `ISS` fields.

Do not use the `root` account for ordinary end-user validation.

## Validation

### Check the unauthenticated server endpoint
```{rst-class} technote-wide-content
```
```bash
curl --fail --silent --show-error \
  https://server.your.endpoint.com/ping
```

A successful response confirms external routing and basic server availability, but not OIDC authentication.

### Check OIDC discovery
```{rst-class} technote-wide-content
```
```bash
curl --fail --silent --show-error \
  "${IRIS_ISSUER%/}/.well-known/openid-configuration"
```

Confirm that the server and daemon pods can also resolve and connect to the issuer.

### Check secret availability

Exec into the relevant server and conveyor pods and verify that this file is readable:

```text
/etc/rucio/oidc/idpsecrets.json
```

Do not print its contents into terminal logs or CI output.

### Test user authentication

Using a Rucio client compatible with the deployed server:
```{rst-class} technote-wide-content
```
```bash
rucio --auth-strategy oidc \
  --account RUCIO_ACCOUNT \
  --oidc-issuer indigo \
  whoami
```

A browser or device-authorization flow should complete through IRIS IAM and return the mapped Rucio account.

If authentication fails, compare the token’s `iss`, `aud`, and `scope` claims with the Rucio configuration. Avoid uploading tokens to public JWT-decoding websites or logging complete bearer tokens.

### Test daemon token acquisition

Where FTS transfers are enabled, run Rucio’s token-request test from a conveyor environment. Request tokens for the FTS audience and each required scope, confirming only that a token was returned rather than printing the token itself.

Also verify that:

- Each relevant RSE has a `davs` protocol.
- The RSE has OIDC support enabled.
- Its storage accepts the requested audience and capability scopes.
- FTS accepts the `fts` scope and the configured FTS audience.
- Any `oidc_base_path` setting agrees with the storage’s expected scope path.

Successful user login alone does not demonstrate that FTS or storage token flows are working.

## Operational considerations

- Remove authentication-token fields from Apache access-log formats.
- Reduce `DEBUG` logging after troubleshooting.
- Keep database and IAM credentials out of Git and CI logs.
- Test server and daemon image upgrades together and record compatible Helm chart versions.
- Back up PostgreSQL independently of the Rucio Helm releases. 
- Ensure the Prometheus `ServiceMonitor` labels and namespace match the cluster’s monitoring installation.
- Treat the FTS test endpoint and broad storage scopes as test-specific settings, not production defaults.

## References

- [Rucio server installation and OIDC configuration](https://rucio.cern.ch/documentation/operator/installing_server/)
- [Rucio Helm charts](https://github.com/rucio/helm-charts)
- [INDIGO IAM overview](https://indigo-iam.github.io/v/v1.15.0/docs/overview/)
- [Documenteer technotes](https://documenteer.lsst.io/technotes/)

