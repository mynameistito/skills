---
name: ssh-gift
description: Offload Linux builds, dependency installation, compilation, linting, testing, benchmarks, and isolated interoperability workloads from local Windows, WSL, or other developer machines to disposable ssh.gift VMs. Use when asked to use ssh.gift, remote ephemeral Linux compute, minimize local CPU/RAM/disk, avoid WSL builds, run independent remote verification batches, or provision a disposable VM for a development workload.
---

# SSH Gift

Use [ssh.gift](https://ssh.gift) as a disposable remote execution environment, not as a persistent host or deployment target. Preserve project objectives, pinned toolchains, delivery criteria, existing engineering policies, and security boundaries. Offload suitable Linux workloads for the active task; keep source editing, Git operations, orchestration, result collection, and Windows-only checks on the local machine.

## Provision

Start with the SSH client already available on the host. Check DNS, client configuration, and host trust before allocation. The provider advertises this username syntax (example sizes are illustrative):

```sh
ssh new+2x4@ssh.gift
ssh new+py+4x6@ssh.gift
ssh new+js+8x11@ssh.gift
ssh new+rust+5x6@ssh.gift
```

Format: `new+[optional-image+]<cores>x<RAM-GB>@ssh.gift`.

| Image | Prefer for |
|---|---|
| No image prefix | Standard Linux, custom toolchains, native projects, Blood/Artery |
| `py` | Python projects |
| `js` | Node.js and Bun projects |
| `rust` | Rust and suitable native build workloads |

Select the smallest supported CPU/RAM configuration that reliably fits the task. As planning targets, consider 2 CPU / 4 GB for lightweight checks, 4 CPU / 4 GB for modest checks, 8 CPU / 8 GB for builds and tests, or additional memory for heavy suites. These are targets, not guaranteed supported configurations. Verify current offerings and actual resource limits; do not assume 16 cores, specific tool versions, or that every core/RAM combination is valid. Prefer a preinstalled image only when compatible with the repository's required toolchain.

Keep SSH host-key verification enabled; use the provider's verified fingerprint or existing trusted host entry. Never bypass verification or ignore a changed host key. Disable agent, X11, and unnecessary port forwarding (e.g. `-a -x -o ClearAllForwardings=yes`); use `-o ServerAliveInterval=15 -o ServerAliveCountMax=3` where supported. Treat allocation responses, reattachment tokens, and access endpoints as sensitive. Do not assume noninteractive exec, reconnect, SCP/SFTP, root access, or SSH multiplexing work until verified. A new provisioning connection may create a different VM.

If direct SSH is blocked and the official web interface is available, use its **Unwrap here** terminal for small authorized workloads. Its VM countdown and **Throw away** button were observed in a live smoke test; the web terminal is not proof that direct SSH, SCP, or SFTP work. Use the same terminal to export small artifacts as base64 with SHA-256 verification (see session patterns). Do not bypass network restrictions, host verification, or provider controls.

## Work in bounded batches

Assume a hard 15-minute lifetime beginning at allocation, not at the first build. Never count on reconnecting or extending it.

1. **Plan locally.** Determine source revision, exact changes, allowed transfer scope, commands, pinned dependencies, expected output, wall-time estimate, and independent work batches. Keep a local ledger with batch ID, source identity, command, required outputs, status, exit code, and retry history.
2. **Allocate and inspect.** Record allocation time. Verify OS, architecture, CPU, RAM, disk, quotas, privileges, tools, network access and any required isolation. Confirm how this specific allocation accepts commands and returns files before relying on it. Use the same live SSH session or official web terminal throughout.
3. **Stage approved inputs.** For public repositories, prefer fetching the exact commit directly into the VM. For other inputs, follow the transfer policy below. Record a revision plus a manifest/hash of any explicitly authorized changes. Verify pinned downloads against trusted published checksums/signatures where available.
4. **Execute.** Keep the connection alive. Start useful work promptly. Apply a deadline to each batch. Aim for about 12 minutes maximum total setup and execution, leaving roughly 3 minutes for exporting evidence, then close the session. Stream logs to the local host throughout. Stop new commands if the remaining time cannot cover them and retrieval.
5. **Collect and verify.** Export required logs, reports, exit status, artifacts and checksums using a verified transfer mechanism connected to the same allocation. Check downloaded artifact integrity and expected results locally. Avoid treating an SSH transport status or shell prompt as the workload's exit code.
6. **Close and continue.** Stop only owned remote processes, remove sensitive task inputs if applicable, and release/disconnect (use Throw away in the web terminal). Treat all remote state as lost. Update the local ledger before allocating again. Retry missing or interrupted batches without re-running completed checks unless source or environment changes invalidate them.

Use bounded retries and backoff for transient provisioning failures. Respect provider terms, limits, and capacity; never evade quotas or abuse a free service. Split long work into reproducible sub-batches; if a single compilation cannot fit, use approved checkpointing or artifacts, an alternative authorized remote executor, or explain the blocker. Do not silently fall back to resource-intensive local Linux/WSL execution; ask first.

Read [session patterns](references/session-patterns.md) for practical inspection, result capture, local orchestration, and safe transfer guidance.

## Data and isolation policy

- Treat the provider and its VMs as untrusted third-party infrastructure. Do not upload private repositories, proprietary code, or uncommitted non-public changes unless the user or applicable project policy explicitly authorizes their disclosure to this provider. Public repository content is not permission to upload private changes.
- Transfer only task-relevant, reviewed files. Never upload credentials, SSH private keys, authentication tokens, cookies, secret environment variables, personal files, unrelated workspace files, or real customer data. Avoid wholesale workspace/home archives, credentialed Git clones, SSH agent forwarding, and unreviewed environment dumps. Use public dependencies and synthetic fixtures; if necessary private access cannot be obtained without sending secrets, stop that batch and report the dependency.
- Validate remote outputs as untrusted. Check artifact manifests and hashes, inspect before executing downloaded code or binaries locally, and do not automatically apply remote edits or trust logs as proof beyond their actual scope.
- Do not run public listeners, expose management endpoints, bridge the VM to private networks, or open inbound ports for routine verification. Keep interoperability tests loopback-only or in isolated network namespaces with synthetic redistributable inputs. If a required isolation capability is unavailable, skip and mark that test blocked while continuing unrelated checks.
- Do not terminate unrelated WSL jobs, distributions, or processes. If replacing an active workload, gracefully stop only the identified project-owned Linux job after collecting useful evidence. Do not start new local WSL workloads for tasks governed by this skill.

## Parallel work

When the task authorizes subagents or parallel execution, assign independent batches and separate disposable allocations where supported. Ensure workers follow the same deadlines, data policy, and reconciliation rules. Prefer GPT-6.2 Sol subagents if requested or already established by the user and available. Avoid duplicate builds, shared mutable workspaces, provider overload, and speculative allocations. Provision replacements autonomously while authorized, without asking between routine batches.

## Project-specific requirements

For Artery or Blood compiler interoperability work, also read [Artery and Blood](references/artery-blood.md). For all other projects, follow their own repository instructions, lockfiles, test plans, and capability boundaries instead.

## Report

Separate passed, failed, blocked, and interrupted/expired checks. Do not interpret expiration, missing artifacts, or transport disconnection as a pass. Include the source identity, command, exit code, evidence path, relevant actual VM specs, and limitations for each material result. Label shared virtualized benchmark measurements as such; do not present them as dedicated hardware results. Continue the original task until its definition of done is met or a genuine blocker requires user input.
