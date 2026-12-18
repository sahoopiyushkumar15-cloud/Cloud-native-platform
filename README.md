# Scalable ROS — Cloud-Native Robotics Development Platform

A browser-based **ROS 2 Humble & Gazebo Fortress** development platform designed for cloud-native student workspaces (File Explorer, Code Editor, Terminal, and GUI Simulation / RViz2 Remote Desktop).

---

## Current Repository Status

| Area | Path / Branch | Current Status |
|---|---|---|
| **Frontend UI** | [src/](src/) (`main`) | React + Vite prototype shell ([Sidebar](src/components/Sidebar.jsx), [WorkspaceHeader](src/components/WorkspaceHeader.jsx), [FileExplorer](src/components/FileExplorer.jsx), local-state [Terminal](src/components/Terminal.jsx)); [App.jsx](src/App.jsx) renders placeholder panels for `CodeEditor.jsx` and `RemoteDesktop.jsx` awaiting implementation/integration. |
| **Docker, Linux & ROS** | [docker/](docker/) (`main`) | Complete & locally verified (`11/11` acceptance checks): hardened ROS 2 Humble dev container, optional Gazebo Fortress + RViz2 + noVNC (`--profile gui`), `ROS_DOMAIN_ID` multi-tenant isolation tests, and unified acceptance runner. |
| **Architecture & Contracts** | [docs/architecture/](docs/architecture/) (`main`) | Subsystem ADRs, `[PROPOSED]` Backend execution contract, validation-only Kubernetes manifests, and teammate handoff checklist. |
| **CI Checks** | [.github/workflows/ci.yml](.github/workflows/ci.yml) | Validates Vite production build, Docker Compose configs, shell/PowerShell syntax, Kustomize manifests, and hardened `ros2-dev` smoke tests. |
| **Backend Control Plane** | Branch `raghava_branch` *(not yet merged to `main`)* | NestJS + PostgreSQL/Prisma JWT auth and owner-scoped workspace lifecycle state APIs; container orchestration, file APIs, and WebSocket proxies pending. |
| **Kubernetes / AWS EKS** | [docs/architecture/k8s-validation/](docs/architecture/k8s-validation/) | Validation-only Pod examples present; production EKS deployment manifests pending infra team implementation. |

---

## Repository Structure

```text
.
├── .github/workflows/
│   └── ci.yml                              # GitHub Actions validation workflow
├── docker/
│   ├── .env.example                        # Local environment variable template
│   ├── docker-compose.yml                  # Hardened ros-workspace & --profile gui services
│   ├── ros-dev/                            # Headless Ubuntu 22.04 + ROS 2 Humble image
│   ├── ros-gui/                            # Optional Gazebo Fortress, RViz2 & noVNC layer
│   └── scripts/
│       └── run-acceptance-tests.ps1        # Unified 11-check Windows PowerShell test suite
├── docs/architecture/
│   ├── backend-execution-contract.md       # [PROPOSED] ROS_DOMAIN_ID & Backend exec contract
│   ├── docker-ros-subsystem.md             # Subsystem architecture, ADRs & K8s mapping
│   ├── k8s-validation/                     # Validation-only Pod & Kustomize examples
│   └── teammate-handoff-checklist.md       # Cross-team sign-off & integration checklist
├── src/                                    # Vite + React frontend prototype
└── IMPLEMENTATION.md                       # UI prototype guide & future integration plan
```

---

## Quick Start

### 1. Frontend UI Prototype

Requires Node.js and npm:

```bash
npm install
npm run dev
```

Build the production bundle:

```bash
npm run build
```

---

### 2. Docker & ROS 2 Development Environment (Windows PowerShell)

Requires Docker Desktop (WSL2 backend on Windows):

```powershell
# Optional: create a local .env file and customize VNC_PASSWORD before running --profile gui
Copy-Item .\docker\.env.example .\docker\.env

# Start headless ROS 2 Humble workspace (Milestone 1)
docker compose -f .\docker\docker-compose.yml up -d
docker exec scalable-ros-ws /usr/local/bin/verify-ros-env.sh

# Optional: build and start Gazebo Fortress + RViz2 + localhost noVNC GUI (Milestone 2)
docker compose -f .\docker\docker-compose.yml --profile gui up -d --build ros-gui
docker exec scalable-ros-gui /usr/local/bin/verify-ros-gui.sh

# Run end-to-end ROS 2 <-> Gazebo /clock bridge & colcon/rosdep check (M3-A)
docker exec scalable-ros-gui /usr/local/bin/verify-ros-gz-bridge.sh

# Run the unified acceptance suite (requires both services running)
powershell -ExecutionPolicy Bypass -File .\docker\scripts\run-acceptance-tests.ps1
```

When `--profile gui` is running, open noVNC locally in your browser (bound only to loopback `127.0.0.1`):

```text
http://127.0.0.1:6080/vnc.html
```

Inside the headless or GUI container (running as non-root `ros`, UID/GID `1000`):

```powershell
docker exec -it scalable-ros-ws bash
```

---

## Documentation & Next Integration Steps

- **Platform UI Spec & Roadmap:** [IMPLEMENTATION.md](IMPLEMENTATION.md)
- **Docker / Linux / ROS Runbook & ADRs:** [docs/architecture/docker-ros-subsystem.md](docs/architecture/docker-ros-subsystem.md)
- **Multi-Tenant `ROS_DOMAIN_ID` & Backend Contract:** [docs/architecture/backend-execution-contract.md](docs/architecture/backend-execution-contract.md)
- **Kubernetes Compatibility Examples:** [docs/architecture/k8s-validation/kustomization.yaml](docs/architecture/k8s-validation/kustomization.yaml) *(validation-only)*
- **Cross-Team Handoff Checklist:** [docs/architecture/teammate-handoff-checklist.md](docs/architecture/teammate-handoff-checklist.md)
