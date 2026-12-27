# Session patterns

## 1. Verify the allocation before building

Use the provider's currently supported connection mechanism. The following is a starting interactive SSH command, not a guarantee about provisioning protocol:

```sh
ssh -a -x -o ClearAllForwardings=yes -o ServerAliveInterval=15 \
  -o ServerAliveCountMax=3 new+2x4@ssh.gift
```

Do not disable host-key checking. Confirm that a shell is ready, record the allocation time and any provider-supplied expiration indication, and learn whether the same instance supports command execution or file transfer. Never assume reconnecting to `new+...` resumes it.

Inside the confirmed remote VM, inspect:

```sh
uname -a
cat /etc/os-release
id
nproc
free -h
df -h .
for tool in git curl tar sha256sum base64 timeout cc; do
  command -v "$tool" || true
done
```

If relevant and available, inspect cgroup `cpu.max`, `memory.max`, and `pids.max` under the applicable cgroup v2 path. Check compiler/runtime versions and test network namespace creation without creating public listeners. Limit discovery output to task-relevant non-sensitive information.

## 2. Keep input transfer intentional

- Use `git clone` or `git fetch` directly from a **public**, credential-free URL, and check out the exact intended commit (detached HEAD is appropriate for verification). Check submodule revisions and lockfiles if relevant. Do not substitute the default branch for the requested revision.
- If authorized to transfer non-public source, prepare an explicit allowlist of files. Review diff and file manifest, including untracked source needed by the workload; exclude secrets, private keys, .env files, credential-bearing configs, Git metadata, local caches, and unrelated content. A tracked file can still contain sensitive material. Check archive contents before upload and identify the exact snapshot with hashes.
- If the provider confirms same-allocation noninteractive command execution and transfer, use it; otherwise operate through the live shell and use only a verified same-session transfer method for approved data. Do not assume SCP/SFTP or a second SSH connection to the provisioning username will reach the original VM. Avoid arbitrary public paste services or third-party storage for transfer.
- If no safe path exists for required inputs or output artifacts, record the blocked batch rather than pretending the workload ran.

## 3. Capture evidence and exit status

Prefer a supported local terminal/session transcript or structured stdout/stderr capture. On Windows use the available PowerShell/SSH infrastructure; on Linux use a terminal capture mechanism compatible with the provider. Be aware transcripts may contain provisioning/access details: protect them locally and redact shared reports.

Within a verified shell, the following Bash pattern is illustrative. Substitute the actual project command and an appropriate deadline that fits the remaining lifetime:

```bash
set -o pipefail
timeout --kill-after=15s 480s bash -c 'PROJECT_VERIFICATION_COMMAND' 2>&1 | tee batch.log
status=${PIPESTATUS[0]}
printf 'BATCH_EXIT_CODE=%s\n' "$status"
```

Do not reuse the placeholder as a real command. If `timeout` or Bash is unavailable, choose an equivalent supported deadline mechanism. Capture the explicit workload status in the local transcript before expiration. A deadline exit (commonly 124), missing status, or broken connection is not success. Stream progress rather than waiting until the last minute to export everything.

For required output files, create an allowlisted artifact manifest and compute hashes remotely, retrieve through a verified mechanism and compare locally. On the local host, retain the command, commit or snapshot hash, input/toolchain versions, timestamps, VM specs, exit status, and evidence paths. Avoid recording access tokens or secrets in the ledger. A passing exit code without required evidence remains incomplete.

## 4. Resume after an expiration or failure

- Completed batch with verified evidence: retain it for the same source and relevant environment.
- Explicit nonzero exit: diagnose; retry only when a change or transient cause justifies it.
- Missing or partial results: mark interrupted and schedule only the unverified scope.
- Permanent capability or provider failure: mark blocked, report it, and seek an authorized alternative rather than silently starting local Linux builds.
- Source changes invalidate only affected previous results; rerun any required final integration tests.


## 5. Same-session terminal artifact retrieval

When normal file transfer is unavailable, export **small**, reviewed artifacts as text through the same live terminal. Prefer a small smoke test first. For larger files, use an approved transfer mechanism with an integrity manifest or mark retrieval blocked; terminal output is subject to wrapping, truncation, and time limits.

Remote (POSIX shell; uses standard Linux utilities):

```sh
mkdir -p /tmp/ssh-gift-smoke
printf 'ssh.gift smoke test\n' > /tmp/ssh-gift-smoke/result.txt
test -s /tmp/ssh-gift-smoke/result.txt
printf 'BATCH_EXIT_CODE=%s\n' "$?"
sha256sum /tmp/ssh-gift-smoke/result.txt
base64 /tmp/ssh-gift-smoke/result.txt

head -c 48 /dev/urandom > /tmp/ssh-gift-smoke/random.bin
sha256sum /tmp/ssh-gift-smoke/random.bin
base64 /tmp/ssh-gift-smoke/random.bin
sh -c 'exit 7'
printf 'FAILURE_EXIT_CODE=%s\n' "$?"
```

Capture the base64 payload separately from shell echo, prompts and other output, along with the remote SHA-256. Remove only display-induced whitespace; never guess missing characters. Reconstruct into a new local output path:

```sh
printf '%s' "$CAPTURED_BASE64" | base64 -d > ./retrieved.bin
printf '%s  %s\n' "$REMOTE_SHA256" ./retrieved.bin | sha256sum -c
```

PowerShell equivalent (set both variables from the actual observed output):

```powershell
$bytes = [Convert]::FromBase64String($capturedBase64)
[IO.File]::WriteAllBytes((Join-Path (Get-Location) 'retrieved.bin'), $bytes)
if ((Get-FileHash ./retrieved.bin -Algorithm SHA256).Hash -ne $remoteSha256) {
    throw 'Artifact checksum mismatch'
}
```

Use a new local path to avoid overwriting existing files. Fail the retrieval on any decoding or checksum error. Never execute recovered binaries without review. Keep evidence local and close the VM when retrieval is complete.

### Observed smoke test (2026-12-27)

- Official [ssh.gift](https://ssh.gift) web interface: selected Linux, 2 cores, 4 GB, then **Unwrap here**; obtained a root shell and a 15-minute countdown.
- VM reported Linux 6.12.96+deb13-amd64, x86_64, 2 CPUs, 3.8 GiB total RAM and 2.9 GiB root filesystem. The plain image had `sha256sum` and `base64`; `cc` was not found.
- Ran the preceding text and 48-byte random binary artifact commands; captured exit codes 0 and 7 as expected. Decoded both artifacts locally and independently verified both SHA-256 checksums.
- Clicked **Throw away**; the service confirmed “All gone. Pick another.”
- Direct SSH was **not** verified: the test host could not resolve ssh.gift and its SSH client failed to load a system configuration file due to ownership/permissions. Noninteractive SSH execution, SCP/SFTP, toolchain compilation, reattachment and natural expiry remain untested. Repeat a minimal smoke test using the intended transport before depending on it.
