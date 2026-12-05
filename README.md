# FodyCloud MVP

A one-page web app that deploys a public Git repo through [Coolify](https://coolify.io). Paste a repo URL, pick a branch and port, and get a live link.

This is an experiment, not a product. There are no accounts, no database and no quotas.

## How it works

```
Browser form -> Go server -> Coolify API -> Docker + Traefik
```

The server makes two API calls: one to create the app (with memory and CPU limits), one to start the deploy.

## Requirements

- Go 1.22 or newer (no other dependencies)
- A running Coolify instance with API access enabled
- A Coolify API token with `read`, `write` and `deploy` permissions

## Run it

```bash
export COOLIFY_URL="http://<vm-ip>:8000"
export COOLIFY_TOKEN="<your-token>"
cd simple-fody-cloud
go run ./cmd/server
```

Then open http://localhost:8080.

## Configuration

| Variable | Default | What it does |
|---|---|---|
| `COOLIFY_URL` | none (required) | Address of the Coolify dashboard |
| `COOLIFY_TOKEN` | none (required) | API token |
| `VM_IP` | `192.168.122.236` | VM IP used to build the sslip.io domain |
| `APP_MEMORY` | `128m` | Memory limit per app (also used as the swap limit) |
| `APP_CPUS` | `0.5` | CPU limit per app, in cores |

The server and project UUIDs are constants at the top of `cmd/server/main.go`. Change them to match your own Coolify instance. They can be found with:

```bash
curl -s -H "Authorization: Bearer $COOLIFY_TOKEN" "$COOLIFY_URL/api/v1/servers"
curl -s -H "Authorization: Bearer $COOLIFY_TOKEN" "$COOLIFY_URL/api/v1/projects"
```

## Project layout

```
cmd/server/main.go          page, form handler, startup
internal/coolify/client.go        API client (auth, requests, errors)
internal/coolify/applications.go  create app, deploy app
```

## Notes

- Each deploy creates a new app in Coolify. Delete test apps from its dashboard.
- Domains look like `http://<name>-<random>.<vm-ip>.sslip.io`. If the VM's IP changes, restart the server with the new `VM_IP`.
- Only the repo URL prefix (`https://`) and the project name are checked. The repo must be public, but the server does not verify that itself.
- If the page works but the site doesn't load, check the browser for a VPN extension, and check that the VM's clock is correct.