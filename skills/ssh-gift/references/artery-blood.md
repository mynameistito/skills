# Artery and Blood

Apply this overlay only when working on Artery or its Blood compiler workflows. The upstream repository instructions and current definition of done remain authoritative.

- Prefer the plain Linux image unless another image provides a real, verified advantage.
- Read the repository's pinned Blood compiler version, matching standard store, verified dependencies, checksums, and build instructions. Do not upgrade or substitute toolchain components merely for convenience. Verify downloaded toolchain checksums against trusted expected values.
- Test the exact source revision and relevant authorized local changes. If private or unpublished material cannot safely be sent to ssh.gift, explicitly report the blocked remote verification and obtain authorization or use an approved alternative.
- Keep application and test implementation entirely in Blood; preserve architecture, security, and capability boundaries.
- Serialize compiler invocations within each workspace. Use separate allocations for independent tasks where permissible. Coordinate batch ownership to avoid redundant builds.
- Use loopback-only network namespaces for interoperability verification, synthetic redistributable data, and no public listeners, management endpoints, or test trackers. If required isolation cannot be established, mark the affected check blocked and continue unaffected tasks. Do not weaken security requirements to make tests pass.
- For benchmarks record actual CPU, RAM, architecture, OS/kernel, toolchain, limits, workload, command, parameters, and measurement method; label results as shared virtualized performance. Do not conflate them with dedicated hardware or uncontrolled cross-host comparisons.
- Gracefully stop only identified Artery-owned WSL workloads after collecting their useful results. Do not touch unrelated WSL processes or distributions. Keep source editing, local Git operations, orchestration and Windows-specific checks local.
- Continue implementation and verification until the original definition of done is met; provisioning a VM alone is never completion.
