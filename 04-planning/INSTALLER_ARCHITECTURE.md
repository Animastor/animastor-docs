# Animastor Installer — Architecture

> **Version:** 1.0.0 (canonical — code audit, not design draft)
> **Status:** Current architecture as of HEAD (2026-08-30); install UX
> updated 2026-10-30 — see §7.1 (installer `0.2.0`, bootstrap `1.2.0`,
> worker bundle `2.2.0`); boot gate — §7.4 (installer `0.2.3`, 2026-10-31);
> `animastor boot` + custom-node deps of the running ComfyUI — §7.5 (installer `0.2.4`, 2026-10-31);
> tools before ✗, strict CLI, persistent node deps, platform ComfyUI restart — §7.6 (installer `0.2.5`, 2026-11-02);
> `doctor` does not restart a healthy or busy worker — §7.2, §7.3, §7.9 (installer `0.2.8`, 2026-11-04)
> **Installer version:** 0.2.14 (`animastor-backend: packages/animastor-installer/package.json`)
>
> This document describes the **actually implemented** architecture of Animastor
> Installer based on a full code audit, tests, and git history.
> It is NOT a user manual and does NOT design a new architecture.

---

## Table of Contents

1. [Purpose and Scope](#1-purpose-and-scope)
2. [Architectural Position](#2-architectural-position)
3. [Design Principles and Invariants](#3-design-principles-and-invariants)
4. [System Context](#4-system-context)
5. [Components](#5-components)
6. [Installation Lifecycle](#6-installation-lifecycle)
7. [Bootstrap Architecture](#7-bootstrap-architecture)
8. [Installer Engine](#8-installer-engine)
9. [Profiles and Manifests](#9-profiles-and-manifests)
10. [Installation Modes](#10-installation-modes)
11. [Runtime and Process Management](#11-runtime-and-process-management)
12. [Dependency Management](#12-dependency-management)
13. [ComfyUI Integration](#13-comfyui-integration)
14. [Custom Nodes](#14-custom-nodes)
15. [Models and Artifacts](#15-models-and-artifacts)
16. [Worker Installation and Configuration](#16-worker-installation-and-configuration)
17. [State, Idempotence and Self-Repair](#17-state-idempotence-and-self-repair)
18. [Verification and Health Model](#18-verification-and-health-model)
19. [Management Tools](#19-management-tools)
20. [GPU Hub Integration](#20-gpu-hub-integration)
21. [Security and Trust Boundaries](#21-security-and-trust-boundaries)
22. [Error Handling and Recovery](#22-error-handling-and-recovery)
23. [Testing Architecture](#23-testing-architecture)
24. [Architectural Invariants](#24-architectural-invariants)
25. [Current Limitations and Known Gaps](#25-current-limitations-and-known-gaps)
26. [Future Evolution Boundaries](#26-future-evolution-boundaries)
27. [Appendix: Important Files and Modules](#27-appendix-important-files-and-modules)

---

## 1. Purpose and Scope

Animastor Installer is a **declarative, idempotent installation system** that
turns a bare Linux GPU machine into a working Animastor Private Worker for a
specific Generation Profile (audio/image/video). One command → ComfyUI + Python
runtime + custom nodes + models + worker + .env → online worker.

**Scope:**
- Linux GPU servers (Ubuntu-based) only; Windows/macOS/Docker are planned
- One profile = one installation (multi-profile not yet implemented)
- Does NOT change runtime/orchestration/dispatch logic of the backend or GPU Hub
- Does NOT manage NVIDIA driver installation
- Does NOT install CUDA toolkit (checks presence, never installs)

**Non-scope:**
- User manual (see README and setup pages)
- GPU Hub provisioning for cloud providers (see `RunPod_Integration_GPU_Hub.md`)
- Backend/orchestration changes

**Source:** `backend/src/installer/` (12 modules + `engine/` subpackage with 12 modules)

---

## 2. Architectural Position

```
┌─────────────────────────────────────────────────────────────────┐
│                        Animastor Platform                        │
│  ┌──────────┐  ┌────────────┐  ┌──────────────────────────────┐ │
│  │ Frontend │  │  Backend   │  │         GPU Hub              │ │
│  │ (Web/    │→ │  (Routes,  │→ │  (Task dispatch, artifact    │ │
│  │  Android)│  │  Services) │  │   serving, worker registry)  │ │
│  └──────────┘  └────────────┘  └──────────┬───────────────────┘ │
│                                           │                     │
│                                           │  GET /installer     │
│                                           │  GET /worker-bundle │
│                                           │  GET /workflow/:id  │
│                                           ▼                     │
│                                ┌──────────────────────────┐     │
│                                │    GPU Machine            │     │
│                                │  ┌────────────────────┐  │     │
│                                │  │ Bootstrap Script    │  │     │
│                                │  │ (bash, from hub)    │  │     │
│                                │  └────────┬───────────┘  │     │
│                                │           ▼               │     │
│                                │  ┌────────────────────┐  │     │
│                                │  │ Installer CLI      │  │     │
│                                │  │ (cli.js)           │  │     │
│                                │  └────────┬───────────┘  │     │
│                                │           ▼               │     │
│                                │  ┌────────────────────┐  │     │
│                                │  │ Installer Engine    │  │     │
│                                │  │ (engine/)          │  │     │
│                                │  └────────┬───────────┘  │     │
│                                │           ▼               │     │
│                                │  ComfyUI + Worker + .env  │     │
│                                └──────────────────────────┘     │
└─────────────────────────────────────────────────────────────────┘
```

The installer sits **outside** the backend process. It runs independently on the
GPU machine. The backend's role is limited to:
- Serving manifests and instructions via the Setup Contract API
- Creating workers and issuing Worker Keys
- The GPU Hub serves bootstrap scripts and artifact bundles

**Source:** `backend/src/installer/cli.js` (entry point), `gpu-hub/gpu-hub.js` (artifact serving)

---

## 3. Design Principles and Invariants

### Core Principles

| Principle | Implementation |
|-----------|---------------|
| **Idempotent** | Every step is a pure function of (manifest, disk state) → action. Re-run after success = no-op with report. `backend/src/installer/engine/engine.js` |
| **Forward-only** | No full undo. State file tracks what was done; re-run continues from where it stopped. `backend/src/installer/engine/state.js` |
| **Disk is truth** | State file is an optimization; the engine re-checks disk before doing anything. `state.js: loadState()` |
| **No invented URLs** | Every download source comes from the manifest. Unknown sources → explicit BLOCKED. `backend/src/installer/download-planner.js` |
| **Safety by default** | Never delete, downgrade, or replace without explicit user confirmation. `backend/src/installer/safety-rules.js` |
| **Secrets never leak** | Worker Key enters via hidden input, registered for log redaction immediately, never in plan/state/reports/argv/logs. `safety-rules.js: SECRET_NAMES` |
| **Manifests are canonical** | Versions, checksums, and dependency definitions live in `backend/ai/install-manifests/`. No manual duplication. |
| **Workflows are optional** | Profile workflows are editable demo/test artifacts. Their absence never fails the installation verdict. `verification-report.js` |

### Architectural Invariants (extracted from code and tests)

These are rules whose violation would break the system. Source indicated.

| # | Invariant | Source |
|---|-----------|--------|
| 1 | Installer is idempotent: re-run never spawns duplicate ComfyUI/worker processes | `engine/comfyui.js: findManagedComfyUIPids()`, `engine/worker.js: findRunningWorkerPid()` |
| 2 | Foreign ComfyUI is never automatically connected to a worker | `engine/comfyui.js: findManagedComfyUIPids()` — CWD-verified via `/proc/<pid>/cwd` |
| 3 | Worker Key never appears in plan, state, reports, logs, or argv | `safety-rules.js: SECRET_NAMES`, `setup-contract.js: worker_key_policy` |
| 4 | Artifact integrity is always verified (SHA-256 when available, size otherwise) | `engine/downloader.js: verifyFile()` |
| 5 | Versions/manifests remain canonical; no manual version duplication | `setup-contract.js: getInstallerVersion()` reads from `package.json` only |
| 6 | Optional workflows never affect installation verdict | `verification-report.js: buildVerificationReport()` — workflows are `[INFO]` only |
| 7 | Self-repair is possible without manual intervention where architected | `engine/engine.js: retryDeps` (broken node deps auto-repaired on re-run) |
| 8 | Root/user ownership boundaries are enforced | `engine/prereq.js: checkOwnership()` — blocks sudo against user-owned paths |
| 9 | Managed runtime is tied to specific installation root | `engine/comfyui.js: findManagedComfyUIPids()` — CWD match required |
| 10 | Never auto-delete user models, custom nodes, or workflows | `safety-rules.js: NEVER_AUTOMATIC` — all deletion ops are `forbidden: true` |
| 11 | Never overwrite an existing valid Worker Key in .env | `safety-rules.js: NEVER_AUTOMATIC[overwrite_env_token]`, `engine/worker.js: configureEnv()` |
| 12 | .env file always has chmod 600 | `engine/worker.js: configureEnv()` — `io.fs.chmodSync(envPath, 0o600)` |
| 13 | State file is scrubbed of secrets before persistence | `engine/state.js: scrubSecrets()` |
| 14 | Dry-run performs zero mutations | `engine/io.js: createDryRunIo()` — every write/exec throws |
| 15 | ComfyUI always listens on 127.0.0.1 only | `engine/comfyui.js: startComfyUI()` — `--listen 127.0.0.1` |
| 16 | CPU mode is explicit, never silent | `engine/engine.js: CPU_MODE_WARNING` — logged when no GPU detected |

---

## 4. System Context

### Data Flow

```
[offline, in repository]
  Production workflows ──scan──► dependency table (research, human)
                                        │
  Profiles ────────────────────────────►│
                                        ▼
                          Canonical Install Manifest (vX.Y.Z)
                                        │
                                        ▼
[on GPU machine, via hub]
  Bootstrap script ──download──► Installer bundle ──verify──► Real installer
                                        │
                                        ▼
                          Environment Probe → Resolver → Plan → Engine → Verify
                                        │
                                        ▼
                                ComfyUI + Models + Nodes + Worker → ONLINE
```

### Communication Boundaries

| Boundary | Protocol | Direction | Security |
|----------|----------|-----------|----------|
| Backend → Hub | HTTP POST `/task`, `/task/result`, `/task/error` | Backend → Hub | `x-api-key` header (FAIL CLOSED) |
| Worker → Hub | HTTP GET `/task/next`, POST `/beacon` | Worker → Hub | `Authorization: Bearer wrk.*` (FAIL CLOSED) |
| Hub → Backend | HTTP POST `/gpu/task/result`, `/gpu/task/error` | Hub → Backend | `x-api-key` header |
| Frontend → Backend | HTTP GET `/api/v1/private-worker/setup/*` | Frontend → Backend | Session auth |
| Installer → Hub | HTTP GET `/installer/bundle`, `/installer/sha256`, `/worker-bundle/sha256` | Installer → Hub | Public (no secrets in bundles) |
| Installer → Hub | HTTP POST `{api}/worker/verify` | Installer → Hub | Worker Key in header |

---

## 5. Components

### 5.1 Core Modules (`backend/src/installer/`)

| Module | Responsibility | Key Functions |
|--------|---------------|---------------|
| `index.js` | Barrel export of all installer modules | — |
| `install-manifest.js` | Load + validate canonical install manifests | `loadManifest()`, `validateManifest()`, `loadAllManifests()` |
| `compatibility-resolver.js` | Pure resolution: required ∪ installed → missing/incompatible/etc | `resolveInstallation()` |
| `install-plan.js` | Build interactive installation flow from resolver report | `buildInstallPlan()`, `renderPlanText()` |
| `download-planner.js` | Pure download spec planning (no network) | `planModelDownload()`, `estimateMissingBytes()` |
| `workflow-artifacts.js` | Baseline workflow planning (pure, editable-baseline policy) | `planWorkflowDownloads()`, `summarizeWorkflowState()` |
| `safety-rules.js` | Declarative safety model + secret redaction | `confirmationGate()`, `assertSafeReport()`, `redactSecrets()` |
| `verification-report.js` | Post-install verification verdict | `buildVerificationReport()` |
| `setup-contract.js` | UI-safe projection for frontend consumption | `listSetupProfiles()`, `getInstallationMethods()`, `buildInstructions()`, `probeHubArtifacts()` |
| `management.js` | Runtime management (status/monitor/reboot) + tool installation | `collectStatus()`, `restartWorker()`, `restartComfyUI()`, `installManagementTools()` |
| `cli.js` | CLI entry point: detect/plan/install/verify/resume/uninstall | `runInstallation()` dispatch |
| `uninstaller.js` | Ownership-aware removal of installer-created components | `uninstall()` |
| `package.json` | Canonical installer version (`1.3.0`) | `version` field |

### 5.2 Engine (`backend/src/installer/engine/`)

| Module | Responsibility | Key Functions |
|--------|---------------|---------------|
| `engine.js` | Orchestrator: probe → resolve → plan → execute → verify | `runInstallation()`, `createInterruptGuard()` |
| `probe.js` | Environment detection (GPU, ComfyUI, Python, Torch, Node.js, nodes, models, workflows, worker) | `probeEnvironment()`, `probeNvidiaGpu()`, `probeComfyui()`, `probeWorker()` |
| `comfyui.js` | ComfyUI install/update/adopt/start/restart + Python runtime + torch pin | `installComfyUI()`, `adoptComfyUI()`, `preparePythonRuntime()`, `restartManagedComfyUI()`, `syncComfyUIRequirements()` |
| `nodes.js` | Custom node installation (git clone + pip requirements) | `installCustomNodes()`, `installCustomNode()` |
| `downloader.js` | Model download with retry/resume/verify + ModelScope adapter | `downloadArtifact()`, `downloadModelScopeRepo()`, `verifyFile()` |
| `worker.js` | Worker bundle deploy, .env config, start/stop/restart, hub verification | `installWorkerBundle()`, `configureEnv()`, `startWorker()`, `stopManagedWorker()`, `restartManagedWorker()` |
| `workflows.js` | Baseline workflow installation (repo path or hub endpoint) | `installWorkflows()`, `readCanonicalContent()` |
| `state.js` | Install state persistence (JSON, atomic writes, secret scrubbing) | `emptyState()`, `loadState()`, `saveState()`, `setArtifact()` |
| `io.js` | IO abstraction (real / memory-fs for tests / dry-run guard) | `createRealIo()`, `createMemoryFs()`, `createDryRunIo()` |
| `prereq.js` | Host prerequisite checks (venv, build tools, ownership) + apt install on consent | `checkPythonPrerequisites()`, `checkBuildPrerequisites()`, `checkOwnership()`, `canElevate()`, `installHostPackages()`, `resolveHostPrerequisite()` |
| `progress.js` | Download progress reporting (TTY-aware) | `createProgressReporter()` |
| `term.js` | Terminal renderer with busy spinner | `createTermRenderer()` |
| `logger.js` | Logging with secret redaction | `createLogger()` |

---

## 6. Installation Lifecycle

The installation proceeds through these phases. Each phase is a step in the
install plan (`install-plan.js: FLOW_STEPS`).

```
┌─────────────────────────────────────────────────────────────────┐
│                     Installation Lifecycle                       │
│                                                                 │
│  Phase 0: Preflight                                             │
│    ├─ OS/arch check                                             │
│    ├─ GPU detection (nvidia-smi)                                │
│    ├─ Disk space check                                          │
│    └─ Ownership guard (UID check)                               │
│                                                                 │
│  Phase 1: Environment Detection                                 │
│    ├─ probe.probeEnvironment()                                  │
│    ├─ ComfyUI presence + version                                │
│    ├─ Python/Torch/CUDA/Node.js versions                        │
│    ├─ Custom nodes scan                                         │
│    ├─ Models scan                                               │
│    └─ Worker bundle + .env status                               │
│                                                                 │
│  Phase 2: Resolution                                            │
│    ├─ resolver.resolveInstallation()                            │
│    ├─ Mode: managed | existing | shared                         │
│    └─ Per-entry: installed/missing/incompatible/unknown         │
│                                                                 │
│  Phase 3: Planning                                              │
│    ├─ plan.buildInstallPlan()                                   │
│    ├─ 12-step interactive flow                                  │
│    └─ User confirmation gates                                   │
│                                                                 │
│  Phase 4: Execution (engine.runInstallation())                  │
│    ├─ 4.0 Host gates (ownership, Python prereqs)               │
│    ├─ 4.1 ComfyUI install/update/adopt                         │
│    ├─ 4.2 Python runtime (venv + torch pin)                    │
│    ├─ 4.3 Custom nodes (git clone + pip)                        │
│    ├─ 4.4 Models (download + verify)                            │
│    ├─ 4.5 Baseline workflows                                    │
│    ├─ 4.6 Worker bundle deploy                                  │
│    ├─ 4.7 Worker Key + .env configuration                       │
│    ├─ 4.8 Worker start                                          │
│    └─ 4.9 Verification                                          │
│                                                                 │
│  Phase 5: Verification                                          │
│    ├─ Worker process alive                                      │
│    ├─ Worker registration (hub verify endpoint)                 │
│    ├─ ComfyUI /system_stats reachable                           │
│    └─ Verification report (PASS/WARN/FAIL)                      │
└─────────────────────────────────────────────────────────────────┘
```

**Source:** `backend/src/installer/engine/engine.js: runInstallation()` (lines 1-897+)

### Lifecycle Mermaid Diagram

```mermaid
flowchart TD
    A[Bootstrap Script] -->|download + verify| B[Installer Bundle]
    B -->|unpack + run| C[CLI: cli.js install]
    C --> D[Probe Environment]
    D --> E[Resolve Dependencies]
    E --> F[Build Install Plan]
    F --> G{User Confirmation}
    G -->|approved| H[Execute Installation]
    G -->|awaiting| I[Interactive Prompts]
    I --> G
    H --> H1[ComfyUI Install/Adopt]
    H1 --> H2[Python Runtime + Torch]
    H2 --> H3[Custom Nodes]
    H3 --> H4[Model Downloads]
    H4 --> H5[Workflow Installation]
    H5 --> H6[Worker Bundle + .env]
    H6 --> H7[Worker Start]
    H7 --> J[Verification]
    J -->|PASS| K[✅ ONLINE Worker]
    J -->|WARN| L[⚠️ Complete with Warnings]
    J -->|FAIL| M[❌ Incomplete — Remediation]
    M -->|re-run| C
```

---

## 7. Bootstrap Architecture

### Bootstrap Script (`gpu-hub/bootstrap.js`)

The hub serves a small, auditable bash script at `GET /gpu/installer`. The user
runs it on the GPU machine.

**Run (one command, URL in quotes):**

```
curl -fsSL "https://animastor.org/gpu/installer?profile=<id>&mode=<m>&platform=linux" | bash
curl -fsSL "<same URL>" | bash -s -- --mode managed      # override embedded values
```

The URL must be quoted: unquoted, the shell treats every `&` as "run in
background" and `mode`/`platform` are lost (E2E 2026-10-30).

**Execution flow (bootstrap 1.2.0):**

1. The whole script is one `main()` called on the last line — with `curl | bash`
   bash parses everything before running anything.
2. Resolve `HUB_URL` / `PROFILE` / `MODE` (embedded at download time; env and
   CLI flags override — user flags come last).
3. Terminal check: stdin TTY, else `/dev/tty`; neither and no `--yes` → clear
   error, **exit 3**, before any download.
4. Check prerequisites: `curl`/`wget`, `tar`, `sha256sum`, `Node.js >= 20`
   (`node`, `node20`, `node22`, else the pinned runtime is provisioned).
5. Download installer bundle from `{HUB_URL}/installer/bundle`, verify SHA-256
   against `{HUB_URL}/installer/sha256`, unpack into a temp dir (wiped on exit).
6. Run the installer with stdin = `/dev/tty` (never the pipe):
   `node cli.js install --profile <p> --hub-url <HUB_URL> [--mode <m>] <user args>`.
   An empty mode is NOT passed — the installer decides (§10).
7. Banner versions are exported (non-secret): `ANIMASTOR_BOOTSTRAP_VERSION`,
   `ANIMASTOR_HUB_VERSION`, `ANIMASTOR_WORKER_BUNDLE_VERSION`.
8. The installer ends with its RESULT block (§7.1); the bootstrap adds nothing
   (no "scroll up" epilogue) and exits with the installer's code.

**Security model:**
- NO credential in the script, download URL, argv, env, or output
- Credential-bearing env names (`ANIMASTOR_WORKER_TOKEN`, etc.) are actively **rejected** (fail closed)
- Bundle checksum is verified before anything is executed
- Everything unpacked into temp dir wiped on exit

**Source:** `gpu-hub/bootstrap.js: buildBootstrapScript()`, `gpu-hub/gpu-hub.js: GET /installer`

### 7.1 One-command install and installer UX (2026-10-30)

Rules introduced after the E2E run of 2026-10-30 (V100; ComfyUI and Qwen3-TTS
models already present; mode lost to the unquoted `&`, models offered for
re-download, worker deployed but never started, "scroll up" with nothing above).

**Web / Setup Contract.** The Linux install step is ONE command
`curl -fsSL "<url>" | bash` (step id `run-bootstrap`; no `download-bootstrap`
step). Setup Contract: `bootstrapOneLiner()` (installer `setup-contract.js`)
since installer `0.2.0`; backend `0.2.4` is the version shipped today. Clients
render `steps` verbatim: `@animastor/web-workers` `0.2.0` and Android dropped
the temporary `normalizeInstallSteps()` merge of the legacy two-step contract
— it is a no-op against `0.2.4` and was removed together with the backend bump
(`@animastor/installer` `0.2.4`, published from backend main). The quoted
one-liner is also one-tap copyable, the Worker Key is masked with a
Show/Hide toggle, and the install step names the worker + type + the status
the backend derives from the hub (web and Android alike).

**Prompts.** Every question and the hidden Worker Key are read from the
controlling terminal (`engine/tty.js`): one raw-mode line editor, no
readline; each question is printed once (the plan text no longer repeats the
questions/lists); CR/LF/CRLF end a line, type-ahead is kept for the next
question; pasted keys are processed per character and never echoed. No
terminal → `NoTerminalError`, exit 3.

**Mode.** `--mode` wins; otherwise a found ComfyUI means `existing` (never a
silent `managed`). ComfyUI root: `--root` → `~/ComfyUI` with `main.py` → root
(cwd) of the user's running `main.py` process → `~/ComfyUI`. In existing mode
the running process' `--port` / `--baseurl` are used.

**Model detection** (`engine/probe.js`, `compatibility-resolver.js`):
- folders from `<root>/extra_model_paths.yaml` are scanned and reported under
  the canonical path (`models/<folder>/…`) with their real `location`;
  downloads of missing pieces go there, never into a second copy
  (ComfyUI-Qwen3-TTS loads from `folder_paths.get_folder_paths("TTS")[0]`);
- repository metadata (`.gitattributes`, `README.md`, `configuration.json`,
  `LICENSE`, at any depth; plus manifest `optional_files`) never makes a model
  incomplete;
- `incomplete` always names the missing files or the interrupted `.part`;
  only the missing files are downloaded (present files are not re-hashed);
- the plan shows only what is really missing, with the size of exactly those
  files (ModelScope listing; "size unknown" when the listing fails).

**Auto-fix — one question.** For an existing worker installation the
installer lists what it will fix and asks once (`--yes` = fix, `--no-fix` =
keep): worker bundle version (update from the bundled/hub bundle, `.env`
kept), declared bundle dependencies (`npm ci` with the npm next to
`NODE_BIN`; the canonical bundle declares none — there is nothing to
install), `.env` wiring that differs: `WORKER_TYPE` (from the profile),
`NODE_BIN` (Node >= 20, the installer's own binary), `COMFY_URL` +
`NOTEBOOK_PATH` (probe), `COMFY_PORT`, `HUB_URL` (only when given via
`--hub-url`, which the bootstrap always passes). Missing keys are always added.
The Worker Key is never part of the list (`animastor doctor --new-key`).

**ComfyUI URL probe.** `GET /system_stats` on `http://127.0.0.1:<port>`
first; the reverse-proxy prefix (`.env NOTEBOOK_PATH`, `--baseurl`) only when
the plain URL does not answer. Written as `COMFY_URL` (worker >= 2.2.0 uses
it) and `NOTEBOOK_PATH` (empty when not needed — older workers build the URL
from `COMFY_PORT` + `NOTEBOOK_PATH`).

**Worker start and readiness.** The worker is started in every mode
(`--no-start-worker` opts out) with `NODE_BIN`, log
`<base>/logs/worker.log`, start marker `<base>/logs/worker.pid`; worker keys
are stripped from the spawn environment (real env wins over `.env` inside the
worker). A running worker is restarted only when `.env` or the bundle changed,
and never in the middle of a task (installer 0.2.8, §7.9). The
step "start worker" is `done` only after the worker logged `ComfyUI ready`;
an immediate exit with `Worker authentication failed` is reported as a
rejected key.

**End-to-end result.** ComfyUI API → worker `ComfyUI ready` → hub heartbeat
(worker log `Hub heartbeat accepted — worker is ONLINE`, newer than the last
`Beacon failed`). The RESULT block lists ✓ per check; every ✗ is one cause
line plus one exact fix command (e.g. `animastor doctor`,
`animastor doctor --new-key`, `animastor doctor --accept-runtime-change`);
all ✓ → "Done — return to the Animastor page".

**`animastor` command.** `animastor start | stop | status | logs [-f] |
doctor [--new-key] [--wait-job-ms N] [--force]`, linked into `~/.local/bin` (root included — see §7.2;
a foreign file is never overwritten) and pointing at a persistent installer
copy `~/animastor/installer` (the bootstrap's temp dir is wiped). `doctor` =
the idempotent install for the recorded profile(s) — nothing present is
downloaded again; a stopped worker is started, a running one is left as is
unless its configuration changed (installer 0.2.8, §7.9). `stop` never stops a
ComfyUI the installer does not own.

**Banner.** ASCII `ANIMASTOR` + installer / worker bundle / profile (manifest
revision) / hub / bootstrap versions.

**Profile hardware.** `audio/qwen-tts`: `gpu_min_vram_gb = 12` — an estimate
(both 1.7B repos loaded by `tts-qwen-dialogue` ≈ 8.4 GiB weights + activations),
recorded in `hardware.derivation`; lower only after a measured run.

**`start-worker.sh`** (installer 0.2.2 replaces it with a wrapper around
`animastor start`; see §7.3). The `animastor-worker` script itself:
`WORKER_TYPE` from `worker/.env`
(argument only overrides; missing → error), Node >= 20 from `NODE_BIN`, waits
for the ComfyUI API before choosing the URL (plain first, prefix fallback),
`READY` only after `ComfyUI ready` in the log (timeout → cause + log path).

### 7.2 Host prerequisites, re-install and node restart (installer 0.2.1)

Rules introduced after the E2E run of 2026-10-30 (second pass: `python3.X-venv`
was demanded from `apt` although mode was `existing` with ComfyUI and the
Qwen3-TTS models present; a re-install over `~/animastor/worker` reported
"0 key(s) preserved, 8 added" and asked for the Worker Key again; after a node
reboot the `animastor` command was gone because only `/home` is kept).

**System prerequisites are installed on the spot, when the host allows it.**
`prereq.canElevate(io)` answers root (`apt-get` directly) or
`sudo -n true` (`sudo -n apt-get`). One question `Install <pkg> now? [Y/n]`
(Enter = yes) → `installHostPackages()` → `apt-get install -y <pkg>`. The apt
index is refreshed at most ONCE (`apt-get update` when apt reports
`Unable to locate package` / `no installation candidate`); a held dpkg lock is
reported as "apt/dpkg is busy — wait and re-run", never as a bare exit code.
After a successful install `resolveHostPrerequisite()` re-checks the
prerequisite and the installation CONTINUES in the same run — no restart.
`--yes` installs without a question. Without the privileges (or without a
terminal and without `--yes`) nothing is installed and the historical message
with the exact command is printed.

**Prerequisites are checked only when the plan uses them.** The deep venv
probe used to run unconditionally before the plan existed. Now the plan is
built first and `install-plan.planNeedsPythonRuntime()` decides: a ComfyUI
install/update/downgrade, a custom-node install, or a missing/incompatible
`runtime:python` / `runtime:torch` entry (the engine will prepare a venv) need
it — an `existing` ComfyUI with every model and node present does not, so no
venv is demanded (or installed) for nothing. The engine's own early gate keeps
the same rule and reuses a working venv without deep probing.

**Re-install over an existing worker keeps `.env`.** `configureEnv()` merges:
`preserved` now lists EVERY existing key this run did not change (the log line
shows real numbers — `7 key(s) preserved, 0 added`), the Worker Key is never
overwritten. The worker entry reports the REAL `.env` state also when the
bundle is missing or incomplete (`env: { present, missing_required }`), so
"bundle missing" no longer implies ".env missing": the `worker-key` step is
created only when a secret is genuinely absent. The CLI additionally skips the
prompt when `worker.hasEnvKey()` finds the token in `.env`; a REJECTED key is
replaced only through `animastor doctor --new-key`.

**One worker entry per worker type (2026-12-17).** Profiles of one type (`image/qwen-image` + `image/qwen-image-edit`)
share the node's single worker. `probeEnvironment()` takes the worker type from the manifests when they all agree, and the
resolver merges their worker entries into one: the entry that needs the most, with `profiles` naming all of them.
Before, the type was set for a single profile only, so `doctor` on a two-profile node listed a running worker as Missing,
twice, and deployed 0 files. Profiles of different types still get one entry each.

**Only `/home` survives a node restart.** The `animastor` command is linked
into `~/.local/bin` **also under root** (no more `/usr/local/bin`) and
`management.ensurePathEntry()` appends an idempotent PATH block to `~/.bashrc`
and `~/.profile` when the directory is not there yet. All installer and worker
state stays in `$HOME`: `~/ComfyUI` (root + `venv`), `~/animastor/worker`,
`~/animastor/tools`, `~/animastor/installer`, logs under `~/animastor/logs`.
After a reboot `animastor doctor` / `animastor start` work without
re-installing; `doctor` starts a stopped worker (and the ComfyUI it owns in
`managed` mode; `--no-start-worker` opts out) and, if a system package
disappeared, offers to install it exactly as above before bringing the worker
up.

**`doctor` does not restart a running worker (installer 0.2.8).** Until 0.2.7
`doctor` restarted the worker on every run: `configureEnv()` rewrote an
unchanged `.env`, its new mtime was newer than the worker process, and
`startWorker()` killed and re-spawned the worker as "stale" — on 2026-11-04 the
audio and image workers were restarted at 13:55:15Z and 13:58:52Z, between
tasks only by chance (`reports/2026-11-04/gpu-generation-stall.md` §8). Now:

| Worker | `doctor` / `install` |
|---|---|
| not running | started |
| running, `.env`/bundle unchanged | **left as is** — `worker already running (pid N), left as is` (also when unhealthy: the fix is `animastor reboot-worker`) |
| running, configuration changed, idle | restarted |
| running, configuration changed, busy | waits for the task up to `--wait-job-ms` (default 600000), then restarts; still busy → **FAILED** (`✗ Worker restart: worker is busy with <job> (pid N) — restart deferred …`, exit 1), the worker keeps running |
| running, configuration changed, busy state unknown (no log of this process) | FAILED, not restarted |
| `--force` | restarts for a changed configuration at once, even when busy (the task's result is lost) |

An unchanged `.env` is not rewritten. Details — §7.9. The result of `doctor`
and `animastor status` has the line `current job: none|<job_id>`.

### 7.3 ComfyUI ownership by fact, boot path (installer 0.2.2)

Rules introduced after the E2E run of 2026-10-30 on a TIR node (V100, "type A":
the platform itself runs `python3 /home/jovyan/ComfyUI/main.py --listen 0.0.0.0
--port 8888 --baseurl /notebook/p-13097/n-…` as root; the port and the prefix
change between boots, `GET /system_stats` answers 404 without the prefix). The
installer of 0.2.1 offered the right `COMFY_URL` fix but reported `.env 0
updated`, and then started a SECOND ComfyUI on 8188 from the same root because
the recorded state said `managed / startComfyui=true`.

**Ownership is decided from processes, not from the state**
(`engine/comfy-owner.js`). Every `main.py` process of the account is inspected
via `/proc` (`probe.listRunningComfyUI`): its cwd is the ComfyUI root, and
`--listen` / `--port` / `--baseurl` give the address. The address is verified
with `GET <url>/system_stats`, which must return a ComfyUI payload (a `system`
object) — a bare 200, a 404 from the wrong prefix or another service's JSON is
not proof.

| Fact | Result |
|---|---|
| Verified process not started by the installer (`--listen` ≠ `127.0.0.1`, `--baseurl`, pid/port not in `state.comfyui_runtime`) | `mode = existing`, `COMFY_URL` = its cmdline address; the installer never starts a second ComfyUI |
| The installer's own process (`--listen 127.0.0.1`, no `--baseurl`, port/pid recorded) | `mode = managed` |
| Nothing runs, `components.comfyui.owned = true` | `managed` (start it) |
| Nothing runs, the installer did not create the root | `existing` (the user's ComfyUI is down — never silently taken over) |

A recorded state that contradicts the machine is printed as a conflict
(`mode`, `startComfyui`, `comfyPort`, own-vs-platform instance), corrected for
the run and stored back; when the installer's own instance also runs, stopping
it is ONE question (only a process classified as ours is ever signaled).
`engine/comfy-owner.decideStartComfy()` is the single decision point: a foreign
instance always wins, an explicit `--start-comfy` is ignored and reported.

**The fix list is applied.** `COMFY_URL`, `NOTEBOOK_PATH` and `COMFY_PORT` are
written to `.env` with the probed address (only real differences are listed,
one entry per key, deduplicated); a second run over a fixed `.env` has no fix
list and nothing to add. The address is recomputed on every `install` /
`doctor` / `start` — never read back from `.env` — because the platform's port
and prefix change between boots.

**`doctor` is the boot command.** It prints the real mode (with the reason),
the hub version (bootstrap env → `state.hub_version` → `GET <hub>/health` →
the served installer script's `ANIMASTOR_HUB_VERSION`), the same fix list as
`install`, and remembers answers already given (a declined optional workflow
stays declined, also under `--yes`). `animastor doctor --yes` without a TTY is
the boot path: no banner, no plan, no questions — wait up to `--comfy-wait-ms`
(default 180 s, `ANIMASTOR_COMFY_WAIT_MS`) for the platform's ComfyUI, install
missing apt packages (`dpkg-query` check → `apt-get install -y`), start the
worker **only if it is not running** (and its own ComfyUI in `managed`), then
ONE line plus exit 0/≠0. Installer 0.2.8: the boot path never restarts a
running worker — not even for a changed `.env`/bundle (it logs
`left as is — restart pending (…)`; the restart is done by an interactive
`animastor doctor`, which waits for a running task, §7.9). The one line ends
with `current job: none|<job_id>`.

**PATH and autostart survive the reboot.** E2E nodes reset `~/.bashrc` and
`~/.profile` on every boot while `/home` survives: `install`, `doctor` and
`animastor start` re-apply the idempotent PATH block on EVERY run and print the
full path of the command (`~/.local/bin/animastor`). `~/animastor/
start-worker.sh` is replaced by a wrapper (`exec ~/.local/bin/animastor start
"$@"`, the old script is copied once to `start-worker.sh.bak`), so the old
launcher — which apt-installed Node 18 on every boot, waited for 8188 and knew
nothing about the platform's ComfyUI — is no longer used. Ready startup scripts
for both node types: `04-planning/INSTALLER_BOOT_STARTUP.md`.

### 7.4 Boot gate: wait for the platform's ComfyUI (installer 0.2.3)

Live boot of 2026-10-31 on the TIR node (type A): the startup script
`exec ~/.local/bin/animastor doctor --yes --comfy-wait-ms 180000 >>
~/animastor/logs/bootstrap.log 2>&1` ran before the platform had started its
`main.py`. 0.2.2 started the worker at once with the address left in `.env`
from the previous boot, failed `start worker` after 90 s and printed the fix
"start your ComfyUI on port 8888" without the notebook prefix (the worker
reached ComfyUI on its own later because the old address happened to be still
valid).

**"ComfyUI belongs to the platform" by record**
(`comfy-owner.platformOwnedByRecord(state)`): `state.comfy_owner.owner ===
'foreign'` (recorded by every run that saw a foreign instance: `{ owner, pid,
url, seen_at }`), or the installer did not create the ComfyUI
(`components.comfyui.owned !== true`) and the state says `mode = existing` or
`installer_options.startComfyui = false`. A managed type B install (owned,
`startComfyui=true`) is never platform-owned.

**The gate** (`cli.platformComfyGate()` → `comfy-owner.waitForPlatformComfyUI()`)
runs before the plan, the fix list and the engine when `--comfy-wait-ms` (boot
default 180 s, `ANIMASTOR_COMFY_WAIT_MS`) is > 0, no verified foreign instance
answers, and either nothing runs or the record says the ComfyUI belongs to the
platform:

| Step | Behaviour |
|---|---|
| poll (every 3 s) | `resolveComfyOwner()` again: `pgrep` + `/proc/<pid>/cmdline` → address from `--port`/`--baseurl` of THIS process, `GET <url>/system_stats` must return a ComfyUI payload |
| progress | one log line per 30 s: `waiting for the platform's ComfyUI — no ComfyUI main.py process yet (30 s of 180 s)` or `… process pid N at <full url> does not answer GET /system_stats yet …` |
| answered | `the platform's ComfyUI answers at <url> (pid N, after S s)` → normal doctor: `COMFY_URL` / `COMFY_PORT` / `NOTEBOOK_PATH` recomputed into `.env`, worker started, "ComfyUI ready" awaited |
| timeout, platform-owned or `existing` | `FAILED`: `ComfyUI is started by the platform; it did not come up in N s` (+ the pid and full address of a process that appeared but did not answer), fix: run `animastor doctor` after the platform's ComfyUI is up. The engine does NOT run: no worker start, no `.env` rewrite with the previous boot's address |
| timeout, managed | continue as before — the installer starts its own ComfyUI |

**Worker readiness window.** `worker.waitForWorkerReady({ comfyUp,
comfyUpTimeoutMs })`: the 90 s "worker → ComfyUI ready" window opens only once
`GET <COMFY_URL>/system_stats` answered (up to `--comfy-wait-ms` is spent on
that first); a ComfyUI that is still loading no longer eats the worker's time.

**Addresses in the result are full.** The `ComfyUI API` end-to-end check
names every URL that was really tried (with the notebook prefix); with a
platform ComfyUI the fix is "ComfyUI is started by the platform — when <url>
answers, run: animastor doctor", for a prefixed own ComfyUI "start your
ComfyUI so that <url> answers …"; the plain "start your ComfyUI on port N" is
left only for an unprefixed address.

**Port logic only for our own ComfyUI.** With a foreign instance the port is
its `--port`: the remembered `comfyPort` is not reused (no "reusing remembered
setting: comfyPort=<old>") and the "remembered port … is now used by another
service — picking a new one" search is skipped. Managed (type B) keeps the
§11 port selection unchanged.

**`animastor status`** (`management.collectStatus/renderStatus`): for a
non-managed install the running `main.py` the installer did not start is
reported as `ComfyUI: ✓ RUNNING — started by the platform (pid N), <url from
its cmdline>`; before the platform started it (record says platform) —
`✗ UNREACHABLE — started by the platform (no process running)`. "your own"
stays only for a user's ComfyUI without a platform record.

Tests: `tests/installer-boot-v023.test.js` (W0 record, W1 process after 60 s →
OK + `.env` rewritten, W2 no process → FAILED without worker, W3 process
without answer → full address, W4 port/prefix change between boots, W4b type
B, W5 readiness window, W6 status label, W7 port cosmetics + managed
unchanged).

### 7.5 `animastor boot` and custom-node dependencies (installer 0.2.4)

> **Superseded in part by §7.6 (installer 0.2.5):** node deps of a platform
> ComfyUI go into a persistent overlay; the restart no longer waits only for
> the platform (it relaunches the same command line); the gate table below is
> replaced by the one in §7.6.

Live TIR boots of 2026-10-31 (type A, `bootstrap.log` on the node):

- TIR starts its ComfyUI only AFTER the startup script has finished. A
  `doctor` that waits inside the script is a deadlock: doctor gave up at
  05:19:06, `main.py` started at 05:19:35.
- Only `/home` survives a restart. The pip packages of the custom nodes
  (ComfyUI-Qwen3-TTS: `custom_nodes/qwen3-tts/requirements.txt`) live in the
  image's site-packages and are gone; the node directory stays, ComfyUI starts
  without the node → `ComfyUI node classes missing: Qwen3TTS*`.
- Owner's working workaround (OK at 05:37Z): a background block that waits for
  `main.py`, runs `pip install -r …/qwen3-tts/requirements.txt`, `pkill`s
  `main.py` (the platform starts it again) and then runs `doctor --yes`.
  0.2.4 makes this the installer's own behaviour, without a hand-written script.

**`animastor boot`** (`cli.cmdBoot`) is the whole startup script on both node
types: `~/.local/bin/animastor boot`. It spawns `doctor --yes` detached
(`detached: true` = new session / setsid, stdin `/dev/null`, stdout+stderr
appended to `~/animastor/logs/bootstrap.log`, `ANIMASTOR_BOOT=1`), writes a
header `===== animastor boot <now> (system boot <btime from /proc/stat>) =====`
and the child's pid/argv to the log, prints one line and exits 0 at once. The
child gets `--comfy-wait-ms 600000` unless the flag (or
`ANIMASTOR_COMFY_WAIT_MS`) is given; the recorded `--state/--root/--worker-dir/
--hub-url` of the `animastor` shim are passed through. The install result
prints the line for the startup script:
`Node startup script (one line): export PATH="$HOME/.local/bin:$PATH"; <tool> boot`.

**Python of the running ComfyUI** (`engine/node-deps.pythonOfProcess`): from
`/proc/<pid>` of the `main.py` — absolute `argv[0]`; a relative `python*` via
`VIRTUAL_ENV` / `PATH` from `/proc/<pid>/environ`; then `/proc/<pid>/exe`.
Never a guessed `python3`.

**Check** (`checkNodeDeps`): for every `required` `custom_node` of the profile
whose directory holds a `requirements.txt`, a script run as `<python> -I -c`
evaluates each line with `packaging.requirements` (fallback `pip._vendor`) and
`importlib.metadata`: `ok | missing | mismatch | skipped (marker) | unparsed`.
No network, nothing installed. Optional nodes (ComfyUI-Manager) are not
checked — a missing optional dependency must not restart the platform's
ComfyUI on every boot.

**Install** (`installNodeDeps`): `<python> -m pip install -r <req>` with the
installed `torch` / `torchvision` / `torchaudio` pinned in
`<state dir>/node-deps-constraints.txt` (pip never replaces the platform's
torch build); on a permission error one retry with `--user`. After pip the
check runs again; still unsatisfied → `FAILED`, no restart.

**Type A gate** (`cli.platformNodeDepsGate`, after the 0.2.3 gate, before the
plan/engine; only for a verified foreign instance):

| Situation | Behaviour |
|---|---|
| deps satisfied | nothing; interactive run without a recorded option asks once whether boot may restart the platform's ComfyUI, the answer → `installer_options.restartPlatformComfy` |
| deps missing, boot / `--yes` | install without a question |
| deps missing, interactive | ONE question: install `<what>` into `<python>` and restart the platform's ComfyUI (pid N); the answer is recorded as the restart option when none was recorded |
| restart allowed | `restartPlatformComfyUI`: `/proc/<pid>/cmdline` re-read (must still be a `main.py`, a recycled pid is never signaled), `SIGTERM` to exactly that pid (`SIGKILL` after 15 s), then wait for a new pid + `GET /system_stats` + the node's `provides_classes` in `/object_info`, progress every 30 s. The installer never starts the platform's ComfyUI itself |
| restart not allowed | the foreign `main.py` is not signaled; `FAILED`: deps installed, ComfyUI not restarted; fix: restart it from the platform or `animastor doctor --restart-platform-comfy` |
| platform did not start ComfyUI again in the window | `FAILED`: `the platform did not start ComfyUI again within N s after it was stopped (old pid P) — start it from the platform console` |
| new pid answers without the classes | `FAILED`: `the platform started ComfyUI again (pid P at <url>) but it answers, node classes missing: … after N s` |

Any `FAILED` of the gate stops the run before the engine (no worker against a
ComfyUI without the nodes): result check `Custom-node dependencies` ✗ with the
cause and the fix, exit 1.

**Restart option** (`cli.restartPlatformComfyDecision`): `--restart-platform-comfy`
/ `--no-restart-platform-comfy` > recorded
`installer_options.restartPlatformComfy` > boot default (yes on type A) >
unset (interactive asks). The engine keeps the recorded value on every run.

**Node classes are not FAILED at once** (`runVerification`,
`options.nodeClassesDeadline`): when deps were just installed (either path) or
the ComfyUI pid differs from the recorded `comfy_owner.pid`, missing classes
are re-polled (`/object_info`) until the end of the wait window (the window
start + `--comfy-wait-ms`); otherwise the check fails at once as before.

**Type B (managed)**: no platform gate. In engine step 4.3 the same check
runs in the Python of the installer's own `main.py` (else
`<root>/venv/bin/python`); unsatisfied nodes join the existing pip retry list,
and the existing "nodes changed → `restartManagedComfyUI`" restarts its own
instance. A type B boot (`components.comfyui.owned`, not platform-owned by
record) no longer waits `--comfy-wait-ms` for a platform ComfyUI.

Tests: `tests/installer-boot-v024.test.js` (X1 boot detaches with
`doctor --yes --comfy-wait-ms 600000`, X1c real detach — own session, returns
before the child, log written; X2 interpreter from `/proc`; X2c the check
script in a real Python; X3 deps + restart → new pid → OK; X4 without the
option the foreign `main.py` is not signaled → FAILED; X5 classes never
appear → FAILED; X6 platform does not restart → FAILED; X6c recycled pid not
signaled; X7/X7b/X7c class re-check window; X8 option precedence + recorded
answer; X9/X9b/X9c type B).

### 7.6 Tools before ✗, strict CLI, persistent node deps, restart of the platform's ComfyUI (installer 0.2.5)

Live E2E of 2026-11-02 (node type A: TIR, ComfyUI started by the platform as
root, pid 370, `/usr/bin/python3`; only `/home` survives a node restart;
`profile=audio/qwen-tts mode=existing`):

1. Installer 0.2.4 installed the qwen3-tts requirements (qwen-tts, soundfile,
   modelscope, funasr, ffmpeg-python) into `/usr/bin/python3`, then ended with
   ✗ "platform ComfyUI imported nodes before that, restart is off", fix
   `~/.local/bin/animastor doctor --restart-platform-comfy`.
2. `~/.local/bin/animastor` was still 0.2.3 with worker bundle 2.2.0: the run
   ended at the node-deps gate, BEFORE engine step 4.75 "install management
   tools" and before the bundle update to 2.2.1.
3. doctor 0.2.3 silently dropped the unknown flag (`parseArgs` treated any
   unknown `--x` as a value option), restarted nothing and printed
   "Custom Nodes ✓" + "node classes missing" with the fix `animastor doctor` —
   a loop.

**Preflight — tools and bundle before anything can stop the run**
(`cli.preflightSelfUpdate`, called in `cmdInstall` right after the PATH block,
before the 0.2.3 platform gate, the node-deps gate, the host gates and every
`printResult`/`printFinal`): when the tools decision is yes (`--no-tools` and
`--dry-run` skip it) the management tools are (re)installed exactly as engine
step 4.75 does (persistent installer copy `<base>/installer`, the `animastor`
shim, the `~/.local/bin` link, the PATH block), and an INSTALLED worker bundle
(`worker.cjs` present) is brought to the version this installer ships
(`engine.refreshInstalledWorkerBundle`: bundled copy, else the hub's
`/worker-bundle/sha256` version; `.env` kept). A preflight that runs as the
wrong user (ownership mismatch, sudo vs. user) writes nothing — the host gate
then stops the run with its usual explanation. When the persistent copy is
still another version afterwards, or the bundle update failed, the result gets
a ✗ `Management tools` / `Worker bundle` line saying so — the fix commands are
never silently aimed at an older `animastor`. Engine step 4.75 stays
(idempotent; it registers the owned files); a bundle updated by the preflight
forces the worker restart (`options.bundleRefreshedEarly`).

**Strict command line** (`cli.parseArgs`): options are either boolean
(`BOOLEAN_FLAGS`) or take a value (`VALUE_FLAGS`); `--key=value` is accepted.
An unknown option, an option without its value, a value on a boolean option or
a stray positional argument is an error: `animastor-installer <version>:
unknown option --x`, exit **2**, before any side effect. An unknown command
keeps its old behaviour (usage, exit 1). `--help` / `-h` print the usage,
exit 0.

**Every printed fix command exists in this version** — test
`installer-v025.test.js` V2 collects the fixes of every result builder
(`fixForCheck` for every label and every node-classes cause, the platform-gate
result, blocked steps and remediation, end-to-end checks, every failure of the
node-deps gate) and parses each `<animastor> <command> [--options]` with
`parseArgs` of the same package: known command, no unknown option; the
incident's commands (`doctor --restart-platform-comfy`,
`doctor --yes --restart-platform-comfy`, …) must be among them.

**Persistent custom-node dependencies** (`engine/pydeps.js`; ADR below):

- overlay venv `~/animastor/pydeps/py<X.Y>` (next to `worker/`, `tools/`,
  `logs/`), created with `<platform python> -m venv --without-pip
  --system-site-packages` — no `ensurepip` / `python3.X-venv` needed;
- `pip` of the platform runs in it (`<overlay>/bin/python -m pip install -r
  <req> -c <torch constraints>`): already satisfied packages (torch & co.)
  are NOT copied, only what the platform lacks lands in
  `<overlay>/lib/pythonX.Y/site-packages`;
- generated custom node `custom_nodes/animastor-pydeps/` with
  `prestartup_script.py` (ComfyUI `execute_prestartup_script` runs it in
  `main.py` BEFORE any custom node is imported) that `site.addsitedir`s the
  overlay site-packages for the running Python X.Y and moves it to the front
  of `sys.path` (`.pth` files honoured; a missing overlay is a no-op; never
  raises) and an `__init__.py` with empty mappings. A foreign
  `prestartup_script.py` in that directory is never overwritten;
- the dependency check runs with the overlay in front (extra argv of the check
  script) — exactly the view of a ComfyUI started after the prestartup node;
- fallback to the 0.2.4 behaviour (pip into the platform Python, lost with a
  restart, reinstalled by boot) with a warning when `main.py` has no
  prestartup support or the overlay venv cannot be created;
- the overlay base and the prestartup node are registered as owned
  `services` components → removed by `uninstall`; the chosen target is
  recorded in `installer_options.nodeDeps` (`overlay|system`, path, python).

**Type A gate** (`cli.platformNodeDepsGate`, replaces the 0.2.4 table in §7.5):

| Situation | Behaviour |
|---|---|
| deps satisfied (with the overlay), classes in `/object_info` | nothing |
| deps missing; boot / `--yes` / `--restart-platform-comfy` | install into the overlay (fallback: platform Python) without a question |
| deps missing; interactive | ONE question (install + restart, default Yes); the answer is recorded as the restart option when none was recorded |
| deps missing; declined | ✗, fix `animastor doctor --yes --restart-platform-comfy` |
| pip failed / still unsatisfied | ✗ with pip's error; fix names the pip error / the manual command, then `doctor --yes --restart-platform-comfy` |
| deps in place, running ComfyUI lacks the classes, restart allowed | `restartForeignComfyUI` (below) |
| same, restart not allowed | not signaled; ✗, fix `animastor doctor --restart-platform-comfy` (the flag is consent; the restart then happens even when nothing was installed in that run — the fix does not loop) |
| same, the ComfyUI log shows `IMPORT FAILED` with an error that is not a missing module, no new install, no explicit flag | not restarted (a restart does not fix a syntax/CUDA error and must not repeat on every boot); ✗ with the error and its log source |

**Restart of a ComfyUI the installer did not start**
(`node-deps.restartForeignComfyUI`; the platform (TIR) does NOT bring its
ComfyUI back after it stops, so 0.2.4's "SIGTERM and wait for the platform"
left the node without ComfyUI):

1. snapshot `/proc/<pid>`: argv (must still be a `main.py`), cwd, the full
   `environ`; anything unreadable → nothing is stopped;
2. `SIGTERM` to exactly that pid (`SIGKILL` after 15 s); a refused signal
   (`EPERM`, another user) → nothing changed, ✗ with the reason;
3. grace window (30 s): a new `main.py` appearing on its own means the
   platform supervises ComfyUI — it is used, the installer starts nothing;
4. otherwise the same argv (a bare `python*` resolved like
   `pythonOfProcess`) is started in the same cwd with the same environment,
   detached (own session), output appended to
   `~/animastor/logs/comfyui-restart.log`;
5. wait for `GET <url>/system_stats` where `<url>` comes from the original
   `--listen/--port/--baseurl` (the notebook prefix is kept), then for the
   missing classes in `/object_info`; a started process that exits is
   reported at once with the tail of its log. The wait is the boot window
   (`--comfy-wait-ms`), at least 180 s.

**Consent** (`restartPlatformComfyDecision`, unchanged precedence):
`--restart-platform-comfy` / `--no-restart-platform-comfy` > recorded
`installer_options.restartPlatformComfy` > boot default (yes on type A: the
node is unattended, a recorded "no" is respected) > interactive question
(default Yes, recorded). A plain `--yes` (non-boot) is NOT consent to stop a
process the installer does not own.

**Cause of "node classes missing"** (`node-deps.diagnoseMissingClasses`,
`runVerification` → `live.comfyui.missing_node_classes_cause`, the check
detail and `summary.fixForCheck`): per required node providing a missing
class —

| Cause | Detected by | Fix (type A / type B) |
|---|---|---|
| `deps-missing` | requirements unsatisfied in the ComfyUI Python (+ overlay) | `doctor --yes --restart-platform-comfy` / `doctor --yes` |
| `import-failed` | `Cannot import <dir> … : <error>` / `(IMPORT FAILED): <dir>` in the last startup of the ComfyUI log, error not a missing module | fix the error (log source named), then `doctor --restart-platform-comfy` / `reboot-comfyui` |
| `restart-needed` | packages present, and the log shows a missing-module failure at startup — or no failure at all (process predates the node/deps) | `doctor --restart-platform-comfy` / `reboot-comfyui` |

Log sources, best first: `GET <url>/internal/logs/raw` | `/internal/logs`
(ComfyUI's in-memory log), the file behind `/proc/<pid>/fd/1|2`, the
installer's `comfyui-restart.log`, `<root>/comfyui-installer.log`. Only the
last startup of an appended log is parsed.

#### ADR-INST-0.2.5-1: where the node dependencies of a platform ComfyUI live

*Context.* As root, `pip install` into the Debian/Ubuntu system Python uses
the `posix_local` scheme → `/usr/local/lib/python3.10/dist-packages`
(checked on Ubuntu 22.04 / Python 3.10.12: `sysconfig.get_default_scheme()` =
`posix_local`, `purelib` = `/usr/local/lib/python3.10/dist-packages`; the node
image itself was not inspected — same distro family assumed). `--user` as root
writes `/root/.local`. Both are outside `/home` and are lost with a node
restart; every boot then needed pip + a restart of the platform's ComfyUI.

*Options.*
(a) keep 0.2.4 — reinstall on every boot + restart: minutes of pip and a
ComfyUI restart per boot, network-dependent, a restart the platform does not
undo;
(b) `pip install --target ~/…/pydeps` + `PYTHONPATH`: `--target` ignores the
installed packages and would copy torch & co. (GBs) and shadow the platform's
build; `PYTHONPATH` only reaches a process the installer starts, not the one
the platform starts after a restart;
(c) **overlay venv `--system-site-packages` + prestartup custom node** —
chosen.

*Decision.* (c): the platform's pip resolves against the platform's
packages, only missing ones are written; the prestartup script is part of
`custom_nodes` (in `/home`) and runs inside every ComfyUI start, including the
platform's own after a node restart. Verified in a real Python 3.10
(test V4e): venv without ensurepip, system pip in the overlay installs only the
missing wheel (pip itself is not copied), and the generated script run the way
ComfyUI runs it makes the package importable.

*Risks and mitigations.*
- Shadowing: overlay packages precede the platform's. Only what pip had to
  install is there; the torch family is pinned by the constraints file (as in
  0.2.4); a package that pip upgrades (e.g. numpy for a node) wins for the
  whole ComfyUI — the same risk 0.2.4 had with an in-place upgrade, now
  removable by deleting the overlay. Since 0.2.6 every such replacement is
  reported and recorded, and one that touches another profile needs consent
  (§7.7).
- Python upgrade of the image: the overlay is per X.Y (`py3.10`); another X.Y
  finds no overlay → the gate installs into a new one (one restart).
- ComfyUI without prestartup support / no `venv` module: fallback to (a) with a
  warning.
- Packages installed by 0.2.4 into `/usr/local` satisfy the check until the
  next node restart; then the overlay is filled once (one restart on that
  boot). No migration of already-installed packages.
- Binary wheels with absolute paths are unaffected (the overlay path is
  stable); the overlay interpreter is a symlink to the platform Python, used
  only to run pip.

#### ADR-INST-0.2.5-2: restarting a ComfyUI the installer did not start

*Decision.* Snapshot `/proc` → stop exactly that pid → 30 s for the platform
→ otherwise start the same command line/cwd/environment detached → wait for
the API at the original `--baseurl` and for the classes. Consent: flag >
recorded answer > boot default yes > interactive question (default Yes);
`--yes` alone is not consent.

*Risks.* The platform may start its own instance after the grace window: it
then fails to bind the port and the installer's instance keeps serving (same
command line). An instance started by the installer is still classified as
the platform's (`--listen 0.0.0.0 --baseurl …`), so it is never treated as
managed; after the next node restart the platform starts its own again.
Nothing is stopped when the environment is unreadable or the signal is
refused.

Tests: `tests/installer-v025.test.js` — V1 strict CLI (real process: exit 2,
nothing run), V2 every fix command parses with this version, V3 preflight
(0.2.3 tools + bundle 2.2.0 → this version, `.env` kept; failed update
reported; `--no-tools`/`--dry-run`; order in `cmdInstall`), V4 overlay +
prestartup (memory world; real Python V4e), V5 restart (flag restarts with
nothing installed; no consent → not signaled; platform restarts by itself;
EPERM / unreadable environ → nothing stopped; non-module import error → not
restarted), V6 causes and fixes, V7 owned paths. `installer-boot-v024.test.js`
X6 now asserts the relaunch (argv/cwd/environ, `--baseurl` kept), X6b a
relaunched process that exits.

### 7.7 Version replacements of the node-deps overlay; one GPU node — one profile (installer 0.2.6)

Live E2E 2026-11-02 (TIR, `audio/qwen-tts`): the overlay of §7.6
(`~/animastor/pydeps`, first in `sys.path` of the WHOLE ComfyUI via the
prestartup node) replaced platform versions, not only added missing packages —
qwen-tts pins `transformers==4.57.3`:

| package | platform | overlay |
|---|---|---|
| transformers | 5.0.0 | 4.57.3 |
| huggingface_hub | 1.3.5 | 0.36.2 |
| cryptography | 3.4.8 | 50.0.2 |

These versions apply to ComfyUI itself and to every other custom node. For one
audio node this is correct (the node works, nothing else is installed); 0.2.5
did it silently.

**Detection** (`engine/overrides.js`, `cli.overridesStep`), on every
install/doctor/boot run of type A once the overlay exists:

- the platform Python of the running `main.py` runs a script with `-I`
  (overlay NOT on `sys.path`): `importlib.metadata` lists the overlay
  site-packages and the platform; a package present in both with different
  versions is a **replacement** (an overlay-only package is an addition, not
  reported);
- attribution: for every required custom node (of all profiles on this
  ComfyUI) the requirement closure is built — `requirements.txt`, then
  `Requires-Dist` of the installed distributions as ComfyUI sees them (overlay
  first; markers and extras evaluated). A node whose specifiers on the package
  exclude the platform version **forced** the replacement → "needed by" (so
  transitive ones — huggingface_hub via the overlay transformers — are
  attributed too); nobody forced it → every node that uses it;
- log line per replacement; RESULT line
  `[i] <pkg> platform X → overlay Y (needed by <node>)`, a major version up or
  down as `!` with "major version UP/DOWN (5 → 4): ComfyUI and every other
  custom node import this version". Both are information, not failures;
- install-state: `installer_options.nodeDeps = { target, overlay, python,
  overrides: [{ package, platform, overlay, major, needed_by, profiles }],
  accepted: [...] }`; `doctor` recomputes and shows the list on every run. The
  engine keeps `installer_options.nodeDeps` when it rewrites
  `installer_options` (0.2.5 dropped it after the engine step).

**Rule: one GPU node — one profile.** The overlay is shared by everything in
one ComfyUI; a node pins what its profile was tested with. A second profile on
the same ComfyUI is allowed only while the replacements do not touch it.
"Other profiles" = the profiles recorded in install-state (`profiles`, plus the
profiles of recorded overrides) that this run does not install, and the
profiles being installed. A **conflict** is:

- a replaced package used by a node of another profile that did not force the
  replacement (its range and whether the overlay version is inside it are
  shown); a node shared by both profiles is not a conflict;
- with more than one profile: a ComfyUI core requirement
  (`<ComfyUI>/requirements.txt`) whose range excludes the overlay version.

| run | conflict not recorded as accepted |
|---|---|
| interactive | question listing the conflicts, **default No**; yes → recorded in `nodeDeps.accepted` (`<pkg>@<overlay version>:<profile>`), not asked again |
| `--accept-node-deps-overrides` | accepted and recorded |
| `boot`, plain `--yes`, answer No | FAILED: cause + "One GPU node — one profile"; fix: install the profile on a separate GPU node, or `animastor doctor --accept-node-deps-overrides` (`install --profile … --accept-node-deps-overrides` for an install) |

When this run changed the overlay and more than one profile is present, the
overlay venv is copied first (`cp -a py<X.Y> py<X.Y>.pre-install`); a refused
replacement restores it (the profile whose deps needed it then reports its
deps missing — FAILED either way); accepted or no conflict → the copy is
removed. When the replacements were already in the overlay (a profile
installed later next to them), nothing is removed: the run fails and names
the cause.

Not covered: the type B venv of the installer's own ComfyUI and the 0.2.4
fallback into the platform Python itself (no overlay to compare with).

Tests: `tests/installer-v026.test.js` — O1 real Python (hand-made wheels in a
"platform" venv and an overlay dir; direct + transitive attribution, other
profile, core range, single profile without conflicts), O2 single profile
(log, record, RESULT marks), O3 boot / `--yes` / flag / interactive yes-no,
snapshot restore, no conflict when the other profile does not use the package,
core range, O4 profile installed later, other profiles from install-state,
O5 major change, CLI flag, the engine keeps the record (real
`runInstallation`), a failed comparison is a warning.

### 7.8 Worker readiness = ComfyUI API + the profile's node classes (installer 0.2.7, worker bundle 2.2.2)

Live 2026-11-02 11:08–11:12 (`reports/2026-11-02/gpu-e2e-installer-025-logs.md`,
step 0): worker 2.2.0 against a ComfyUI **without** the qwen-tts nodes took 6
audio dispatches in 85 s. ComfyUI rejected each prompt within ~0.1 s
(`No prompt_id`), and every `task/error` became a backend retry.
"ComfyUI answered `/system_stats`" is not "this worker can run its profile".

**Worker (bundle 2.2.2, `worker.cjs`).** After `ComfyUI ready` (the marker
keeps its meaning: API reached) and before the first heartbeat and the first
`GET /task/next`, the worker checks that `GET /object_info` lists every
required class:

| source of the list (first wins) | |
|---|---|
| `REQUIRED_NODE_CLASSES=A,B` | environment / `.env` |
| `<worker dir>/node-classes.json` (`NODE_CLASSES_FILE`) | `{"profiles":{"<type>/<profile>":[…]}}`, only profiles of `WORKER_TYPE` |
| none | previous behaviour (ComfyUI API only) + **one** warn line |

- Classes missing → no task is requested, one line
  `Not taking tasks: ComfyUI lacks node classes X, Y required by <profile> —
  re-checking with backoff` per distinct reason (not per attempt). The check
  is repeated with backoff 5 s → 300 s (`NODE_CLASS_RECHECK_MIN_MS/MAX_MS`).
- All present → `Node classes ready: N/N (<profile>)`, the loop starts.
- A prompt rejected by ComfyUI (e.g. a node vanished after a ComfyUI
  restart) re-runs the gate before the next task. `task/error` carries
  ComfyUI's reason: `No prompt_id: invalid_prompt: …`.
- No new bundle file: the logic lives in `worker.cjs`, the manifests'
  `worker_bundle.files` are unchanged.

**Installer 0.2.7.** `node-classes.json` is written from the manifests'
`provides_classes` (required dependencies only, sorted) by
`engine/worker.writeNodeClasses`:

- on a fresh install, after the bundle step (registered in
  `components.worker.files_installed`);
- in `preflightSelfUpdate`, i.e. on **every** install / `doctor` / `boot`
  run and bundle update. A node installed by 0.2.6 or older (the TIR node)
  gets the file on its next doctor/boot; it is registered for the
  uninstaller;
- an identical file is left untouched (temp + rename otherwise); never in
  `--dry-run`; a write failure is a warning (the worker then falls back to the
  API-only readiness).

Hub release: worker bundle 2.2.2 + installer 0.2.7 → gpu-hub tag v0.2.8
(repin of `artifacts.lock.json`). Before the v0.2.8 image was built the
bundle moved to **2.2.3** (optional `error_class` / `comfy_status` in
`task/error`, GPU retry policy — `architecture/COMMAND_ONLY_GENERATION.md`
§«Повтор после ошибки воркера»); v0.2.8 ships 2.2.3 + installer 0.2.7.

Tests: worker `tests/node-readiness.test.cjs` (spawned worker, fake
ComfyUI/hub: missing classes → no polling, one line, backoff; classes appear →
ready; no list → ComfyUI-only + one warn; env wins; rejected prompt →
reason + re-gate); installer `tests/installer-v027.test.js` (N1 manifests →
classes, N2 idempotent write, N3 preflight on an installed node + uninstall
registration, N4 engine order, N5 dry-run).

### 7.9 `doctor` does not restart a healthy or busy worker (installer 0.2.8)

2026-11-04 (`reports/2026-11-04/gpu-generation-stall.md` §8): `animastor
doctor` restarted the audio worker at 13:55:15Z and the image worker at
13:58:52Z (12 s after its last result). Both fell between tasks by chance; a
restart during a task loses the result (the hub notices the missing running
record only through the orphan sweep / timeout). Cause in 0.2.7:
`configureEnv()` wrote `.env` on every run even with identical content; the
new mtime was newer than the worker process, so `startWorker()` treated the
worker as stale and killed it.

**Decision (`engine/worker.js: ensureWorker()`, used by the engine step
"start worker" of `install`, `doctor` and the boot path):**

1. No running worker for this installation → start it.
2. Running and the configuration is unchanged → **left as is**
   (`worker already running (pid N), left as is`); `startWorker()` is not
   called at all. An unhealthy worker (no `ComfyUI ready`, last beacon failed)
   is also left — the worker retries on its own; the end-to-end ✗ then names
   `animastor reboot-worker` as the fix instead of another `doctor`.
3. "Configuration changed" = this run changed `.env` (`configureEnv` reports
   changed/added keys) or updated the bundle, or — persistent across runs —
   `.env` / a bundle file (`package.json`, `*.cjs`) is newer than the worker's
   start (`logs/worker.pid` mtime; `workerConfigNewer()`). A restart deferred
   by one run is therefore still due on the next one.
4. Changed and idle → restart. Changed and busy → poll the worker's log every
   5 s for up to `--wait-job-ms` (default 600000; progress line every 30 s);
   the task finished → restart; the worker exited → start. Still busy →
   **FAILED**: `✗ Worker restart: worker is busy with <job> (pid N) — restart
   deferred (waited S s; needed for: …)`, exit 1, fix "re-run `animastor
   doctor` when the task finishes (or `--wait-job-ms`); `--force` restarts now
   and loses the task's result". The worker keeps serving on its previous
   configuration.
5. Busy state unknown (no worker log, or the log was last written before this
   process started — it is not its log) and a restart is needed → FAILED, not
   restarted.
6. `--force` → a needed restart is done at once, even when busy (with a
   warning). `--force` does not restart a worker whose configuration is
   unchanged — that is `animastor reboot-worker`.
7. Boot path (`doctor --yes` without a TTY / `animastor boot`) → starts the
   worker only if it is not running; a running worker is never restarted, a
   needed restart is logged as `left as is — restart pending (…)`.
8. `animastor start` keeps its old rule (restart for a newer `.env`) but never
   kills a worker that is busy with a task.

**Busy = the worker's own log.** The hub's `current_job_id` is in the hub's
Redis and not readable from the node; the worker logs the same facts. Only the
output of the current process counts (after its last `Worker <type> started`):
`Task <job_id> (type=…` opens a task; `Done <job_id>`, `Failed <job_id>` or
`Rejecting incompatible task` closes it. The log tail read is at most 4 MiB.
Residual race: between the last read of the log and the kill the worker may
take a new task (its poll interval is a few seconds; the window is
milliseconds).

**`current job:`** The doctor result (full block and the one-line boot output)
and `animastor status` print `current job: none|<job_id>` (`unknown` when the
busy state cannot be read from the log).

**An unchanged `.env` is not rewritten** (mode 600 is still enforced).

Tests: `tests/installer-v028.test.js` — D1 healthy worker → no-op; D2 busy
worker not restarted, deferred after `--wait-job-ms` → ✗ + exit 1; D3 boot
starts a stopped worker and leaves a running one; D4 changed `.env` → restart
after `Done <id>`; D5 `--force`, unknown busy state; D6 unchanged `.env` keeps
its mtime; D7 log parsing; D8 flags and `current job:`; D9 `animastor start`.

Release: installer 0.2.8 ships with the next gpu-hub release (repin of
`artifacts.lock.json` `installer-src` to the merged backend commit).

### 7.10 The worker bundle is deployed whole (installer 0.2.10)

2026-11-07: after an update by installer 0.2.9 worker 2.4.1 died with
`Cannot find module './worker-logs.cjs'`. `installWorkerBundle()` copied only
`manifest.worker_bundle.files`; bundle 2.4.1 added `worker-logs.cjs` (required
by `worker.cjs`), which was in the hub bundle and in the installer package's own
copy (`<installer>/worker/worker/*`, packed by the hub) but in no manifest.

**Decision (`engine/worker.js`):**

1. The source dir — the installer's bundled copy, else the verified hub bundle
   — IS the bundle: every regular file is deployed (`listBundleFiles`). Never
   copied: `.env`, `.env.*` other than `.env.example`, `node_modules/`, `.git/`,
   `logs/`. A file only the hub bundle has still comes from it.
2. `manifest.worker_bundle.files` is the minimal presence check: a listed file
   absent everywhere → `failed` naming it.
3. The deployed list is returned as `bundle_files` and recorded in install-state
   (`components.worker.bundle_files`; refresh path: `cli.recordWorkerBundle`).
   An UPDATE removes the files of the previous version the new bundle no longer
   ships — only recorded files, never `.env` / `node-classes.json`; a 0.2.9
   state falls back to its `files_installed`; no record → nothing is removed.
4. Start guard (`checkWorkerCanStart`, before `node --check` and the spawn):
   every local `require('./…')` reachable from `worker.cjs` (transitively over
   local `.cjs`/`.js`) must exist — otherwise **FAILED**
   `worker bundle incomplete: ./worker-logs.cjs missing in <dir> (required by
   worker.cjs)`; the worker is not started.
5. `worker-logs.cjs` is added to the three manifests (revisions bumped) and to
   `WORKER_CONFIG_FILES` (a newer copy restarts an idle worker, §7.9).
6. Image profile: `hardware.gpu_min_vram_gb = 14` — an estimate with its
   derivation in the manifest (GGUF UNet 12.33 GiB + LoRA 1.10 GiB resident,
   the text encoder offloaded after encoding); 16 GB cards pass, 12 GB cards
   get `✗ VRAM … below the manifest minimum 14 GB`. Lowered only after a
   measured run on a smaller card.

Tests: `tests/installer-0210-bundle-files.test.js` — update 2.3.0 → 2.4.1 from
a hub bundle with a file not in the manifest, idempotent re-run, stale files,
the installer-package copy, presence check, start guard (direct and
transitive), `previousBundleFilesOf`, manifests; the real worker checkout passes
the guard and every file of it is listed.

Release: installer 0.2.10 (`npm publish` — owner) → backend dependency bump →
repin of `artifacts.lock.json` (`installer-src`, `install-manifests`) in
gpu-hub → hub release with a new tag.

### 7.11 Declined downloads, deps of fresh nodes, hub preflight (installer 0.2.13)

2026-12-03, after a run of `audio/qwen-tts` in mode `existing` (0.2.12).

1. **Recorded "no".** A declined model or custom-node download is forgotten by
   the next `install` / interactive `doctor`: the question is asked again and
   `install --yes` answers yes. Only the unattended `doctor --yes` (boot) keeps
   it. Declined optional workflows stay declined everywhere. "Actions" lists
   only what will run; the rest is under "Declined earlier (will NOT be done)".
2. **Fresh nodes.** When this run clones a custom node and the ComfyUI belongs
   to the platform, the node-deps gate (§7.5, §7.6) runs again after the clone:
   overlay install, then a restart under the same consent rules. If it fails,
   models are still downloaded and the worker is not started.
3. **Node classes.** Cause `deps-missing` is reported at once, without the wait.
4. **Hub preflight (`engine/hub-preflight.js`).**
   - Worker Key: `POST <api>/worker/verify`, as the worker does at its start,
     before any download. 401/403 → the interactive run asks for a new key (up
     to 3 attempts, each checked) and writes it to `.env`. Without a terminal or
     with `--yes`: not asked, worker not started, fix `animastor doctor --new-key`.
     Network error, 5xx, 404: the key is not blamed and not asked for.
   - Protocol: `GET <hub>/v3/task/next` WITHOUT a key before the worker start
     (401 = served, 404 with `/health` 200 = mismatch → worker not started).
   - Result lines "Worker → Hub (Worker Key)" and "Worker → Hub (protocol)" are
     separate from "Worker → ComfyUI".
5. **Build packages** (`build-essential`, `libsndfile1-dev`) are named only after
   pip failed to build a package that has no wheel for the platform.
6. Every fix with `--restart-platform-comfy` is followed by a warning that a
   ComfyUI started outside the installer will be restarted and its jobs lost.

`animastor resume` does not ask for a key and does not run the node-deps gate.

### 7.12 Model folders from the manifests, download log (installer 0.2.14)

2026-12-03: 0.2.13 downloaded `faster-whisper-small` into `models/whisper`, and
the final check still said "missing": `MODEL_DIRS` had no such folder.

1. **Scanned folders** (`probe.modelScanDirs`): `MODEL_DIRS` plus the top folder
   (`models/<folder>`) of every `target_dir` of `model` / `model_repo`
   dependencies in the loaded manifests. `extra_model_paths.yaml` is unchanged.
2. **sha256 of present files** (`probe.hashProbedModels`): files of exactly the
   manifest size, up to 1 GiB. Larger files are checked by size. A mismatch is
   `checksum_mismatch`: the file is left as is; delete it and repeat the run.
3. **Log.** One line per model file: name, size, outcome (`downloaded`,
   `present, verified sha256 — skipped`, `failed: <reason>`). `install`, `doctor`
   and `resume` append their log to `~/animastor/logs/bootstrap.log`.

### 7.13 Installer-copied custom nodes are updated to the pin (installer 0.2.15)

2026-12-05: `animastor-voice-ref` 1.1.0 (faster-whisper on the CPU — the CUDA
path crashed ComfyUI on a V100) had to reach nodes that already ran 1.0.0. Up to
0.2.14 a node whose commit differed from the pin was a review item ("a git-safe
checkout is SUGGESTED, never applied") — mode `existing` updated nothing.

1. **Which nodes.** Only a node the installer itself copied from a repository
   subdirectory: marker `.animastor-source.json` (no `.git`), repository = the
   manifest's. The probe reports it as `animastor_source: true`. A git checkout
   (a user's or third-party node) at another commit stays `incompatible` /
   `review` and is never replaced.
2. **Resolver.** Such a node behind the pin → `status: installed`,
   `grade: outdated`, `action: update` (new action; `summary.update_plan`); not a
   blocker (`incompatible` stays 0).
3. **Plan.** `custom-nodes` step gets `update: [{id, label, from, to}]`; Actions:
   `Update <node>: <old7> → <new7>`. No question — like the worker bundle refresh;
   it runs also when the step is a noop (nothing missing) and in mode `existing`.
4. **Engine** (`nodes.updateCustomNode`): clone + checkout the pin outside
   `custom_nodes`, stage the subdirectory as `<ComfyUI>/.animastor-node-sources/<dir>.new`,
   move the current copy to `<dir>.prev` (backup of the last update), put the new
   one in place; a failed swap puts the old copy back; then the node's
   `requirements.txt` (idempotent pip). Result `origin: updated`, `from`, `to`.
5. **Restart.** ComfyUI imports custom nodes at startup only. Managed ComfyUI →
   restarted (as for a fresh node). Platform ComfyUI → the node-deps gate gets
   `codeChanged` and restarts it even though the node classes are present, when
   the restart is allowed (`--restart-platform-comfy` or the recorded answer);
   otherwise the result says the updated node is on disk but the old code still
   runs (fix: restart from the platform console or `doctor --restart-platform-comfy`).

Tests: `tests/installer-0215-node-update.test.js` (U1–U5; U5 = mode `existing`
on a platform ComfyUI: node at the old commit → updated, ComfyUI restarted,
second run changes nothing).

### 7.14 `doctor` and `boot` update the installer itself from the hub (installer 0.2.16)

2026-12-05: after hub v0.4.4 (installer 0.2.15, worker bundle 3.0.1)
`animastor doctor --yes --restart-platform-comfy` on the voice-ref node ran the
LOCAL installer 0.2.14 with manifest 2026.11.12-r1: the node stayed on 0.2.14,
and only a repeated curl bootstrap brought 0.2.15 — while every report named
`doctor` as the way to update. 0.2.5—0.2.15 `preflightSelfUpdate` brought the
management tools and the worker bundle to the RUNNING installer's version and
never asked the hub about that installer.

1. **Order.** `doctor` (and `boot`, which detaches `doctor --yes`) starts with
   the hub check, before the banner, before `preflightSelfUpdate` and before
   every early result. `install` is unchanged: the bootstrap already fetched
   that bundle from the same hub.
2. **What is compared.** `GET <hub>/installer/sha256` (version + sha256) and
   `GET <hub>/worker-bundle/sha256` (version + sha256) against the local
   installer version, the installed worker bundle version and the loaded
   install manifests (`ai/install-manifests` `revision`).
3. **Decision** (`hub-self-update.decideHubSelfUpdate`): a newer hub installer →
   adopt; the same version with a different bundle sha256 than the one this
   installation adopted (recorded in `install-state.json` `self_update`) →
   adopt (the hub rebuilt the bundle: other manifests); a hub version older
   than the local one → never a downgrade; an installed worker bundle behind
   the hub → reported and refreshed by `preflightSelfUpdate`/the engine, not by
   a second installer download.
   Since 0.2.18 `curl | bash` writes `self_update` too (`recordInstalledBundle`): the hub's script leaves the verified
   archive next to the unpacked installer, and its sha256 is recorded once the persistent copy is this version. Before,
   only the self-update wrote it, so a node installed with `curl` kept its old manifests (n-c0ff8487, 2026-12-17).
   An installer started from npm or a checkout has no archive and records nothing.
4. **Adoption.** `GET <hub>/installer/bundle` is downloaded to a temp dir,
   verified against the published sha256 (a mismatch refuses the download), and
   unpacked; `management.persistInstaller` replaces the persistent copy
   (`<base>/installer`, what the `animastor` command runs) by rename. The
   manifest revisions inside the bundle are compared with the local ones and
   reported. The adopted version/sha256/manifest revision are recorded in
   `install-state.json`.
5. **Continue.** The running process's code cannot be replaced in place:
   `doctor` re-executes the same argv from the adopted CLI (`stdio: inherit`,
   `ANIMASTOR_SELF_UPDATE=1`), which then runs `preflightSelfUpdate` with the
   adopted source (tools + worker bundle) and the rest of the run. `boot`
   detaches `doctor --yes` of the adopted CLI before it exits 0 (it gives the
   check an 8 s timeout so the platform's startup script is never stalled).
6. **Offline / failure.** No network, a 5xx, a missing endpoint, a failed
   download or an unwritable tools dir: the run continues on the local version
   and the log says so (`the hub … is not reachable — continuing with the local
   installer 0.2.14 …; nothing was updated`). The persistent copy is never left
   half-written. `--no-self-update` skips the check (tests, deliberately pinned
   nodes); the re-exec marker prevents a loop.

Tests: `tests/installer-0216-doctor-self-update.test.js` (H1–H7: hub versions,
decision, verified download, adoption + recorded sha256 + manifest comparison,
offline/failed, `cmdInstall`/`cmdBoot` wiring, no-loop opt-out).

**Installer 0.2.17 (hotfix).** 0.2.16 failed every `doctor` and `boot` with
`fatal: nodeBin is not defined` (05.12, node V100): `preflightSelfUpdateFromHub`
passed an undeclared `nodeBin`. Since 0.2.17:

7. **The check is advisory.** ANY error inside the hub self-update, an exception
   included, is turned into status `failed` + a warning (`hub self-update
   failed: … — continuing with the local installer …`); `doctor` continues and
   `boot` detaches the local `doctor --yes` with exit 0. The self-update can
   never stop a node from starting its worker.
8. **One node binary per run.** `nodeBin` is a parameter of
   `preflightSelfUpdateFromHub` (default `process.execPath`); `doctor` passes the
   binary its tools preflight uses (`pickNodeBinary`), `boot` its `execPath`.
9. **Tested through the real function.** `cmdDoctor` and `cmdBoot` run the real
   `preflightSelfUpdateFromHub` → `hubSelfUpdate` against a fake hub (current /
   updated / offline / throwing) — `tests/installer-0217-nodebin.test.js` (N1–N4).
   The 0.2.16 wiring tests checked the source text only; that is why the
   ReferenceError reached a node.

### 7.15 (planned) The installer never updates a platform ComfyUI by itself

**Status: planned — not implemented.** Found 12.12.2026 on the image node (TIR,
platform ComfyUI fork `rajsingh1-dev/ComfyUI@c4cfee7`, owner `foreign`):
`install-state.json` held `decisions.comfyui_update: "yes"` although ComfyUI
was never updated (`reports/2026-12-11/image-refs-stage1-release.md` E.6).

**Today (installer 0.2.17) it is harmless:**

- both image manifests have `runtime_requirements.comfyui.pin: null`,
  `min_version: null` and `max_tested_version: null`;
- the fork matches `known_working_reference`, so `checkComfyuiAgainst` returns
  `installed` / `reference` and the `comfyui-update` step is a `noop`;
- the `below_minimum` and `above_max_tested` branches live inside `if (pin)` and
  are unreachable.

**Why it becomes a defect as soon as a pin exists.** The chain:

1. `yes` is written by `yesDecisions()` (every `--yes`) and by the
   "cannot be determined — Review" branch (`cli.js`, where it means "continue as is").
2. `REUSED_DECISION_KEYS` carries it into every later `install`, `doctor` and boot
   (`doctor --yes`).
3. With a pin plus `min_version`, a ComfyUI below the minimum turns the recorded
   `yes` into `update_comfyui` (`install-plan.js`); the confirmation gate passes
   with `confirmed: true`.
4. `engine.js` runs `updateComfyUI` without a question, with no check of ComfyUI
   ownership.

Result: an unattended update of the platform's ComfyUI on a node reboot — exactly
what the manifests' note forbids ("never auto-downgrade or auto-replace an
existing ComfyUI").

**Required changes** (task; numbering kept from the E.6 report):

- **(в)** `--yes` never answers the ComfyUI update/downgrade:
  - `yesDecisions()` leaves `comfyui_update` unset;
  - `update_comfyui` / `downgrade_comfyui` happen only on an interactive answer
    given in the same run;
  - a recorded `yes`/`downgrade` is not reused (`REUSED_DECISION_KEYS` keeps only
    `no` / `keep`);
  - the "Review" branch records its own value (`continue`), not `yes`.
- **(г)** the engine refuses `update_comfyui` / `downgrade_comfyui` when the
  ComfyUI owner is `foreign` (a platform process, `comfy-owner.js`). The plan shows
  the step as `blocked` with the reason and the manual command; the ComfyUI is left
  as is.
- Tests:
  - `--yes` and boot with a below-minimum pin → no update;
  - recorded `yes` from an older state → asked again (TTY) or blocked (boot);
  - a foreign owner + an interactive "Yes" → blocked;
  - a managed ComfyUI + an interactive "Yes" → updated, as today.

**Rule (D1).** A ComfyUI pin (`pin`, `min_version` or `max_tested_version`) is
added to an install manifest **only together with (в)+(г)**, in the same or a
later installer release. A manifest with a ComfyUI pin is not served by the hub
while the hub's installer lacks (в)+(г). Until then `runtime_requirements.comfyui`
stays `pin: null` with `known_working_reference` only. See also §13 Version Policy.

### Hub Artifact Serving (`gpu-hub/gpu-hub.js`)

| Endpoint | Purpose | Auth |
|----------|---------|------|
| `GET /installer` | Bootstrap shell script | Public |
| `GET /installer/bundle` | Installer tar.gz package | Public |
| `GET /installer/sha256` | Installer checksum + version | Public |
| `GET /worker-bundle` | Worker runtime bundle (tar.gz) | Public |
| `GET /worker-bundle/sha256` | Bundle checksum + version | Public |
| `GET /workflow/:id` | Baseline workflow JSON | Public (allowlisted) |
| `GET /worker-source` | Single worker.cjs (DEPRECATED) | Public |

**Source:** `gpu-hub/gpu-hub.js` (lines 735-1000+), `gpu-hub/tarball.js`

---

## 8. Installer Engine

The engine (`backend/src/installer/engine/engine.js`) is the execution layer.
It receives the already-computed install plan and executes ONLY the operations
the plan allows.

### Engine Architecture

```mermaid
flowchart LR
    subgraph Input
        M[Manifests]
        E[Environment Probe]
        R[Resolver Report]
        P[Install Plan]
        D[User Decisions]
    end
    subgraph Engine
        direction TB
        S[State Manager]
        C[ComfyUI Ops]
        R2[Runtime/Torch]
        N[Custom Nodes]
        DL[Downloads]
        W[Worker Ops]
        WF[Workflows]
        V[Verification]
    end
    subgraph Output
        RES[Result]
        LOG[Log]
        ST[State File]
    end
    M & E & R & P & D --> Engine
    Engine --> RES & LOG & ST
```

### Key Design Decisions

**IO Abstraction (`engine/io.js`):**
- Every side effect goes through an `io` object
- Production: `createRealIo()` (real filesystem, processes, HTTP)
- Tests: `createMemoryFs()` + scripted exec results
- Dry-run: `createDryRunIo()` — wraps real io, throws on ANY mutation

**Interrupt Guard (`engine/engine.js: createInterruptGuard`):**
- On SIGINT: marks state as interrupted, marks in-flight artifact as `partial`
- Partial `.part` files stay on disk and resume on next run
- Second Ctrl+C: force exit (code 130)

**Device Branching:**
- `device = 'cuda'` when NVIDIA GPU detected via nvidia-smi
- `device = 'cpu'` when no supported GPU (AMD → explicit note, CPU fallback)
- CPU mode installs CPU-only PyTorch and runs ComfyUI with `--cpu`

**Source:** `backend/src/installer/engine/engine.js`

---

## 9. Profiles and Manifests

### Manifest Location and Schema

**Location:** `backend/ai/install-manifests/{type}/{name}.json`

| Profile | File | Status |
|---------|------|--------|
| `audio/qwen-tts` | `backend/ai/install-manifests/audio/qwen-tts.json` | draft |
| `image/qwen-image` | `backend/ai/install-manifests/image/qwen-image.json` | draft |
| `video/ltx-2.3` | `backend/ai/install-manifests/video/ltx-2.3.json` | draft |

### Manifest Schema (v1.0.0)

```jsonc
{
  "manifest_version": "1.0.0",      // schema version
  "revision": "2026.08.27-r1",       // monotonic content revision
  "profile": {
    "id": "video/ltx-2.3",          // "{type}/{name}"
    "type": "video",
    "name": "ltx-2.3"
  },
  "hardware": { "gpu_min_vram_gb": 24 },
  "runtime_requirements": {
    "comfyui": { "policy": "exact-pin-preferred", "pin": {...}, "basis": "..." },
    "python":  { "policy": "minimum", "minimum": "3.10", "basis": "..." },
    "torch":   { "pin": "2.6.0+cu124", "index_url": "...", "cpu": {...} },
    "nodejs":  { "policy": "minimum", "minimum": "20", "basis": "..." },
    "nvidia_driver": { "policy": "reference-only", "basis": "..." }
  },
  "dependencies": [
    // kind: "model" | "model_repo" | "custom_node" | "python_package"
    // requirement: "required" | "optional" | "unknown"
    // basis: "required" | "known_working" | "minimum_supported" | "optional" | ...
  ],
  "workflows": {
    "policy": "editable-baseline",
    "baseline_dir": "user/default/workflows/animastor",
    "artifacts": [{ "id": "workflow:...", "baseline_sha256": "..." }]
  },
  "worker_bundle": {
    "files": ["worker.cjs", "package.json", ...],
    "env": {
      "required": ["HUB_URL", "ANIMASTOR_WORKER_TOKEN", "WORKER_TYPE", "WORKER_ID"],
      "secrets": ["ANIMASTOR_WORKER_TOKEN"]
    }
  },
  "verification": { "method": "resolver-diff" }
}
```

### Evidence Taxonomy

Each manifest entry carries a `basis` field classifying its provenance:

| Basis | Meaning |
|-------|---------|
| `required` | Required by production workflows (workflow-derived) |
| `known_working` | Verified present & working on a known instance |
| `minimum_supported` | Minimal admissible configuration |
| `optional` | Not required; utility / "for growth" |
| `environment_reference` | Provider/image-specific reference, never canonical |
| `unknown` | Insufficient data; explicit TODO |

**Key principle:** Runtime audits are reference/verification material only —
they are NEVER the source of truth. Production workflows are the single
source of `required`.

**Source:** `backend/src/installer/install-manifest.js: BASIS_VALUES`, `validateManifest()`

---

## 10. Installation Modes

| Mode | ComfyUI | Worker | Root | Typical Use | Limitations |
|------|---------|--------|------|-------------|-------------|
| **Managed** | Installer creates + owns | Installer deploys + starts | `$HOME/animastor/comfyui/` | Clean GPU machine, full automation | One profile per root |
| **Existing** | Detected, never touched | Installer deploys + configures | User's existing ComfyUI | User already has ComfyUI installed | Never replaces/downgrades user's components |
| **Isolated** | Data model only (interface) | Same as managed | Independent roots | One GPU, N independent ComfyUI envs | Not yet implemented (data model + interface only) |
| **Shared** | One ComfyUI, N profiles | Union + compatibility check | Shared root | Multiple profiles sharing one ComfyUI | Conflict → "Isolation recommended" |

### Managed Mode Details

- Installer fully owns the environment
- Creates ComfyUI from manifest pin (git clone + checkout)
- Creates Python venv under `<root>/venv/`
- Installs torch with CUDA/CPU index
- Installs custom nodes + models
- Deploys worker bundle + .env
- Starts ComfyUI + worker processes
- Default: `startComfyui = true`, `startWorker = true`

### Existing Mode Details

- Detects user's ComfyUI, Python, Torch, CUDA, custom nodes, models
- Reports what is found vs. what is needed
- NEVER replaces, downgrades, or removes user's components
- Only installs MISSING components with user approval
- Worker bundle still deployed; .env created with merge semantics

### Isolated Mode Details

- Data model defined in `compatibility-resolver.js` (RUNTIME_MODES includes 'isolated')
- Interface exists but full implementation is deferred
- Each environment resolves independently under its own root

**Source:** `backend/src/installer/compatibility-resolver.js: RUNTIME_MODES`, `setup-contract.js: INSTALL_MODES`

---

## 11. Runtime and Process Management

### ComfyUI Process Management

**Discovery:** `engine/comfyui.js: findManagedComfyUIPids()`
- Scans `/proc/<pid>/cmdline` for `main.py`
- Matches by CWD (`/proc/<pid>/cwd` must equal the installation root)
- Optional port match from `--port` argument
- **Never signals foreign ComfyUI processes** (different root)

**Start:** `engine/comfyui.js: startComfyUI()`
- Runs `python main.py --listen 127.0.0.1 --port <N>` as detached daemon
- CPU mode adds `--cpu` flag
- Log file: `<root>/comfyui-installer.log`

**Restart:** `engine/comfyui.js: restartManagedComfyUI()`
- Sends SIGTERM to managed PIDs, waits 15s, SIGKILL if needed
- Starts fresh instance + waits for API (`/system_stats`)
- Used after custom node changes (nodes import only at startup)

### Worker Process Management

**Discovery:** `engine/worker.js: findRunningWorkerPid()`
- `pgrep -f worker\.cjs` → verify each candidate via `/proc/<pid>/cwd`
- CWD must match `workerDir` exactly

**Start:** `engine/worker.js: startWorker()`
- `node worker.cjs` as detached daemon
- Idempotent: if already running for this dir, skip
- If `.env` changed after process start → kill and restart (stale config) —
  except while the worker is busy with a task (installer 0.2.8)

**Install/doctor/boot:** `engine/worker.js: ensureWorker()` (installer 0.2.8, §7.9)
- not running → start; running + configuration unchanged → left as is
- configuration changed → restart only when idle (busy: wait `--wait-job-ms`,
  then FAILED); boot never restarts; `--force` restarts even when busy

**Stop:** `engine/worker.js: stopManagedWorker()`
- UID guard: refuses to signal a foreign-uid process
- SIGTERM → wait → SIGKILL

**Restart:** `engine/worker.js: restartManagedWorker()`
- Stop (if running) + Start
- Correctly handles already-stopped case

### Port Selection

**Source:** `engine/engine.js: autoPickComfyPort()`
- Checks if the remembered port is used by a foreign service
- If yes → picks a new one
- Only for the installer's own ComfyUI: with a platform (foreign) instance the
  port is its `--port` and this logic is skipped (installer 0.2.3, §7.4)
- Persisted in `install-state.json: installer_options.comfyPort`
- Default: 8188 (but auto-picked to avoid conflicts)

---

## 12. Dependency Management

### Dependency Kinds

| Kind | Source | Mechanism |
|------|--------|-----------|
| `comfyui` | GitHub (`comfyanonymous/ComfyUI`) | `git clone` + `git checkout` |
| `python_package` | PyPI / PyTorch index | `pip install` with constraints |
| `custom_node` | GitHub repos | `git clone` + `git checkout` + pip requirements |
| `model` | Hugging Face (single file) | HTTP download + SHA-256 verify |
| `model_repo` | ModelScope (repo snapshot) | REST API listing + per-file download |
| `runtime` | System packages | Detection only (never installed) |

### Torch Compatibility Strategy

**Source:** `engine/comfyui.js: preparePythonRuntime()`, `syncComfyUIRequirements()`

1. Torch is installed BEFORE `requirements.txt` (pins the CUDA/CPU build first)
2. `requirements.txt` typically carries UNPINNED torch/torchvision/torchaudio
3. Constraint file (`.animastor-torch-constraints.txt`) pins torch to manifest version
4. Range-pins for torchvision/torchaudio prevent ABI drift:
   - `torch 2.N` → `torchvision 0.(N+15)` → `torchaudio 2.N`
5. For adopted ComfyUI (pre-existing venv): sync pass ensures deps are present
6. ABI-matched builds verified: if torchvision lacks `+cpu` local tag, force-reinstall from torch index

### Model Download Contract

**Source:** `engine/downloader.js: downloadArtifact()`, `download-planner.js`

1. Download into `<target>.part` (never treat partial file as ready)
2. Resume via HTTP Range when source supports it
3. Verify: SHA-256 > size > presence (cascade)
4. Atomic rename `.part` → final on success
5. Retry with backoff (default 3 attempts)
6. Idempotent: verified final file is never re-downloaded
7. Corrupt/mismatched → delete and re-download

---

## 13. ComfyUI Integration

### Version Policy

**Source:** `install-manifest.js: runtime_requirements.comfyui`

| Situation | Action |
|-----------|--------|
| No ComfyUI | Clone + checkout `required_version` (or known-working reference with consent) |
| Version == required | Skip (OK) |
| Version < min | Prompt update; decline → abort |
| Version > max_tested | Prompt: keep (at own risk) or downgrade (with consent + checkpoint) |
| Unknown version | User must review |

**Rule (D1, 12.12.2026):** a ComfyUI pin (`pin` / `min_version` /
`max_tested_version`) enters an install manifest only together with §7.15
(в)+(г):
- `--yes` and recorded decisions never update or downgrade ComfyUI;
- a platform (`foreign`) ComfyUI is never updated by the installer.

Today all manifests have `pin: null`, so the "Version < min" and "Version >
max_tested" rows are unreachable.

### ComfyUI Ownership Model

- `st.components.comfyui.owned = true` → installer created the directory (can be removed)
- `st.components.comfyui.owned = false` → pre-existing (never removed by uninstaller)
- `adoptComfyUI()` handles partial installs from earlier runs (init git in existing root)

### ComfyUI Restart Trigger

ComfyUI imports custom nodes ONLY at startup. When the installer changes nodes,
it restarts the managed instance so `/object_info` reflects the new files.
Source: `engine/engine.js` (after custom nodes step), `engine/comfyui.js: restartManagedComfyUI()`

---

## 14. Custom Nodes

### Installation Flow

**Source:** `engine/nodes.js: installCustomNodes()`

For each required node:
1. Check presence (directory exists under `ComfyUI/custom_nodes/`)
2. If missing: `git clone` from manifest source → `git checkout` pinned commit
3. Install Python dependencies (requirements.txt) with torch constraint
4. Re-check presence

### Self-Repair

Nodes left with "python dependencies incomplete" by an earlier run get an
idempotent pip retry on re-run. This runs even when the plan step is a noop,
because the resolver keys node presence off the directory — a present-but-broken
node produces no install action and without this retry the broken state would
never heal.

**Source:** `engine/engine.js` — `retryDeps` logic (after step 4.3)

### Origin Tracking

- `origin: 'installed'` → installer created this directory (registered in state)
- `origin: 'pre-existing'` → was already on disk (never removed by uninstaller)

---

## 15. Models and Artifacts

### Model Source Types

| Source | Mechanism | Auth |
|--------|-----------|------|
| Hugging Face (single file) | HTTP download with Range resume | Optional `HF_TOKEN` for gated models |
| ModelScope (repo snapshot) | REST API listing + per-file download | Optional `MODELSCOPE_API_TOKEN` |

### Download Safety

- `.part` files for interrupted downloads (resume on re-run)
- SHA-256 verification when manifest provides checksum
- Size verification (±5% tolerance) when checksum unavailable
- Atomic publish: `.part` → final only after full verification
- Checksum mismatch → delete + fail step (never continue with corrupt model)
- **Pin the Hugging Face commit, not `main`**, for a file with a sha256. A repository may replace a file under the same
  name: on 2026-10-29 unsloth did it with `qwen-image-2512-Q4_K_M.gguf`, so a clean install with `revision: main` would download
  the new file and fail the checksum. Both image manifests are pinned since 2026.12.17 (a test enforces it). `video/ltx-2.3`
  still uses `main`: its files matched on 2026-12-17, the pin is not done yet.
- Known gap: a **present** file over 1 GiB is checked by size with the ±5% tolerance, so another build of the same
  quant (the new 2512 file differs by 0.4%) or a file cut by a few percent passes as `size-verified`. Making it
  `incompatible` would fail `doctor` on working nodes; not decided.

**Source:** `engine/downloader.js: verifyFile()`, `downloadArtifact()`

### ModelScope Integration

- `installer_preload`: installer pre-downloads the full repo (deterministic/offline)
- `node_auto_download`: custom node downloads on first run (installer verifies presence)
- File listing via ModelScope REST API with recursive directory traversal

**Source:** `engine/downloader.js: downloadModelScopeRepo()`, `listModelScopeFiles()`

---

## 16. Worker Installation and Configuration

### Worker Bundle

**Source:** `engine/worker.js: installWorkerBundle()`

Files deployed to `<workerDir>/`:
- `worker.cjs` — main worker runtime
- `worker-cleanup.cjs` — cleanup logic
- `worker-cleanup-journal.cjs` — journal for cleanup
- `package.json` + `package-lock.json` — npm dependencies
- `.env.example` — template

**Source priority** (never invented):
1. Repo checkout (`worker/worker/`)
2. Hub bundle (`GET /worker-bundle` — sha256-verified tar.gz)
3. Hub single-file (`GET /worker-source` — DEPRECATED)

### .env Configuration

**Source:** `engine/worker.js: configureEnv()`

- **Merge semantics**: existing keys are preserved; missing required keys are appended
- **Worker Key never overwritten** if already present and valid
- **chmod 600** on .env file
- **Runtime settings updated on every run**: `COMFY_PORT`, `WORKER_TYPE` etc. reach .env on every re-run

### Worker Key Lifecycle

1. Created via `POST /api/v1/workers` (backend) — shown ONCE
2. Entered on GPU machine via installer's hidden input
3. Written to `.env` (merge semantics, never overwritten)
4. Used by worker for `Authorization: Bearer wrk.<id>.<secret>` on hub calls
5. Never in logs, argv, state files, or setup contract responses

**Source:** `setup-contract.js: worker_key_policy`, `engine/worker.js: configureEnv()`

### Worker Registration Verification

**Source:** `engine/worker.js: verifyRegistration()`

```
POST {apiBase}/worker/verify
Authorization: Bearer <token>
→ { verified: true, worker_id, worker_type, mode }
```

---

## 17. State, Idempotence and Self-Repair

### State File

**Location:** `<stateDir>/install-state.json`
**Source:** `engine/state.js`

```jsonc
{
  "state_version": 1,
  "created": "2026-08-30T...",
  "updated": "2026-08-30T...",
  "mode": "managed",
  "profiles": ["video/ltx-2.3"],
  "root": "/home/user/animastor/comfyui",
  "device": "cuda",
  "owner_uid": 1000,
  "decisions": { "comfyui_update": "yes", "install_custom_nodes": true, ... },
  "artifacts": {
    "comfyui": { "status": "installed", "at": "...", "detail": { "ref": "v0.27.0" } },
    "runtime": { "status": "installed", ... },
    "model:xyz": { "status": "installed", ... }
  },
  "components": {
    "comfyui": { "owned": true, "path": "...", "ref": "v0.27.0" },
    "venv": { "owned": true, "path": ".../venv" },
    "worker": { "owned": true, "dir": "...", "files_installed": [...], "env_created": true },
    "custom_nodes": [{ "id": "...", "path": "...", "created": true }],
    "models": [{ "id": "...", "path": "...", "created": true, "files": [...] }],
    "workflows": [{ "id": "...", "path": "..." }],
    "services": []
  },
  "installer_options": { "comfyPort": 8188, "startComfyui": true, "startWorker": true },
  "checkpoints": [{ "at": "...", "kind": "comfyui-version-change", ... }]
}
```

### Artifact Statuses

| Status | Meaning |
|--------|---------|
| `missing` | Not present on disk |
| `partial` | Download interrupted (`.part` file exists) |
| `installed` | Present and meets manifest expectations |
| `verified` | Present + checksum verified |
| `failed` | Attempted but failed (with reason) |

### Idempotency Rules

1. Every step = pure function of (manifest, actual disk state) → action
2. Check-before-do everywhere: presence, version, checksum
3. Re-run after success = no-op with report
4. State file is optimization; disk is truth
5. `resume` continues from saved state without re-prompting decisions

### Self-Repair

- Broken node deps → auto-repaired on re-run (`retryDeps`)
- Broken venv → quarantined + fresh venv created
- Stale worker → restarted when .env changed after process start
- Interrupted download → `.part` file resumes on next run

---

## 18. Verification and Health Model

### Verification Report

**Source:** `verification-report.js: buildVerificationReport()`

The verification checks:

| Check | Source | Severity |
|-------|--------|----------|
| GPU present + VRAM sufficient | `probe.probeEnvironment()` | FAIL if missing; WARN if insufficient |
| ComfyUI installed | resolver report | FAIL if missing |
| ComfyUI running | `GET /system_stats` | WARN if not checked |
| ComfyUI API reachable | `GET /system_stats` | WARN if not checked |
| Custom nodes installed | resolver report | FAIL if required node missing |
| Models installed | resolver report | FAIL if required model missing |
| Profile workflows | resolver report | **INFO only** (never FAIL/WARN) |
| Worker process alive | `findRunningWorkerPid()` | WARN if not checked |
| Worker registered | `POST /worker/verify` | WARN if not checked |
| GPU Hub connection | — | WARN if not checked |

### Verdict Logic

```
FAIL  ← any required entry is missing or incompatible
WARN  ← any entry has unknown/required status
PASS  ← all entries are installed
```

**Key exception:** Profile workflows are optional demo/test artifacts.
Their absence is reported as `[INFO]` and never affects the verdict.

---

## 19. Management Tools

### Installed Tools

**Source:** `management.js: TOOL_SCRIPTS`, `installManagementTools()`

| Script | Command | Purpose |
|--------|---------|---------|
| `tools/status.sh` | `status` | Show worker/ComfyUI/API status |
| `tools/reboot-worker.sh` | `reboot-worker` | Restart worker (uid-guarded) |
| `tools/reboot-comfyui.sh` | `reboot-comfyui` | Restart ComfyUI (uid-guarded) |
| `tools/comfyui-monitor.sh` | `monitor` | ComfyUI queue + errors + stats |

### Safety Invariants for Tools

- **No global pkill/killall**: only cwd-verified managed processes are signaled
- **UID guard**: only processes owned by the current account are signaled
- **Cross-tenant safety**: ownership guard same as installer
- **Read-only tools** (status/monitor) never write state
- **Reboot tools** write only runtime log files

### Status Collection

**Source:** `management.js: collectStatus()`

Reuses installer engine primitives:
- `worker.findRunningWorkerPid()` — CWD-verified
- `comfyui.findManagedComfyUIPids()` — CWD-verified (foreign ComfyUI on same port → never reported as ours)
- `comfyui.systemStats()` — `GET /system_stats`
- Queue: `GET /queue` (running/pending counts)

### Monitor Collection

**Source:** `management.js: collectMonitor()`

- `GET /system_stats` — API reachability
- `GET /queue` — running/pending jobs
- `GET /history?max_items=24` — recent errors (fallback: plain `/history`)
- Graceful fallback: unavailable data → "—" (never invented)

---

## 20. GPU Hub Integration

### Hub Endpoints Used by Installer

| Endpoint | Used By | Purpose |
|----------|---------|---------|
| `GET /installer` | User (browser) | Bootstrap shell script |
| `GET /installer/bundle` | Bootstrap script + `doctor`/`boot` self-update (0.2.16) | Installer tar.gz |
| `GET /installer/sha256` | Bootstrap script + `doctor`/`boot` self-update (0.2.16) | Installer checksum |
| `GET /worker-bundle` | Engine (`worker.js`) | Worker runtime bundle |
| `GET /worker-bundle/sha256` | Engine + Bootstrap + `doctor`/`boot` self-update (0.2.16) | Bundle checksum |
| `GET /workflow/:id` | Engine (`workflows.js`) | Baseline workflow JSON |
| `POST {api}/worker/verify` | Engine (`worker.js`) | Worker registration check |

### Hub Probing

**Source:** `setup-contract.js: probeHubArtifacts()`

The setup contract probes the hub for real artifact availability:
- `GET /worker-bundle/sha256` → available + version + sha256
- `GET /installer/sha256` → available + version + sha256

An artifact is `available: true` ONLY when the hub actually serves it.
No fake download URLs are ever generated.

---

## 21. Security and Trust Boundaries

### Worker Key Safety

| Rule | Implementation |
|------|---------------|
| Entered via hidden input only | `engine/engine.js: secretProvider` |
| Never in plan/state/reports | `safety-rules.js: SECRET_NAMES` |
| Never in argv/logs/URLs | `setup-contract.js: worker_key_policy` |
| Never overwritten in .env | `safety-rules.js: NEVER_AUTOMATIC[overwrite_env_token]` |
| .env has chmod 600 | `engine/worker.js: configureEnv()` |
| State file scrubbed of secrets | `engine/state.js: scrubSecrets()` |
| Bootstrap rejects credential env vars | `gpu-hub/bootstrap.js` — fail-closed loop |

### Download Security

- HTTPS only for all downloads
- SHA-256 verification when available
- Size sanity check (±5% tolerance) when checksum unavailable
- ModelScope/HF tokens used in request headers only, never logged

### Network Security

- ComfyUI listens on `127.0.0.1` only (never 0.0.0.0)
- Worker communicates outbound only (to Hub)
- No ports opened by installer on the machine

### Ownership Security

- UID guard prevents sudo-against-user-user mixing
- Ownership tracked in state: `owner_uid`
- Tools enforce same UID rules as installer
- Foreign processes (different UID) are never signaled

**Source:** `engine/prereq.js: checkOwnership()`, `engine/worker.js: stopManagedWorker()`

---

## 22. Error Handling and Recovery

### Failure Taxonomy

| Scenario | Policy | Source |
|----------|--------|--------|
| ComfyUI absent | Install from manifest pin | `engine.js` step 4.1 |
| ComfyUI below minimum | Prompt update; decline → abort | `install-plan.js: buildComfyuiStep()` |
| ComfyUI above max_tested | Prompt: keep or downgrade | `install-plan.js` |
| Runtime cannot be prepared | Fatal: skip all dependent steps | `engine.js: runtimeFatal` |
| Download interrupted | `.part` file, resume on re-run | `engine/downloader.js` |
| Checksum mismatch | Delete + fail step | `engine/downloader.js: verifyFile()` |
| Worker registration failure | Distinguish: wrong token → re-prompt; network → retry; type mismatch → message | `engine.js` step 4.9 |
| Ctrl+C during install | Mark interrupted + partial artifact, save state, exit 130 | `engine.js: createInterruptGuard()` |
| Partial installation | State file tracks each step; `--resume` continues; bare re-run also safe | `engine/state.js` |

### Rollback Strategy

- **Forward-only** with checkpoints (no full undo — multi-GB models are impractical to roll back)
- Before ComfyUI version change: checkpoint previous commit
- `--rollback-last` for ComfyUI version rollback (models untouched)
- Any FAIL leaves machine in consistent state: partial `.part` files deleted, state marks step as failed

### Remediation Model

**Source:** `engine/prereq.js: PrerequisiteError`

When a prerequisite fails, the installer produces a structured remediation:
- `code`: machine-readable error code (e.g. `MISSING_VENV_PACKAGE`)
- `summary`: human-readable description
- `hostPackage`: exact apt package name
- `remediationCommand`: exact command to fix (e.g. `sudo apt install python3.10-venv`)

---

## 23. Testing Architecture

### Test Files

| Test File | Coverage | Style |
|-----------|----------|-------|
| `installer-engine.test.js` | 20 mocked execution scenarios (dry-run + real) | Mock io, no real downloads |
| `installer-setup-contract.test.js` | Setup contract projections (profiles, methods, instructions, plan) | Real manifests |
| `installer-resume.test.js` | Resume/re-run semantics | Mock io |
| `installer-security.test.js` | Safety rules, secret redaction, forbidden ops | Unit tests |
| `installer-cpu.test.js` | CPU-only installation path | Mock io |
| `installer-cli.test.js` | CLI argument parsing | Unit tests |
| `installer-management-tools.test.js` | Status/monitor/reboot tools | Mock io |
| `installer-resolver.test.js` | Compatibility resolver logic | Unit tests |
| `installer-prereq.test.js` | Python prerequisite checks | Mock io |
| `installer-term.test.js` | Terminal renderer | Unit tests |
| `installer-modelscope.test.js` | ModelScope download adapter | Mock io |
| `installer-phase15.test.js` | Phase 1.5 features (existing, workflows) | Mock io |
| `installer-busy.test.js` | Busy spinner for subprocess steps | Unit tests |
| `gpu-hub-bootstrap.test.js` | Bootstrap script generation | Unit tests |
| `gpu-hub-artifacts.test.js` | Hub artifact serving | Unit tests |
| `worker-setup-api.test.js` | Worker setup API routes | Integration |
| `worker-bundle-env.test.js` | Worker bundle .env handling | Unit tests |
| `worker-cleanup.test.js` | Worker cleanup logic | Unit tests |
| `workflow-model-names-manifest.test.js` | Workflow `*_name` model files exist in their manifest (backend) | Real manifests, no network |

### Test as Architecture Contracts

Tests serve as **executable architecture contracts** — they verify:
1. Dry-run performs zero mutations (`installer-engine.test.js` test 20)
2. Safety report never contains destructive operations (`installer-security.test.js`)
3. Secret values never appear in logs (`installer-engine.test.js` test 19)
4. Existing customized workflows are never overwritten (`installer-engine.test.js` test 10)
5. Optional workflows don't affect installation verdict (`installer-engine.test.js` test 10b)
6. Resume continues from saved state (`installer-resume.test.js`)
7. Ownership guard blocks sudo mixing (`installer-prereq.test.js`)
8. Bootstrap rejects credential env vars (`gpu-hub-bootstrap.test.js`)
9. Setup contract never exposes raw manifests (`installer-setup-contract.test.js`)
10. Model downloads are idempotent (`installer-engine.test.js` tests 15-16)
11. Workflow model names are installed by their manifest — every model-file `*_name` in a manifested
    workflow is a `filename` dependency of that manifest (`backend/tests/workflow-model-names-manifest.test.js`,
    stage166 A; manifest-less legacy `old_*` workflows are an explicit list in the test)

### Mock Architecture

All tests use the IO abstraction (`engine/io.js`):
- `createMemoryFs(initial)` — in-memory filesystem
- Scripted `execResults` and `httpResults` — deterministic side effects
- `createDryRunIo(io)` — wraps any io, throws on mutations

No real GPU, network, or downloads required for CI.

---

## 24. Architectural Invariants

### Hard Invariants (violation breaks the system)

| # | Invariant | Enforcement | Test |
|---|-----------|-------------|------|
| H1 | Installer is idempotent | check-before-do everywhere | `installer-engine.test.js` |
| H2 | Re-run never spawns duplicate processes | `findRunningWorkerPid()` + `findManagedComfyUIPids()` | `installer-engine.test.js:19` |
| H3 | Worker Key never leaks | `SECRET_NAMES` + redaction + state scrub | `installer-security.test.js` |
| H4 | Artifact integrity verified | `verifyFile()` (SHA-256 → size → presence) | `installer-engine.test.js:16` |
| H5 | Manifests are canonical | Versions read from `package.json` only | `setup-contract.test.js` |
| H6 | Optional workflows never fail verdict | `verification-report.js: infoLine()` | `installer-engine.test.js:10b` |
| H7 | Root/user ownership boundaries enforced | `checkOwnership()` blocks sudo mixing | `installer-prereq.test.js` |
| H8 | No invented URLs/sources | `download-planner.js: BLOCKED` for unresearched sources | `installer-engine.test.js:8` |
| H9 | Foreign processes never signaled | CWD-verified PID discovery | `installer-engine.test.js:5` |
| H10 | .env always chmod 600 | `configureEnv()` | `installer-engine.test.js:17` |
| H11 | State file scrubbed of secrets | `scrubSecrets()` | `installer-security.test.js` |
| H12 | Dry-run performs zero mutations | `createDryRunIo()` guards every write | `installer-engine.test.js:20` |

### Soft Invariants (strong conventions, not enforced by tests)

| # | Invariant | Convention |
|---|-----------|------------|
| S1 | ComfyUI always on 127.0.0.1 | `startComfyUI()` hardcodes `--listen 127.0.0.1` |
| S2 | CPU mode is explicit | `CPU_MODE_WARNING` logged on cpu device |
| S3 | Never auto-delete user content | `NEVER_AUTOMATIC` ops forbidden |
| S4 | Existing .env token never overwritten | merge semantics in `configureEnv()` |
| S5 | Managed runtime tied to installation root | CWD-based process discovery |

---

## 25. Current Limitations and Known Gaps

### Documentation Drift

| Document | Drift | Status |
|----------|-------|--------|
| `docs/04-planning/private-worker-installer-architecture.md` | Draft from 2026-08-26; describes planned architecture including `isolated`/`shared` modes | Isolated and shared modes have interface-only implementation; the document describes more than exists |
| `docs/04-planning/private-worker-installer-phase15.md` | Phase 1.5 planning doc | Most features implemented; some open questions remain |
| Manifest schema v1.0.0 | Schema defined in code; draft manifests exist | All three profiles are `status: "draft"` — E2E acceptance pending |

### Known Gaps

| Gap | Impact | Source |
|-----|--------|--------|
| Isolated mode not implemented | Only managed/existing work end-to-end | `compatibility-resolver.js` — data model only |
| Shared mode not implemented | Conflict detection only, no auto-split | `compatibility-resolver.js` |
| Windows/Docker not supported | Linux only | `setup-contract.js: PLATFORMS` |
| Multi-profile per root not supported | One profile = one installation | Design choice, `install-plan.js` |
| Uninstaller exists but not E2E tested | `uninstaller.js` present, tests planned | `installer-management-tools.test.js` |
| Manifest checksums for models incomplete | Many `checksum.value: null` (D5 research pending) | `backend/ai/install-manifests/*/` |
| No smoke-test generation in Phase 9 | Only health/registration check | `install-plan.js: verify` step |
| No NVIDIA driver management | Detection only, never installs | Design decision |
| ComfyUI-Manager integration unclear | Not used as install channel | Open question |
| Gated HF models require manual `HF_TOKEN` setup | User must set env var | `download-planner.js` |
| A recorded or `--yes` `comfyui_update: "yes"` would update a platform ComfyUI once a ComfyUI pin exists | Unattended update on boot; harmless while `pin: null` | §7.15 (planned), `cli.js: yesDecisions/REUSED_DECISION_KEYS`, `engine.js: update_comfyui` |

### Open Questions (from original architecture draft, still relevant)

1. Manifest delivery: via origin or hub endpoint?
2. ComfyUI registry/Manager as install channel for custom nodes?
3. Smoke-test generation in verification (requires Hub task submission)?
4. Multi-profile on one machine: several worker processes with one ComfyUI?
5. Worker bundle auto-update on re-run?
6. NVIDIA driver:永远 outside scope, or add minimum version check?

---

## 26. Future Evolution Boundaries

### What Can Change

- New profiles (new manifest JSON files in `backend/ai/install-manifests/`)
- New dependency kinds (extend `DEPENDENCY_KINDS` in `install-manifest.js`)
- New platforms (extend `PLATFORMS` in `setup-contract.js`)
- Isolated mode full implementation (data model exists)
- Shared mode conflict resolution
- ComfyUI-Manager integration (new installer channel)
- Smoke-test generation in verification
- Manifest checksum completion (D5 research)

### What Must Not Change Without Architectural Review

- Installer idempotency guarantee (H1-H2)
- Worker Key security model (H3)
- Artifact integrity verification (H4)
- Manifest canonicality (H5)
- Safety rules (`NEVER_AUTOMATIC` operations)
- Ownership/UID guard system
- IO abstraction layer (tests depend on it)
- Setup contract surface (frontend depends on it)

---

## 27. Appendix: Important Files and Modules

### Core Installer

| File | Lines | Purpose |
|------|-------|---------|
| `backend/src/installer/cli.js` | CLI entry point | detect/plan/install/verify/resume/uninstall |
| `backend/src/installer/engine/engine.js` | ~1150 | Installation orchestrator |
| `backend/src/installer/engine/probe.js` | Environment detection | GPU, ComfyUI, Python, Torch, nodes, models, worker |
| `backend/src/installer/engine/comfyui.js` | ComfyUI operations | install/adopt/update/start/restart + Python runtime |
| `backend/src/installer/engine/nodes.js` | Custom node install | git clone + pip requirements |
| `backend/src/installer/engine/downloader.js` | Model downloads | HTTP + ModelScope + verify + resume |
| `backend/src/installer/engine/worker.js` | Worker management | bundle deploy, .env, start/stop/restart |
| `backend/src/installer/engine/state.js` | State persistence | JSON file, atomic writes, secret scrub |
| `backend/src/installer/engine/io.js` | IO abstraction | real/memory-fs/dry-run |
| `backend/src/installer/engine/prereq.js` | Prerequisite checks | venv, build tools, ownership |
| `backend/src/installer/setup-contract.js` | UI-safe projection | profiles, methods, instructions, artifacts |
| `backend/src/installer/compatibility-resolver.js` | Dependency resolution | required ∪ installed → missing/etc |
| `backend/src/installer/install-plan.js` | Interactive plan builder | 12-step flow, confirmation gates |
| `backend/src/installer/install-manifest.js` | Manifest loader/validator | schema v1.0.0, validation |
| `backend/src/installer/safety-rules.js` | Safety model | forbidden ops, secret redaction, confirmation gates |
| `backend/src/installer/verification-report.js` | Post-install verdict | PASS/WARN/FAIL |
| `backend/src/installer/management.js` | Management tools | status/monitor/reboot + tool installation |
| `backend/src/installer/uninstaller.js` | Uninstaller | ownership-aware removal |
| `backend/src/installer/download-planner.js` | Download planning | pure spec generation (no network) |
| `backend/src/installer/workflow-artifacts.js` | Workflow planning | editable-baseline policy |

### GPU Hub

| File | Purpose |
|------|---------|
| `gpu-hub/gpu-hub.js` | Hub app: task dispatch, artifact serving, bootstrap generation |
| `gpu-hub/bootstrap.js` | Bootstrap shell script generation |
| `gpu-hub/tarball.js` | Tar.gz builder for bundles |

### Manifests

| File | Profile |
|------|---------|
| `backend/ai/install-manifests/audio/qwen-tts.json` | TTS audio (Qwen3-TTS) |
| `backend/ai/install-manifests/image/qwen-image.json` | Image generation (Qwen) |
| `backend/ai/install-manifests/video/ltx-2.3.json` | Video generation (LTX 2.3) |

### Frontend

| File | Purpose |
|------|---------|
| `frontends/app/src/features/workers/workerSetup.ts` | Setup Contract client + wizard state machine |
| `frontends/app/src/features/workers/PrivateWorkersSection.tsx` | Private Workers UI section |

### Key Test Files

| File | Coverage |
|------|----------|
| `backend/tests/installer-engine.test.js` | 20 engine execution scenarios |
| `backend/tests/installer-setup-contract.test.js` | Setup contract projections |
| `backend/tests/installer-resume.test.js` | Resume/re-run semantics |
| `backend/tests/installer-security.test.js` | Safety rules + secret redaction |
| `backend/tests/installer-cpu.test.js` | CPU-only path |
| `backend/tests/installer-management-tools.test.js` | Management tools |
| `backend/tests/installer-prereq.test.js` | Prerequisite checks |
| `backend/tests/installer-resolver.test.js` | Compatibility resolver |
| `backend/tests/gpu-hub-bootstrap.test.js` | Bootstrap script |
| `backend/tests/gpu-hub-artifacts.test.js` | Hub artifact serving |
| `backend/tests/worker-setup-api.test.js` | Worker setup API |

### Key Architecture Documents

| File | Relationship |
|------|-------------|
| `docs/04-planning/private-worker-installer-architecture.md` | Original architecture draft (pre-implementation) |
| `docs/04-planning/private-worker-installer-phase15.md` | Phase 1.5 planning (existing ComfyUI, workflows) |
| `docs/04-planning/private-worker-setup-contract-api.md` | Setup Contract API spec |
| `docs/04-planning/private-worker-installer-e2e-acceptance.md` | E2E acceptance criteria |
| `docs/01-overview/ARCHITECTURE.md` | Overall Animastor architecture |

---

> **This document was generated by code audit on 2026-08-30.**
> If the code changes significantly, regenerate from source rather than patching this document.
