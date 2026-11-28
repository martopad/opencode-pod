# opencode-pod

Run [opencode](https://opencode.ai) v2 in a rootless podman container that only sees your workspace.

opencode v2 does not sandbox the agent: its permissions are a UX feature, and its shell tool runs in opencode's own
background service. For benchmarks and unattended runs that means a stray command can touch anything your user can.
`opencode-pod` runs the whole of opencode (client and service) inside a container instead.

## What the sandbox sees

| | |
|---|---|
| **Workspace** | The git top level of the current directory (or the directory itself), read-write, at its host path |
| **System** | The image's userland, read-only |
| **`$HOME`** | The sandbox's own persistent home (`~/.local/share/opencode-pod/home`): sessions, plugin storage, caches. Never your real home |
| **opencode** | Your install and `~/.config/opencode`, read-only (without `service.json`), plus `~/.gitconfig` |
| **Not visible** | Host sessions, `auth.json`, keys |
| **Privileges** | No capabilities, no new privileges, a read-only root filesystem, `--pids-limit` 4096 |
| **Network** | Its own namespace (pasta): the internet and LAN are reachable, your host's loopback is not, except the forwarded ports (default `8000`, a local model provider) |

## Install

```sh
podman build -t localhost/opencode-sandbox:1 -f Containerfile .
install -m 0755 opencode-pod ~/.local/bin/opencode-pod
```

Needs podman with `pasta` (passt), and opencode installed where `OPENCODE_POD_NODE` points (default
`~/.local/lib64/node_modules`, i.e. `@opencode/cli/bin/opencode.exe` under it). opencode itself is not in the image, so
host upgrades apply without a rebuild.

## Use

```sh
opencode-pod                      # the TUI, sandboxed, in the current repo
opencode-pod run "task"           # an unattended run
opencode-pod --shell -c 'ls'      # a bash in the same sandbox, to look around
```

## Options (environment)

| Variable | Meaning |
|---|---|
| `OPENCODE_POD_PORTS` | Host loopback ports to forward, comma separated (default `8000`) |
| `OPENCODE_POD_NET=none` | No network at all (only useful with `--shell`; opencode needs the network to reach its model) |
| `OPENCODE_POD_IMAGE` | Image (default `localhost/opencode-sandbox:1`) |
| `OPENCODE_POD_NODE` | Where opencode is installed (default `~/.local/lib64/node_modules`) |
| `OPENCODE_POD_STATE` | The sandbox home's parent directory: use a fresh one per run for benchmarks |
| `OPENCODE_POD_MOUNT_AS` | The workspace appears at this path instead of its host path |
| `OPENCODE_POD_NAME` | Container name, e.g. to `podman rm -f` it after a timeout |
| `OPENCODE_POD_RULES` | A directory whose `AGENTS.md` and `tool-use-rules.md` replace the real ones (rule experiments; both files must exist, empty is allowed) |
| `OPENCODE_POD_SKIP` | Comma separated entries of `~/.config/opencode` not to mount, e.g. `plugins,quirk-guard.json` |
| `OPENCODE_CONFIG_CONTENT` | Passed through to opencode |

A leading `opencode` argument is dropped, so `opencode-pod opencode run ...` works as a prefix.

**Cleaning up.** Sandbox homes contain files owned by podman sub-UIDs: delete them with `podman unshare rm -rf <dir>`.
