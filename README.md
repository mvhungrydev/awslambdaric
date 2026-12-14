# Lambda Container Image on RHEL 9 (UBI) — Offline Build Runbook

[Approach at a glance](#1-approach-at-a-glance) [Download the wheels (internet-connected Windows PC, VS Code terminal)](#2-download-the-wheels-internet-connected-windows-pc-vs-code-terminal) [Upload to Artifactory](#3-upload-to-artifactory) [Supporting files](#4-supporting-files) [Dockerfile](#5-dockerfile) [Handler pattern (boto3)](#6-handler-pattern-boto3) [Build, push, deploy](#7-build-push-deploy) [Local testing (optional)](#8-local-testing-optional) [Operational notes](#9-operational-notes) [Checklist](#10-checklist)

How to build a Python Lambda container image on Red Hat UBI 9 in an environment with **no outbound internet**, where every dependency comes from the **internal yum repo** or **Artifactory**, and ship it to **Amazon ECR**.

---

## 1. Approach at a glance

| Piece | Source | Why |
| --- | --- | --- |
| Base image (`ubi9/ubi-minimal`) | Artifactory Docker remote repo (proxy of `registry.access.redhat.com`) | No direct pull from Red Hat |
| OS packages (`python3.12`, pip) | Internal yum repo (RHEL 9 AppStream mirror) | No access to Red Hat CDN |
| Python packages (`boto3`, `awslambdaric`) | Artifactory PyPI repo | No access to pypi.org |
| Lambda runtime | `awslambdaric` (installed via pip) | UBI has no Lambda runtime built in — AWS base images do |
| Image registry | Amazon ECR | Where Lambda pulls the image from |

**Flow:**

```
[Internet-connected Windows PC]                 [Internal network — no outbound]
  pip download wheels ──zip──► upload ──► Artifactory (pypi-local)
                                                   │
  Artifactory Docker remote ── UBI 9 base ─────────┤
  Internal yum repo ──────── python3.12 ───────────┤
                                                   ▼
                                    docker buildx build ──push──► ECR ──► Lambda
```

> **Before you start:** check whether bringing an external package into the network needs a security review or scan. In no-outbound environments it usually does, even for AWS-published packages.

---

## 2. Download the wheels (internet-connected Windows PC, VS Code terminal)

Wheels (`.whl`) are pre-built Python packages — they are already zip archives. `pip download` fetches the package **and its dependencies** (e.g. `awslambdaric` pulls in `simplejson`).

### Check your terminal shell first

VS Code's terminal defaults to **PowerShell** on Windows. The shell name is shown in the dropdown at the top-right of the terminal panel. Use the matching command block below.

Use `python -m pip` (or `py -m pip` if `python` isn't recognised) so pip runs under the interpreter VS Code has selected (shown in the bottom status bar).

### PowerShell (default)

```powershell
python -m pip download awslambdaric `
  --platform manylinux2014_x86_64 `
  --python-version 3.12 `
  --only-binary=:all: `
  -d wheels

Compress-Archive -Path wheels -DestinationPath lambdaric-wheels.zip
```

### Command Prompt (cmd)

```cmd
python -m pip download awslambdaric --platform manylinux2014_x86_64 --python-version 3.12 --only-binary=:all: -d wheels
```

Zip via right-click on `wheels` → **Send to → Compressed (zipped) folder**.

### Git Bash / Linux

```bash
python -m pip download awslambdaric \
  --platform manylinux2014_x86_64 \
  --python-version 3.12 \
  --only-binary=:all: \
  -d wheels/

zip -r lambdaric-wheels.zip wheels/
```

### What the flags mean

| Flag | Meaning |
| --- | --- |
| `--platform manylinux2014_x86_64` | Fetch **Linux** wheels even though you're on Windows. Use `manylinux2014_aarch64` for arm64 (Graviton) Lambdas. |
| `--python-version 3.12` | Fetch wheels for Python 3.12 (matches the image), regardless of your local Python version. |
| `--only-binary=:all:` | Wheels only — no source packages that would need compiling. Required when using `--platform`. |
| `-d wheels` | **D**estination folder for the downloaded files. Created if it doesn't exist. |

### Verify

Filenames in `wheels\` should contain `manylinux` or `py3-none-any` — **not** `win_amd64`. If you see `win_amd64`, the `--platform` flag was dropped.

> Only `awslambdaric` (and its own dependencies) is downloaded here. `boto3` is expected to be available from Artifactory already (via the PyPI remote/virtual repo) and is resolved from there at build time.
> 
> Pin the version for reproducibility, e.g. `awslambdaric==3.0.0` — use the version you've tested.

---

## 3. Upload to Artifactory

Two options. **Option A is preferred** — pip then resolves the packages like any other, and the upload is auditable.

Replace throughout: - `artifactory.corp.example.com` → your Artifactory host - `pypi-local` / `generic-local` → your repo keys - `USER` / `TOKEN` → your username and an Artifactory access token (or API key)

### Option A — PyPI local repo (recommended)

Ask your Artifactory admin for (or confirm the existence of): 1. A **PyPI local** repo (e.g. `pypi-local`) — holds packages you upload 2. A **PyPI remote** repo (e.g. `pypi-remote`) — proxies pypi.org, if policy allows 3. A **PyPI virtual** repo (e.g. `pypi-virtual`) — combines local + remote behind one URL; this is what pip points at

Unzip the archive on the internal side, then upload each wheel using **one** of the methods below.

#### A1. JFrog CLI (simplest, handles many files)

```powershell
jf config add corp --url https://artifactory.corp.example.com --user USER --access-token TOKEN
jf rt upload "wheels/*.whl" pypi-local/ --server-id corp
```

#### A2. twine (standard Python upload tool)

```powershell
python -m twine upload `
  --repository-url https://artifactory.corp.example.com/artifactory/api/pypi/pypi-local `
  -u USER -p TOKEN `
  wheels/*.whl
```

(`twine` itself must be installed — from Artifactory, or downloaded alongside the other wheels.)

#### A3. curl (no extra tools)

One PUT per file. In PowerShell use `curl.exe` (plain `curl` is an alias for `Invoke-WebRequest`):

```powershell
Get-ChildItem wheels\*.whl | ForEach-Object {
  curl.exe -u USER:TOKEN -T $_.FullName `
    "https://artifactory.corp.example.com/artifactory/pypi-local/$($_.Name)"
}
```

Bash equivalent:

```bash
for f in wheels/*.whl; do
  curl -u USER:TOKEN -T "$f" \
    "https://artifactory.corp.example.com/artifactory/pypi-local/$(basename "$f")"
done
```

#### Verify

Browse `pypi-local` in the Artifactory UI, or:

```bash
python -m pip index versions awslambdaric \
  --index-url https://USER:TOKEN@artifactory.corp.example.com/artifactory/api/pypi/pypi-virtual/simple
```

### Option B — Generic repo (fallback)

Upload the zip as-is:

```powershell
curl.exe -u USER:TOKEN -T lambdaric-wheels.zip `
  "https://artifactory.corp.example.com/artifactory/generic-local/lambda-deps/lambdaric-wheels.zip"
```

The Dockerfile then downloads, unzips and installs offline (see the variant in §5).

---

## 4. Supporting files

### `pip.conf` — points pip at Artifactory (keep out of git)

```ini
[global]
index-url = https://USER:TOKEN@artifactory.corp.example.com/artifactory/api/pypi/pypi-virtual/simple
```

Passed into the build as a **BuildKit secret** so the token is never stored in an image layer. Do **not** use `ARG` or `ENV` for credentials — both are visible in image history.

### `internal.repo` — internal yum repo

```ini
[rhel9-baseos]
name=Internal RHEL 9 BaseOS
baseurl=https://yum.corp.example.com/rhel9/baseos/x86_64/
enabled=1
gpgcheck=1

[rhel9-appstream]
name=Internal RHEL 9 AppStream
baseurl=https://yum.corp.example.com/rhel9/appstream/x86_64/
enabled=1
gpgcheck=1
```

`python3.12` comes from **AppStream**, so it must be mirrored internally.

### `requirements.txt`

```text
boto3==1.35.*
botocore==1.35.*
awslambdaric
```

Pin boto3 rather than relying on whatever version the image might carry. Putting `awslambdaric` here keeps all Python deps in one place.

---

## 5. Dockerfile

```dockerfile
# Base image via Artifactory Docker remote repo
FROM artifactory.corp.example.com/docker-remote/ubi9/ubi-minimal:latest

# Swap Red Hat's public repo for the internal mirror
COPY internal.repo /etc/yum.repos.d/
RUN rm -f /etc/yum.repos.d/ubi.repo && \
    microdnf install -y python3.12 python3.12-pip && \
    microdnf clean all

WORKDIR /var/task
ENV PYTHONPATH=/var/task

# Python deps from Artifactory; pip.conf mounted as a secret
COPY requirements.txt .
RUN --mount=type=secret,id=pipconf,target=/etc/pip.conf \
    python3.12 -m pip install --no-cache-dir \
      -r requirements.txt --target /var/task

COPY app/ .

# awslambdaric is the Lambda runtime: it polls the Runtime API and calls the handler
ENTRYPOINT ["python3.12", "-m", "awslambdaric"]
CMD ["handler.lambda_handler"]
```

**Line by line — the pip install:** - `-r requirements.txt` — install everything listed in the requirements file - `--no-cache-dir` — don't keep pip's download cache in the image (smaller image) - `--target /var/task` — install into the Lambda task root, next to your code

### Variant for Option B (generic repo zip)

Replace the pip `RUN` with:

```dockerfile
RUN --mount=type=secret,id=artcreds,target=/run/secrets/artcreds \
    --mount=type=secret,id=pipconf,target=/etc/pip.conf \
    microdnf install -y unzip && \
    curl -fsS -u "$(cat /run/secrets/artcreds)" -o /tmp/wheels.zip \
      https://artifactory.corp.example.com/artifactory/generic-local/lambda-deps/lambdaric-wheels.zip && \
    unzip /tmp/wheels.zip -d /tmp && \
    python3.12 -m pip install --no-cache-dir --find-links /tmp/wheels \
      -r requirements.txt --target /var/task && \
    rm -rf /tmp/wheels /tmp/wheels.zip && microdnf clean all
```

`--find-links` lets pip take `awslambdaric` from the unzipped wheels, while `boto3` and anything else in `requirements.txt` still resolve from Artifactory via the mounted `pip.conf`. `artcreds` is a file containing `USER:TOKEN`.

---

## 6. Handler pattern (boto3)

```python
import boto3

acm = boto3.client("acm")  # module level: reused across warm invocations

def lambda_handler(event, context):
    paginator = acm.get_paginator("list_certificates")
    for page in paginator.paginate():
        for cert in page["CertificateSummaryList"]:
            ...
```

- Create clients **outside** the handler so warm starts reuse the connection.
- No hard-coded credentials or region — boto3 uses the execution role and `AWS_REGION`.
- Use paginators for list calls; large accounts span multiple pages.

---

## 7. Build, push, deploy

### One-time: create the ECR repo

```bash
aws ecr create-repository --repository-name acm-cert-import \
  --image-scanning-configuration scanOnPush=true
```

### Build and push

```bash
ACCT=123456789012
REGION=us-east-1
REPO=$ACCT.dkr.ecr.$REGION.amazonaws.com/acm-cert-import
TAG=$(git rev-parse --short HEAD)

aws ecr get-login-password --region $REGION | \
  docker login --username AWS --password-stdin $ACCT.dkr.ecr.$REGION.amazonaws.com

docker buildx build \
  --secret id=pipconf,src=./pip.conf \
  --platform linux/amd64 \
  --provenance=false \
  -t $REPO:$TAG --push .
```

| Flag | Why |
| --- | --- |
| `--secret id=pipconf,...` | Supplies Artifactory credentials to the build without baking them in |
| `--platform linux/amd64` | Must match the function architecture (`linux/arm64` for Graviton). Critical when building on Apple Silicon. |
| `--provenance=false` | Newer buildx adds attestation manifests; Lambda rejects those image indexes ("manifest not supported") |

### Deploy

```bash
aws lambda update-function-code --function-name acm-cert-import \
  --image-uri $REPO@sha256:<digest>
```

Deploy by **digest** or immutable tag. Re-pushing `:latest` does not update a function that already resolved it.

### Network path to ECR

ECR is outside the internal network, so the build host needs a sanctioned route: - **Build host in AWS:** VPC interface endpoints for `ecr.api` and `ecr.dkr`, plus an **S3 gateway endpoint** (layers are stored in S3). - **Build host on-prem:** corporate proxy (`HTTPS_PROXY` for Docker), or Artifactory replication to ECR.

---

## 8. Local testing (optional)

UBI has no Runtime Interface Emulator built in. Fetch the `aws-lambda-rie` binary (from AWS's GitHub releases, via an Artifactory generic remote or the same download-and-upload process) and mount it:

```bash
docker run -p 9000:8080 \
  -v ~/.aws-lambda-rie:/aws-lambda \
  --entrypoint /aws-lambda/aws-lambda-rie \
  $REPO:$TAG python3.12 -m awslambdaric handler.lambda_handler

curl -XPOST localhost:9000/2015-03-31/functions/function/invocations -d '{}'
```

Alternatively, skip local testing and test in a dev Lambda.

---

## 9. Operational notes

- **Patching is on you.** AWS rebuilds its own Lambda base images; with UBI you rebuild on your schedule. ECR scan-on-push flags when the image falls behind.
- **Runtime constraints still apply:** read-only filesystem except `/tmp`; code runs as a non-root user.
- **IAM for the ACM import function:** `acm:ImportCertificate`, `acm:ListCertificates`, `acm:DescribeCertificate`, plus read access to the cert material source.
- **Consider an ECR lifecycle policy** to prune old images.

---

## 10. Checklist

- ☐ Security approval for external packages (if required)
- ☐ Artifactory Docker remote repo for UBI exists
- ☐ Artifactory PyPI local + virtual repos exist
- ☐ Internal yum repo mirrors RHEL 9 BaseOS + AppStream
- ☐ Wheels downloaded with `--platform manylinux2014_x86_64 --python-version 3.12`
- ☐ Wheels verified (no `win_amd64`) and uploaded to `pypi-local`
- ☐ `pip.conf` created locally and excluded from git
- ☐ ECR repo created with scan-on-push
- ☐ Network path from build host to ECR confirmed
- ☐ Image built with `--platform` and `--provenance=false`, pushed, deployed by digest