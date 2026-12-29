---
title: "CLI Overview"
description: "Introduction to the Vectis Mail CLI: how to install it, the flags and exit codes that the commands share, JSON output, and where the config files are."
---

The `vectis` CLI is a single Go binary that serves as both the command-line management tool and the API server. You install, configure, update, and check a server with it. Domains and mailboxes can be managed either here or in the admin dashboard.

## What the CLI does

The `vectis` binary has two operating modes:

- **`vectis serve`** -- starts the Go API server, which serves the REST API and the admin dashboard. The API container runs it, so you don't start it yourself.
- **All other subcommands** -- perform CLI operations like installation, configuration management, domain and mailbox management, updates, and backups.

Run the commands with `sudo`: most of them read `/etc/vectis/secrets.yaml`, which only root can read.

## Installation

The installer puts the `vectis` command on the server. It also installs Docker if needed, asks for your mail hostname and email address, and writes `config.yaml` and `secrets.yaml` to `/etc/vectis/`:

```bash
curl -fsSL https://get.vectismail.com | sudo bash
```

Nothing is running yet after that. The next two commands check the server and start Vectis:

```bash
sudo vectis preflight
sudo vectis install
```

- [`vectis preflight`](/cli/commands/#vectis-preflight) checks the operating system, CPU, RAM, disk space, ports, outbound port 25, and Docker, without changing anything. If something is wrong, it says what to do.
- [`vectis install`](/cli/commands/#vectis-install) downloads the container images, sets up the database, and starts all services. At the end, it shows the admin password and the DNS records to publish.

The [installation guide](/getting-started/installation/) explains each step.

### Build from source

You need Git and Go:

```bash
git clone https://github.com/Veltara-Works/vectis.git
cd vectis
go build -o vectis ./cmd/vectis
sudo install vectis /usr/local/bin/vectis
```

[`vectis verify`](/cli/commands/#vectis-verify) can't confirm a binary that you built yourself, because it isn't the published one.

## Global flags

| Flag | Description |
|------|-------------|
| `--config-dir PATH` | Folder with `config.yaml` and `secrets.yaml` (default: `/etc/vectis/`). |
| `--json` | Print the result as JSON. See [JSON output](#json-output). |
| `--quiet` | Show less output. Only `vectis backup create` and `vectis backup restore` use it. |
| `--verbose` | Show more output. Only `vectis install` uses it. |
| `--help`, `-h` | Show help for the command. |

`vectis --version` shows the installed version.

## Exit codes

Most commands use these exit codes:

| Code | Meaning |
|------|---------|
| `0` | Success. |
| `1` | Failure (details in output). |
| `2` | Missing or invalid input, or a configuration with errors. |

An unknown flag or a missing argument, for example `vectis logs` without a service, gives `1`.

Some commands give them a meaning of their own. For `vectis config diff`, for example, `1` means that changes are pending. The [command reference](/cli/commands/) lists these.

## JSON output

These commands support `--json`: `backup`, `config validate`, `config diff`, `config apply`, `domain`, `dsar`, `health`, `license verify`, `mailbox add`, `mailbox list`, `mailbox remove`, `status`, `tls status`, `update`, and `verify`. Lists are JSON arrays:

```bash
# Names of all domains
sudo vectis domain list --json | jq -r '.[].name'

# Services that aren't healthy
sudo vectis status --json | jq '.[] | select(.health != "healthy")'
```

Most error messages stay plain text, on stderr. Check the exit code before you parse the output.

## Config file locations

| File | Default path | Description |
|------|-------------|-------------|
| `config.yaml` | `/etc/vectis/config.yaml` | Infrastructure policy and settings. |
| `secrets.yaml` | `/etc/vectis/secrets.yaml` | Database passwords, API secrets, and the encryption key for backups. Mode `0600`. |

Both paths can be overridden with `--config-dir`.

Keep a copy of `secrets.yaml` outside of the server. Backups don't contain it, and without its key they [can't be restored](/cli/commands/#vectis-backup-create).

## Next steps

- [CLI Commands](/cli/commands/) -- flags, examples, and exit codes
- [API Overview](/api/) -- the REST API that `vectis serve` provides
- [Architecture Overview](/architecture/overview/) -- how the components fit together
