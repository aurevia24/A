# Resource Diagnosis

- Host memory: 7.8 GiB visible
- Container/cgroup limit: 5,271,683,072 bytes
- Swap: none
- Visible CPUs: 2
- Cgroup usage was near 5.0 GiB before build attempts

Actual limiting resource: cgroup memory plus VS Code/shared-process memory pressure.

No Next.js worker-count change was needed because `experimental.cpus: 1` was already configured. The safe source correction was to reduce package-script Node heaps from 2048 MB to 1536 MB.
