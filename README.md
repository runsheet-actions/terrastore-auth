# terrastore-auth

GitHub Action that mints a GitHub OIDC token and exposes it to subsequent
Terraform steps as `TF_TOKEN_<hostname>`, so the Terraform remote backend
talks to [terrastore](https://terrastore.runsheet.dev) with no long-lived
secrets stored in your repo.

## Requirements

- The job must have `permissions: { id-token: write }`.
- The job must set `environment: <name>` — terrastore keys state by
  `(org, repo, workspace, environment)`, and the environment claim is what
  decides which bucket your state lands in.

## Usage

```yaml
jobs:
  apply:
    runs-on: ubuntu-latest
    environment: prod
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - uses: runsheet-actions/terrastore-auth@v1
      - run: terraform init
      - run: terraform apply -auto-approve
```

That's it — `terraform init` and `apply` pick up `TF_TOKEN_<hostname>` from
the environment automatically.

Your `backend.tf`:

```hcl
terraform {
  cloud {
    hostname     = "terrastore.runsheet.dev"
    organization = "your-github-org"
    workspaces { name = "infra" }   # any stack name you want
  }
}
```

## Inputs

| Name       | Default                     | Description                                             |
| ---------- | --------------------------- | ------------------------------------------------------- |
| `hostname` | `terrastore.runsheet.dev`   | Terrastore hostname.                                    |
| `audience` | `terrastore`                | OIDC audience to request. Must match the server's `--audience` flag. |

Override if you self-host terrastore on a different domain:

```yaml
- uses: runsheet-actions/terrastore-auth@v1
  with:
    hostname: terrastore.internal.example.com
    audience: terrastore-internal
```

## What it does under the hood

Roughly this, in shell form:

```bash
token=$(curl -sSfL \
  -H "Authorization: Bearer ${ACTIONS_ID_TOKEN_REQUEST_TOKEN}" \
  "${ACTIONS_ID_TOKEN_REQUEST_URL}&audience=terrastore" | jq -r '.value')
echo "::add-mask::$token"
echo "TF_TOKEN_terrastore_runsheet_dev=$token" >> "$GITHUB_ENV"
```

- Reads `ACTIONS_ID_TOKEN_REQUEST_URL` + `ACTIONS_ID_TOKEN_REQUEST_TOKEN`
  (which GitHub injects into every job that has `id-token: write`).
- Mints a signed GitHub OIDC JWT with the configured audience.
- Masks the JWT in logs.
- Writes `TF_TOKEN_<hostname>` to `$GITHUB_ENV`, so every subsequent step
  sees it.

The hostname is translated to a valid env-var suffix by replacing `.` with
`_` and `-` with `__45__` (Terraform's convention).

## License

MIT.
