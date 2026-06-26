# Security Audit Findings Summary

Date: 2026-06-26

## Scope

Repos audited:

- `winsiderss/systeminformer`
  - Local path: `AuditCode_clones\systeminformer`
  - HEAD: `2b953461e025077f17728b1d18da9075fa6bbffe`
- `ignaciosgithub/aisysteminformer`
  - Local path: `AuditCode_clones\aisysteminformer`
  - HEAD: `17ef9570b3af989286ab474b62d83ea20da02383`
- `python-discord/snekbox`
  - Local path: `AuditCode_clones\snekbox`
  - HEAD: `f420f0b7760915dfe26f233c086c80e4d719b0d6`
- `ignaciosgithub/aisnekbox`
  - Local path: `AuditCode_clones\aisnekbox`
  - HEAD: `26b054f866d3bb9e7b927b2c240376eaa96e21f7`

The `ai*` projects were treated as independent original implementations with similar goals, not forks or shared-commit derivatives.

## Method And Limits

- Primary method: static code review focused on security, auditability, sustainability, and performance.
- Lightweight verification: `python -m compileall -q` passed for `aisysteminformer` and `aisnekbox`.
- Full project builds, dependency installs, full tests, Windows driver builds, NsJail integration tests, and deployment tests were not run.
- All cloned worktrees were left clean.

## Category Winners

### System Informer vs aisysteminformer

| Aspect | Better Project | Rationale |
|---|---|---|
| Security | `aisysteminformer` | Much smaller attack surface: Python/`psutil`, no kernel driver, no privileged driver IPC, no committed signed driver/DLL artifacts. This is not feature-equivalent to System Informer. |
| Auditability | `aisysteminformer` | About 1,395 Python lines versus a very large native Windows codebase. Easier to inspect end to end. |
| Sustainability | `systeminformer` | More mature lifecycle: native build matrix, driver build, Prefast, CodeQL, SHA-pinned GitHub Actions. |
| Performance | `systeminformer` | Native Windows code and kernel-driver-backed telemetry should outperform Python/`psutil` polling on the target platform. |

### snekbox vs aisnekbox

| Aspect | Better Project | Rationale |
|---|---|---|
| Security | `aisnekbox`, narrowly | Stronger request shaping: path validation, executable allowlist, upload/input/output limits, concurrency backpressure, explicit NsJail config. It still has a serious symlink output-read issue. |
| Auditability | `aisnekbox` | Smaller, typed, centralized settings, clear `SECURITY.md`/`DESIGN.md`, and focused tests around command construction and limits. |
| Sustainability | `snekbox` | More mature production posture: production/stable classifier, broader workflows/tests, simpler long-lived Falcon/Gunicorn service model. |
| Performance | `snekbox` | Lower-overhead Falcon/Gunicorn stack and tmpfs-backed MemFS design should be faster under load. `aisnekbox` has better explicit backpressure. |

## Key Findings

### System Informer

1. Medium: kernel dynamic-data activation is reachable from a low-state driver message handler.
   - Handler table: `KSystemInformer\comms_handlers.c:117`
   - Handler implementation: `KSystemInformer\comms_handlers.c:1339`
   - User-controlled dynamic data and signature buffers are allocated and copied before verification: `KSystemInformer\dyndata.c:431`, `KSystemInformer\dyndata.c:438`, `KSystemInformer\dyndata.c:447`
   - Impact: local low-state callers can force kernel allocations proportional to supplied lengths before signature validation. This is a privileged-driver availability and hardening concern.

2. Medium: signed driver/DLL/PDB artifacts are explicitly unignored.
   - `.gitignore:164` through `.gitignore:167`
   - Impact: committed binaries reduce source auditability and increase supply-chain review burden.

3. Positive: strong mature CI/security scanning.
   - Driver CodeQL workflow: `.github\workflows\scan.yml:43`
   - Windows driver query pack: `.github\workflows\scan.yml:61`
   - Driver build/Prefast: `.github\workflows\msbuild.yml:158`
   - SHA-pinned actions are used in major workflows.

### aisysteminformer

1. Security positive: greatly reduced attack surface compared with System Informer.
   - Core collection is built on `psutil`: `README.md:12`, `pyproject.toml:24`
   - No kernel driver, no service installation path, no custom privileged IPC.

2. Medium/low: Linux service control should harden service names.
   - `systemctl` invocation: `src\aisysteminformer\core\services.py:149`
   - Current call: `["systemctl", action, name]`
   - Recommended fix: validate unit names and/or pass `--` before the service name where supported.

3. Low: TUI process termination has no in-app confirmation.
   - Binding: `src\aisysteminformer\tui\app.py:218`
   - Direct terminate call: `src\aisysteminformer\tui\app.py:265`
   - Impact: accidental keypress can terminate the selected process.

4. Sustainability/auditability positive: small typed codebase with basic CI.
   - Ruff/mypy/pytest config: `pyproject.toml:46`, `pyproject.toml:55`, `pyproject.toml:65`
   - CI checks: `.github\workflows\ci.yml:25` through `.github\workflows\ci.yml:30`
   - Gap: GitHub Actions are tag-pinned, not SHA-pinned.

### snekbox

1. High: returned-file collection follows symlinks.
   - Symlink-following comment and stat: `snekbox\snekio\memfs.py:156` through `snekbox\snekio\memfs.py:159`
   - File read: `snekbox\snekio\attachment.py:81`
   - Impact: sandboxed code can potentially create symlink outputs that cause the supervisor to read files outside the intended sandbox output tree.

2. Medium/high: request file content is decoded before sandbox limits apply.
   - Base64 decode: `snekbox\snekio\attachment.py:57`
   - Impact: large incoming file content can pressure API memory before NsJail or MemFS limits are effective.

3. Medium: deployment example uses a privileged mutable image and hostPath.
   - Mutable image tag and pull policy: `deployment.yaml:18`, `deployment.yaml:19`, `deployment.yaml:28`, `deployment.yaml:29`
   - Privileged container: `deployment.yaml:33`
   - Host path volume: `deployment.yaml:39`
   - Impact: high operational blast radius if this example is used directly.

4. Security hardening gap: arbitrary executable paths are accepted if they exist, are files, and have execute bits.
   - `snekbox\api\resources\eval.py:128` through `snekbox\api\resources\eval.py:139`
   - Impact: broader execution surface than an explicit interpreter allowlist.

5. Sustainability positive: mature production signals.
   - Production/stable classifier: `pyproject.toml:13`
   - Multiple CI, deploy, lint, test, and integration-related workflows/tests exist.

### aisnekbox

1. High: returned-file collection follows symlinks and reads before truncation.
   - Collector: `aisnekbox\sandbox.py:266`
   - Metadata read follows symlinks: `aisnekbox\sandbox.py:277`
   - Full file read before truncation: `aisnekbox\sandbox.py:286` through `aisnekbox\sandbox.py:290`
   - Impact: same class as the original `snekbox` symlink issue; also allows supervisor memory pressure from large output targets.

2. Medium: request body cap depends only on `Content-Length`.
   - `aisnekbox\api\app.py:71` through `aisnekbox\api\app.py:88`
   - Impact: missing or chunked `Content-Length` can bypass the early body-size check unless the ASGI server or proxy enforces its own limit.

3. Security positive: executable allowlist.
   - Allowlist setting: `aisnekbox\config.py:47`
   - Enforcement: `aisnekbox\sandbox.py:67` through `aisnekbox\sandbox.py:72`
   - This is a meaningful improvement over `snekbox` accepting arbitrary executable paths.

4. Security positive: centralized resource limits and request shaping.
   - Input size: `aisnekbox\config.py:81`
   - Output file count and size: `aisnekbox\config.py:86` through `aisnekbox\config.py:90`
   - Total upload size: `aisnekbox\config.py:92`
   - Request body size: `aisnekbox\config.py:98`
   - Concurrency: `aisnekbox\config.py:108`

5. Security positive: bounded concurrency/backpressure.
   - Semaphore: `aisnekbox\concurrency.py:28`
   - Non-blocking acquire: `aisnekbox\concurrency.py:42`

6. Security positive: explicit NsJail policy.
   - Seccomp policy: `config\nsjail.cfg:52`
   - Process limit: `config\nsjail.cfg:75`
   - Network namespace: `config\nsjail.cfg:83`
   - Proc disabled: `config\nsjail.cfg:104`

7. Operational risk: container still runs privileged.
   - Docker Compose: `docker-compose.yml:9`
   - Design note recommends scoping down capabilities: `DESIGN.md:80`

8. Auditability positive: small typed service with docs and coverage gate.
   - Strict mypy and Ruff config: `pyproject.toml`
   - Coverage gate in CI: `.github\workflows\main.yaml:42`
   - Design/test strategy: `DESIGN.md:69` through `DESIGN.md:74`

## Priority Recommendations

1. Fix symlink output collection in both sandbox projects.
   - Do not follow symlinks when collecting returned files.
   - Resolve each candidate and require it to stay inside the work/output directory.
   - Open files with no-follow semantics where available.
   - Enforce file-size and total-response-size limits before or during reads, not after full reads.

2. Add request body enforcement below the framework layer for `aisnekbox`.
   - Configure ASGI server/proxy body limits.
   - Add streaming/body-size middleware that counts bytes even when `Content-Length` is absent.

3. Harden `aisysteminformer` service control.
   - Validate unit/service names.
   - Insert `--` before user-controlled unit names where supported.
   - Add tests for names beginning with `-`.

4. Add confirmation to destructive TUI actions in `aisysteminformer`.
   - Confirm before terminating a selected process.
   - Consider requiring force-kill confirmation separately.

5. Reduce deployment blast radius for both sandbox projects.
   - Avoid mutable image tags.
   - Avoid hostPath unless required.
   - Scope privileged/capabilities as tightly as possible.

6. Improve supply-chain auditability in the smaller projects.
   - SHA-pin GitHub Actions.
   - Consider lockfiles or reproducible dependency strategy.

