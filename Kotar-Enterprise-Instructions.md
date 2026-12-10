
# Kotar Enterprise – Docker Hub Access and Deployment

## Overview

Planetary Utilities distributes **Kotar Enterprise** through a private Docker Hub repository.

**Repository:** https://hub.docker.com/r/planetaryutilities/kotar-enterprise

Your organization receives a Docker Hub **Organization Access Token (OAT)** granting read-only access to this repository.

The token allows your organization to download Kotar Enterprise Docker images without becoming a member of the Planetary Utilities Docker Hub organization.

## 1. Credentials

Planetary Utilities provides the following information:

| Setting | Value |
|---|---|
| Registry | `docker.io` |
| Username | `planetaryutilities` |
| Password | Organization Access Token (OAT) |
| Repository | `planetaryutilities/kotar-enterprise` |
| Image version | `1.2.8-1` or the version provided |
| Permission | Image Pull (read-only) |

**Important:** The OAT is a registry credential, not a password for an individual Docker Hub account.

Treat it as a secret. Do not commit it to Git, include it in Dockerfiles, or share it through unencrypted email.

## 2. Authenticate to Docker Hub

### Standard Docker Login

Open a terminal or PowerShell and run:

```bash
docker login --username planetaryutilities
```

When prompted for a password, paste the **OAT provided by Planetary Utilities**.

Expected response:

```
Login Succeeded
```

**Note:** The OAT is used with the Docker CLI, not to sign in to the Docker Hub website or Docker Desktop graphical interface.

### Using the OAT Alongside an Existing Docker Hub Account

If you are already authenticated with your own Docker Hub account, use an isolated Docker configuration directory to avoid replacing your existing credentials.

#### Linux / macOS

```bash
mkdir -p ~/.docker-kotar

docker --config ~/.docker-kotar login --username planetaryutilities

docker --config ~/.docker-kotar pull planetaryutilities/kotar-enterprise:1.2.8-1
```

#### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force "$HOME\.docker-kotar"

docker --config "$HOME\.docker-kotar" login --username planetaryutilities

docker --config "$HOME\.docker-kotar" pull planetaryutilities/kotar-enterprise:1.2.8-1
```

This keeps Kotar registry authentication separate from your existing Docker configuration.

## 3. Pull Kotar Enterprise

Once authenticated, pull the approved version:

```bash
docker pull planetaryutilities/kotar-enterprise:1.2.8-1
```

Expected result:

```
Status: Downloaded newer image for planetaryutilities/kotar-enterprise:1.2.8-1
```

If the image is already downloaded, Docker may report that it is up to date.

### Verify the Download

```bash
docker image ls planetaryutilities/kotar-enterprise
```

The output should include:

```
REPOSITORY                          TAG
planetaryutilities/kotar-enterprise 1.2.8-1
```

The Docker image is now available locally.

## 4. Deploy with Docker Compose

### 4.1 Prerequisites

- An HTTPS hostname for Kotar. `http://localhost` is accepted for local testing only.
- An OIDC provider that returns a groups claim, such as Keycloak, Microsoft Entra ID or GitLab. Register a client with the redirect URI `https://<host>/auth/callback`.
- A GitLab instance for clone, fetch, pull and push. At least one is required.

### 4.2 Configuration files

Create this layout in an empty directory:

```
compose.yaml
kotar.env
secrets/oidc_client_secret
secrets/session_secret
```

Create the secret files. The container runs as uid 101 and must be able to read them:

```bash
mkdir -p secrets
printf '%s' '<OIDC client secret>' > secrets/oidc_client_secret
openssl rand -hex 32 | tr -d '\n' > secrets/session_secret
chmod 644 secrets/*
chmod 700 secrets
```

Create `kotar.env` and replace the example values with your own:

```
PUBLIC_ORIGIN=https://kotar.example.org
OIDC_ISSUER=https://idp.example.org/realms/main
OIDC_CLIENT_ID=kotar
OIDC_CLIENT_SECRET_FILE=/run/secrets/oidc_client_secret
SESSION_SECRET_FILE=/run/secrets/session_secret
ALLOWED_GROUPS=kotar-users
GITLAB_PROVIDERS=[{"origin":"https://gitlab.example.org","label":"Our GitLab"}]
GIT_PUBLIC_HOSTS=
```

| Variable | Required | Value |
|---|---|---|
| `PUBLIC_ORIGIN` | Yes | HTTPS origin users browse to, with no path. |
| `OIDC_ISSUER` | Yes | OIDC issuer URL (HTTPS). |
| `OIDC_CLIENT_ID` | Yes | OIDC client ID. |
| `OIDC_CLIENT_SECRET_FILE` | Yes | `/run/secrets/oidc_client_secret` |
| `SESSION_SECRET_FILE` | Yes | `/run/secrets/session_secret` |
| `ALLOWED_GROUPS` | Yes | Comma-separated groups allowed to sign in. Empty denies everyone. |
| `GITLAB_PROVIDERS` | Yes | JSON array of 1–32 GitLab instances. |
| `OIDC_SCOPES` | No | Default `openid profile email groups`. With GitLab as the OIDC provider: `openid profile email`. |
| `OIDC_GROUPS_CLAIM` | No | Claim holding groups. Default `groups`. Use a dotted path for nested claims, e.g. `realm_access.roles`. |
| `SESSION_TTL_HOURS` | No | `1`–`24`, default `24`. |
| `GIT_PUBLIC_HOSTS` | No | Hosts allowed for public clones. Unset means `github.com`; empty allows none. |
| `NODE_EXTRA_CA_CERTS` | With a private CA | Path to a PEM bundle mounted into the container. |

An internal GitLab also needs `"allowPrivateNetwork": true` in its `GITLAB_PROVIDERS` entry.

### 4.3 Compose file

Create `compose.yaml`:

```yaml
services:
  kotar:
    image: planetaryutilities/kotar-enterprise:1.2.8-1
    env_file:
      - kotar.env
    secrets:
      - oidc_client_secret
      - session_secret
    ports:
      - "8080:8080"
    restart: unless-stopped

secrets:
  oidc_client_secret:
    file: ./secrets/oidc_client_secret
  session_secret:
    file: ./secrets/session_secret
```

With a private CA, add to the `kotar` service:

```yaml
    volumes:
      - ./certs/ca.pem:/etc/kotar/ca.pem:ro
    environment:
      NODE_EXTRA_CA_CERTS: /etc/kotar/ca.pem
```

### 4.4 Start and verify

Start:

```bash
docker compose up -d
```

Verify container status:

```bash
docker compose ps
```

Check application health:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' http://localhost:8080/healthz
```

Expected HTTP status:

```
200
```

For production deployments, configure an HTTPS reverse proxy. The IDE requires HTTPS when accessed through a hostname other than `localhost`.

## 5. Kubernetes Deployment

For Kubernetes deployments, create an image pull secret containing the OAT.

### 5.1 Create the Registry Secret

#### Linux / macOS

```bash
read -rsp "Docker Hub OAT: " DOCKERHUB_OAT
echo

kubectl -n YOUR_NAMESPACE create secret docker-registry kotar-enterprise-pull \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=planetaryutilities \
  --docker-password="$DOCKERHUB_OAT"

unset DOCKERHUB_OAT
```

Replace `YOUR_NAMESPACE` with the target namespace.

The namespace must already exist.

For automated deployments, retrieve the token from your organization's secret-management system rather than embedding it in deployment scripts.

### 5.2 Reference the Registry Secret

Add `imagePullSecrets` to the Kubernetes Deployment:

```yaml
spec:
  template:
    spec:
      imagePullSecrets:
        - name: kotar-enterprise-pull
      containers:
        - name: kotar
          image: planetaryutilities/kotar-enterprise:1.2.8-1
```

Kubernetes uses the supplied credentials to authenticate to Docker Hub and pull the private image.

The registry secret must exist in the same namespace as the application.

**Note:** This is a configuration fragment, not a complete Kubernetes Deployment manifest.

## 6. Updating Kotar Enterprise

When Planetary Utilities publishes a new release, update the image tag.

For example:

```bash
docker pull planetaryutilities/kotar-enterprise:NEW_VERSION
```

Update the image reference in `compose.yaml`:

```yaml
image: planetaryutilities/kotar-enterprise:NEW_VERSION
```

Apply the update:

```bash
docker compose up -d
```

The existing OAT can be reused for newer versions as long as it remains valid and retains repository access.

For production deployments, use explicit version tags rather than `latest`.

## 7. Token Security

The OAT grants access to a private commercial software image and must be protected accordingly.

- Store the OAT in your organization's approved secret-management system.
- Restrict access to personnel and deployment automation requiring image-pull permissions.
- Never commit the OAT to Git or include it in container images.
- Do not share the token through unencrypted email or support tickets.
- Contact Planetary Utilities if the token is compromised or expires.
- Remove obsolete credentials when they are no longer required.

The OAT grants permission to download images. It does not grant access to Planetary Utilities systems, GitLab repositories, or other Docker Hub repositories.

Revoking the token prevents subsequent authenticated pulls but does not remove images already downloaded.

## 8. Troubleshooting

| Problem | Possible cause / solution |
|---|---|
| `unauthorized: authentication required` | Incorrect, expired, or revoked OAT |
| `pull access denied` | Token lacks Image Pull permission or repository name is incorrect |
| `manifest unknown` | Requested image version is unavailable |
| Docker login succeeds but pull fails | Repository permission is missing |
| Kubernetes `ImagePullBackOff` | Missing or incorrectly configured image pull secret |
| Docker Desktop login fails | Authenticate through the Docker CLI using `docker login` |
| `env file ... kotar.env not found` | Create `kotar.env` next to `compose.yaml` (section 4.2) |
| Application exits after start | `docker compose logs kotar` names the setting. Commonly `GITLAB_PROVIDERS` is missing or invalid JSON |
| `Request could not be completed` (HTTP 502) | The container cannot reach or does not trust the OIDC provider or GitLab. Check `OIDC_ISSUER` and `NODE_EXTRA_CA_CERTS` |
| Token expired | Request a replacement OAT from Planetary Utilities |

For Docker Compose troubleshooting:

```bash
docker compose ps
docker compose logs kotar
```

For Kubernetes:

```bash
kubectl -n YOUR_NAMESPACE get pods
kubectl -n YOUR_NAMESPACE describe pod POD_NAME
```

Never include the OAT in support requests or diagnostic output.

## 9. Support and References

**Publisher:** Planetary Utilities  
**Product:** Kotar Enterprise  
**Docker repository:** https://hub.docker.com/r/planetaryutilities/kotar-enterprise

Additional references:

- [Kotar User Manual](https://github.com/planetaryutilities/kotar-support/wiki/User-Manual)
- [Kotar FAQ](https://github.com/planetaryutilities/kotar-support/wiki/FAQ)
- [Docker Organization Access Tokens](https://docs.docker.com/security/access-tokens/organization-access-tokens/)
- [Docker CLI Login](https://docs.docker.com/reference/cli/docker/login/)

For deployment assistance, provide the Docker version, image tag, and relevant error messages, excluding all credentials.
