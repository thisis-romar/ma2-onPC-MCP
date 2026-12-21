---
title: GrandPA2-Buddy lab implementation specification
description: An isolated MCP read on Linux and the conditions for a separate Windows check
version: 1.0.0
created: 2026-12-21T19:43:00Z
last_updated: 2026-12-21T19:43:00Z
---

# GrandPA2-Buddy lab implementation specification

[Architecture](architecture.svg) · [Editable diagram](architecture.mmd) · [Platform requirements and sources](platform.md) · [Verification plan](verification.md)

**First deliverable** — Prove that a local MCP client can start Buddy, discover a community tool, request the version once and receive a value supplied by a deterministic fake. Run the whole exchange in one isolated Linux environment. Keep Windows qualification independent so a blocked licensing decision cannot interrupt ordinary development.

This is a design for review. The baseline is public `main` at `105c1dd1a4e771eeb821577ffad1da5d7f2676e1`. The proposed runner, fixtures, jobs and future environments are implementation work. A successful test of the public server against a fake supports only the exact path exercised.

## Decisions at the current boundary

| Surface | Evidence and limits |
| --- | --- |
| Launch | [Project metadata](../../pyproject.toml) declares Python ≥3.12 and maps `grandpa2-buddy` to [`src.server:main`](../../src/server.py). The module and installed launcher enter the same server. Packaging and launcher availability require their own check. There is no separate operations CLI in this path. |
| Client | The [VS Code provider](../../vscode-mcp-provider/src/extension.ts) registers a stdio definition using `uv run python -m src.server`. It does not implement Telnet. A subprocess test leaves editor activation and workspace discovery unverified. |
| Server | FastMCP defaults to stdio. The lab excludes optional network transports. [Community tools](../../src/tools_community.py) register on import. Optional modules affect the catalog, so check the named tool and its schema instead of assuming a fixed count. |
| Policy and I/O | [Scope checks](../../src/auth.py) use local configuration. [Server core](../../src/server_core.py) checks tiers and [inferred rights](../../src/rights.py) before a tool opens a pooled [session](../../src/session_manager.py). The async [Telnet client](../../src/telnet_client.py) uses `telnetlib3`. Inferred rights cannot establish the actual console account's privileges. |
| Skills | [Versioned playbooks](../../src/skill.py), [checked-in instructions](../../.claude/skills/) and the `ma2://skills/{skill_id}` resource are separate from the read. A tool result does not establish skill selection, execution or approval. |
| CI | The [Tests workflow](../../.github/workflows/test.yml) uses Ubuntu, Python 3.12, uv, Ruff, an advisory mypy step and pytest with `-m "not live"`. Its full job expects an authorized recursive checkout. [Test fixtures](../../tests/conftest.py) relax policy for unit tests. Keep that process separate from acceptance testing. |

No Rust binary, hosted chat connector, cloud endpoint, MA 3D runtime or live console is required for this design.

## Proposed Linux implementation

### Execution boundary

Use one unprivileged job per case. A disposable Linux sandbox, a rootless container or an equivalent CI runner is suitable **only if** it provides isolated loopback, denies external traffic and exposes no host services. The driver, Buddy and fake share that network namespace. Separate service containers commonly have different loopbacks. Publishing a port or switching to host networking would defeat the isolation goal.

1. Select a reviewed source revision and a prepared Python 3.12 environment matching [the lockfile](../../uv.lock). Record the source revision, lockfile digest and runtime versions. Verify availability offline. Missing dependencies block the check. Never fetch them as a side effect of launching the test.
2. Provide clean source, an empty temporary home, isolated caches and disposable writable storage for [agent memory](../../src/agent_memory.py) under `rag/store`. Keep source read-only where possible. A clean disposable copy also works. Exclude existing databases, workspace secrets, dotenv files in search paths, host sockets and developer profiles.
3. Require runner evidence of loopback-only networking, with no publish rules, external routes, forwarded ports or shared host network. Check before launching the client. Binding to loopback alone limits inbound access but cannot prevent outbound traffic. Report insufficient isolation as blocked.
4. Launch the fake on IPv4 `127.0.0.1` with port zero. Obtain the assigned port from the still-open listening socket, signal readiness locally, then spawn Buddy. Reject any caller-supplied endpoint. This avoids a race between probing a free port and binding it.
5. Build the child environment from an allowlist **before Python imports**. Server core reads configuration at import time and the server also loads dotenv. Supply only the necessary runtime paths and locale, temporary directories, offline/no-sync uv settings and the fields below. Never inherit test policy overrides, plug-in settings or user configuration.

| Child setting | Contract |
| --- | --- |
| `GMA_TRANSPORT` | `stdio`. Reserve stdout for MCP frames and drain bounded stderr privately. |
| `GMA_HOST`, `GMA_PORT` | Numeric IPv4 loopback and the bound listener's actual port. No hostname resolution, discovery, fallback or public listener. |
| `GMA_USER`, `GMA_PASSWORD` | Generate disposable synthetic values for each run. Supply directly to child and fake in memory. Never print or persist either value. |
| `GMA_SCOPE`, `GMA_LICENSE_TIER` | Only `gma2:discover` and `community`. Keep all authorization, rights and license checks active. |
| `GMA_SAFETY_LEVEL`, `GMA_TELEMETRY` | `read-only` and `0`. The former guards raw commands in the current code. Enforce the single allowed tool independently in the driver and the permitted wire sequence independently in the fake. |

### Container contract

Use a prepared, digest-pinned Linux image for the target CPU and Python ABI. Build inputs are an allowlist of runtime sources, the public test selection, synthetic fixtures, the lockfile and the matching offline dependency set. Keep the image separate from the source repository. Do not include workstation state, optional private modules, show data, desktop software, real endpoint settings, device mounts or host credentials. A maintainer job with authorized dependencies must use its own restricted artifacts and cache.

Run as a non-root UID with a read-only root filesystem, no added capabilities, no published ports, no device pass-through and no external network. Supply a size-limited temporary filesystem for working state. Use a single foreground driver as the job entry point. It owns the listener, child process, signal handling and final result. Start no service daemon. Run dependencies from the prepared environment and disable package synchronization. The same driver can run under another Linux sandbox if it passes the same isolation checks.

| Proposed review artifact | Responsibility |
| --- | --- |
| `tests/lab/driver.py` | Check isolation and profile, start and stop processes, frame JSON-RPC, enforce deadlines. |
| `tests/lab/fake.py` | Own one loopback listener and the small login/read/close state machine. Never dial out or proxy traffic. |
| `tests/lab/fixtures/version-v1.json` | Pin the exact expected request, response lines, delimiters and parsed value. Keep login material out of the fixture. |
| `tests/lab/test_contract.py` | Exercise the positive transaction and each negative case separately with independent state. |
| `result.json` | Write one sanitized job record to the designated output directory. Exit 0 for all required assertions, 1 for a mismatch and 2 for a blocked precondition. Treat both nonzero codes as non-passing. |

These are proposed names and exit codes. No image, driver or CI job ships in this review.

### One transaction

Implement a test-only driver, a small stateful fake and a result validator outside the production package. Start the real module from the project root with the provider's command in a prepared offline environment. If a test invokes the prepared interpreter directly as `python -m src.server`, record that distinction. A direct import or mocked client skips the launch and transport boundary.

| Phase | Driver and peer contract | Failure condition |
| --- | --- | --- |
| Initialize | Open private pipes. Negotiate MCP `initialize`, send `notifications/initialized`, then inspect `tools/list`, following bounded pagination if needed. Require `list_system_variables` with a string-compatible `filter_prefix`. | Invalid framing, stalled negotiation, missing tool or Telnet application traffic during discovery. |
| Call | Send one `tools/call` with the fixed parameters below. Refuse arbitrary input, command strings, retries and additional calls. | Any different request or concurrent caller. |
| Login | The fake accepts a single client. Separate Telnet negotiation from CRLF-delimited application lines. Compare the first login to the synthetic pair in memory and acknowledge with a fixed synthetic line. | Extra connection, invalid login, missing terminator, unexpected command, empty line or overlong frame. Close without echoing input. |
| Read | Accept exactly one `ListVar`. Return a small fixed CRLF response with a synthetic version and an unrelated key. Keep the socket open for normal client shutdown. | Additional line, wrong order, incomplete response or deadline exceeded. No catch-all success response. |
| Validate | Match the MCP response ID, check protocol and tool errors, then decode the JSON payload. Require one parsed variable with the exact synthetic value and no unrelated key. Match the peer's independent event counters. | A successful RPC containing `blocked`, an error, empty variables, a mismatched value or unexplained traffic fails. |
| Close | Close stdin, wait for normal child exit and peer EOF, then release sockets and delete disposable state on every path. | A forced kill, leaked process, extra traffic or failed cleanup prevents a pass. |

Fixed tool parameters for the driver

```json
{"name":"list_system_variables","arguments":{"filter_prefix":"VERSION"}}
```

Example synthetic payload after login, with each line terminated by CRLF

```text
$Global : $VERSION = LAB-01
$Global : $OTHER = OMIT
```

The expected parsed map for that fixture is `{"$VERSION":"LAB-01"}` and `variable_count` must equal 1. The server sends the full `ListVar` query. Filtering happens in the parser and **`raw_response` remains unfiltered**. Compare the fixture locally, discard the payload and never forward the tool result to an external service.

Proposed initial bounds are 4 KiB per fake input line, 10 seconds for the call and 20 seconds from process launch through normal exit. Allow a further two seconds for forced cleanup after failure. Use a monotonic clock and fail closed on timeout. The current session manager sends an empty keepalive after 30 seconds, and client login only checks for a response with its return value ignored by the session manager. Independent peer observations catch silent failures that a successful MCP exchange can conceal. A timeout must never trigger a second call.

### CI, evidence and recovery

- **Public job.** Run an explicit list of public non-live test files under pytest, excluding live and destructive markers. Select before collection because imports can require optional code. Record selected, executed, skipped and failed counts. Fail an empty selection. Resolve reusable public/full selection under [#69](https://github.com/thisis-romar/ma2-onPC-MCP/issues/69).
- **Acceptance job.** Run the isolated transaction in a fresh process outside pytest's automatic fixtures. Repeat with fresh state and compare normalized read results. Keep timing, ephemeral ports and generated values out of deterministic comparisons. Run failure cases separately as specified in the [verification plan](verification.md).
- **Maintainer job.** Preserve the existing authorized non-live suite as independent evidence. A missing checkout blocks that job alone. Do not silently stub modules or report the public subset as the full suite.
- **Result contract.** Emit one sanitized record per case with revision, runtime, lock digest, case and fixture version, launcher, scope profile, isolation verdict, call and peer counts, expected-value match, elapsed time, cleanup verdict, outcome and a fixed reason code. Derive this record from allowlisted fields. Drop raw frames, logs, session identifiers and environment dumps even on failure.
- **Recovery.** On cancellation, malformed output or unexpected traffic, stop issuing requests, close both ends and reap the child process group. Discard the sandbox. Preserve only sanitized evidence. Reproduce in a new run against the same revision. On a known explicit disconnect, test reacquisition of a fresh session separately. For unexpected peer EOF, assert that stale connection markers cannot be mistaken for a usable session and never replay the command automatically. The proposed harness adds no production switch or persistent listener to roll back.

## Windows and visual review

**Separate future approval.** Follow [the platform review](platform.md) and [existing compatibility plan](../ma2-onpc-version-compatibility-plan.md). [#70](https://github.com/thisis-romar/ma2-onPC-MCP/issues/70) tracks permission for cloned environments or a verified physical restore workflow. Leave this lane blocked until the applicable license decision, host approval, build provenance, clean restore path and test scope are documented. Neither a Linux pass nor a physical fallback grants permission to provision a machine.

Use a previously approved private Windows host and a disposable offline show with physical output and production networks disconnected. Keep Buddy and onPC together on the host. Authorize a single version read only if a least-privilege account, an independent command restriction and local handling of the complete reply have been verified.

Before connecting to TCP 30000, exercise the restriction against the fake. Require an outbound guard at the Telnet write boundary. It must allow exactly one locally supplied login followed by one literal `ListVar` after positive authentication. Reject every other line before transmission, including a keepalive, retry, embedded line break or combined command. The baseline login method cannot establish this authentication condition alone. If the guard or authentication evidence is missing, leave the run blocked. Compare the returned version with the expected exact build, terminate on mismatch and discard the run state. Exclude show writes, playback, patching, broad live-suite invocation, installs and entitlement changes.

| Optional surface | Purpose and boundary |
| --- | --- |
| Passive monitor | Observe the read-only TCP 30001 stream locally. Do not send login, queries or keepalives to it. An authorized query requires the distinct command endpoint. If only passive observation is approved, skip the query. |
| Browser view | An independently approved, authenticated, view-only display of the actual Windows application. Disable control, clipboard and file transfer. Keep Telnet private. Skip viewing if isolation cannot be preserved. |
| WebGL replay | Render synthetic, versioned events offline. Label the result as a simulation, with no console transport, feedback path or claim of onPC rendering fidelity. |
| MA 3D | A separate session participant using MA-Net. Session, graphics and output checks need their own scope and evidence. Buddy's Telnet read has no dependency on this application. |

## Delivery milestones

| Milestone | Exit evidence |
| --- | --- |
| 1 · Review | Diagram, source links, policy boundaries and test cases agree at a pinned baseline. No runtime behavior changes. |
| 2 · Linux | Public subset collects cleanly. The real stdio transaction passes repeatably in isolated local and CI environments. Negative controls fail for the intended reasons. Cleanup and redaction checks pass. |
| 3 · Windows decision | Record the permitted workflow and date under #70. If authorized separately, retain evidence for one scoped read on one exact build. Report blocked or untested surfaces explicitly. |
| 4 · Wider qualification | [#71](https://github.com/thisis-romar/ma2-onPC-MCP/issues/71) owns the compatibility harness and three-version pilot. [#72](https://github.com/thisis-romar/ma2-onPC-MCP/issues/72) tracks the 35-build matrix after the gate and pilot. This design supplies no qualification results for those rows. |
