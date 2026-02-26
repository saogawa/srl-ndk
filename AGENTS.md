# AGENTS.md

## Cursor Cloud specific instructions

This repository (SR-Linux NDK Use Cases) is currently an empty scaffold containing only a `README.md` with license information. There are no application services, dependencies, build systems, linting configs, or automated tests.

### Key facts

- **No runtime dependencies**: No `package.json`, `go.mod`, `requirements.txt`, `Cargo.toml`, or similar manifest exists.
- **No services to start**: There are no applications, servers, or containers to run.
- **No tests or linting**: No test frameworks or linting tools are configured.
- **Expected future stack**: The README describes SR-Linux NDK use cases. When code is added, it will likely use **Go** or **Python** for SR-Linux agents, and may require **Containerlab** and **Docker** for lab topologies with SR-Linux container images.

### When code is added

Re-evaluate this file once actual application code, dependency manifests, or build configs are introduced. At that point, update the update script (via `SetupVmEnvironment`) and expand these instructions with build/test/run commands.
