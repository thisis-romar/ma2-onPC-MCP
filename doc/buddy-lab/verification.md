---
title: Buddy Lab verification plan
version: 1.0.0
last_updated: 2026-12-21T19:43:21Z
---

# Buddy Lab verification plan

Baseline commit `105c1dd1a4e771eeb821577ffad1da5d7f2676e1`. This review describes implementation and evidence as separate states. The portable target is Linux with a deterministic fake on isolated loopback. The Windows target is a future, separately approved read-only validation against a disposable offline show. Every result records the commit, surface, target type, command, observed outcome, and any missing coverage.

## Coverage by surface

| Surface | Existing evidence on main | Review acceptance and gap |
| --- | --- | --- |
| Python launcher and MCP stdio | [Project script](../../pyproject.toml) maps to `src.server:main`. [Server](../../src/server.py) defaults to stdio. [Transport tests](../../tests/test_transport.py) mock the MCP runner and cover transport choice and invalid configuration. | Launch the actual module through stdio, initialize a client session, list tools, and call one harmless Community read through a real socket backed by the fake. Record the module launch separately from a packaged-launcher check. |
| Community read and command builders | [Community tools](../../src/tools_community.py) and [tool tests](../../tests/test_tools.py) cover parsing and filtering with a mocked Telnet client. Some unrelated cases in that file require access-controlled source. | Assert the MCP result and the exact fake-side command transcript. A passing synthetic response covers the selected path only. |
| Telnet and sessions | [Telnet tests](../../tests/test_telnet_client.py) mock connection, login, and circuit behavior. [Session manager tests](../../tests/test_session_manager.py) exercise caching, reconnect, eviction, and cleanup using substitutes. | Test TCP and CRLF framing on loopback. Add fake-side scenarios for a refused or closed connection, delayed or fragmented response, and command rejection. Vendor prompt, Telnet negotiation, and timing compatibility require separate evidence. |
| Scope, MA2 rights and license tiers | [Conftest](../../tests/conftest.py) enables test overrides globally. [Scope](../../tests/test_auth.py), [rights](../../tests/test_ma2_rights.py), and [license](../../tests/test_license.py) tests exercise enforcement by opting out as needed. | Run the clean stdio smoke with the minimal read scope and normal enforcement. Assert denial of a disallowed call before any console command. No Windows or MA entitlement conclusion follows from these tests. |
| Versioned skills | [Registry tests](../../tests/test_skill.py) cover schema, temp storage, version bumps, lineage, and filesystem loading. [Markdown discipline tests](../../tests/test_md_version_discipline.py) cover metadata and version progression. | Check a known skill fixture stays readable and versioned. Runtime skill selection and client approval behavior are separate tests. |
| VS Code provider | [Provider](../../vscode-mcp-provider/src/extension.ts) declares a stdio server using the same module and [package scripts](../../vscode-mcp-provider/package.json) expose a compile target. | Compile with existing dependencies, then manually confirm registration and the same fake-backed read from the editor. Record compile, activation and read individually. Exclude the separate time provider from the offline exercise. |
| Baseline CI | [Tests workflow](../../.github/workflows/test.yml) runs Ruff and non-live pytest on Ubuntu in eligible contexts. Type checking is advisory. The job expects a maintainer checkout with access-controlled source. | Record actual CI check and job status. A skipped job is recorded as skipped. Take a focused public-suite run as partial evidence only. |
| Windows grandMA2 onPC | [Live integration file](../../tests/test_live_integration.py) has opt-in tests. Some live cases change navigation, selection, playback or show state. | Future one-shot read on an approved offline disposable show. The test file's markers alone are insufficient as a Windows monitoring allowlist. |
| Browser remote view, WebGL replay and MA 3D | No coverage established by the Buddy non-live suites above. | Optional separate lanes. Check view-only input denial and disconnection in the remote view, and synthetic trace fidelity in WebGL. MA 3D integration is outside Buddy/Telnet acceptance. |

## Existing non-live checks

Run from the repository root with Python 3.12 and dependencies already provisioned. Use a clean checkout/environment with no `.env` pointing at a real endpoint, no usable external credentials, and no route to a console. The offline option applies to dependency resolution. Enforce runtime isolation separately with an egress-restricted execution environment.

Use this proposed focused baseline for a public checkout. Confirm collection before relying on the selection.

```bash
uv run --offline --no-sync python -m pytest -p no:cacheprovider -q \
  -m 'not live and not destructive' \
  tests/test_transport.py tests/test_telnet_client.py tests/test_session_manager.py \
  tests/test_info.py tests/test_auth.py tests/test_license.py tests/test_skill.py \
  tests/test_md_version_discipline.py
```

Run the full suite in an authorized maintainer checkout with its dependencies and the expected source already present.

```bash
uv run --offline --no-sync ruff check src/ tests/ rag/
uv run --offline --no-sync python -m pytest tests/ -v --tb=short \
  -m 'not live and not destructive' --maxfail=50
```

For a preprovisioned VS Code validation environment, run `npm --prefix vscode-mcp-provider run compile` with dependencies already present. Record compilation separately from the editor registration and read test.

The baseline suite invocation in the review shell stopped before collection because pytest was unavailable in the selected Python interpreter. The system interpreter also lacked pytest. No packages were added for this check. Source inspection establishes the coverage inventory, while suite results require a provisioned environment.

## Portable Linux acceptance

| ID | Scenario | Pass evidence |
| --- | --- | --- |
| L1 | Fake endpoint binds an ephemeral TCP port on `127.0.0.1` and signals readiness before MCP starts. | Assert the socket bind address and port. The child environment specifies `GMA_TRANSPORT=stdio`, `GMA_HOST=127.0.0.1` and that port. Prefix each run with a clean temporary state directory and synthetic credentials. |
| L2 | Client starts `python -m src.server`, initializes MCP, lists tools, and sends `list_system_variables` with `{"filter_prefix":"VERSION"}` under `gma2:discover` scope. | Initialization completes, the selected tool is present, and the parsed variables contain only the expected synthetic version, with `variable_count` equal to one even though the fake also returns an unrelated variable. The fake observes exactly one `ListVar` after its synthetic login exchange. Capture only command classes and sanitized fixture values. |
| L3 | The fake receives an unexpected command, and the caller requests an unknown tool or a tool forbidden at the granted scope. | The fake rejects every unexpected line and fails the test. Requests denied at the MCP layer emit zero console command lines. Use a fresh fake per case and distinguish MCP protocol errors from JSON errors carried by a tool result. |
| L4 | The fake closes the connection, withholds a reply, or splits a canonical reply across chunks. Test each case independently, with deadlines and fixed fixture content. | EOF and timeout are visible outcomes and cannot be accepted as a successful read with an empty payload. A supported split frame produces the canonical result. Any existing ambiguous behavior is recorded as a regression to address before declaring the harness complete. |
| L5 | Repeat a clean run and stop the client in both normal and timeout cases. | The normalized transcript and result match across successful runs. Client process, fake socket and temporary state are cleaned up. Logs use stderr and the protocol stream parses cleanly. |
| L6 | Start with a non-loopback host or a port that the fake never announced. | Harness aborts before spawning the server or attempting a network connection. Never use a real endpoint to exercise this failure case. |

Implement these tests around a fixed fake-side handshake and exact command allowlist, using the real subprocess and the real Telnet client. Choose deterministic replies and bounded deadlines longer than expected login and response delays. Separate protocol-invalid, transport-failed, and valid-but-empty reads. Keep the single-read smoke under the default 30-second session keepalive interval. Disable telemetry or place it in temporary storage for the harness, and ensure recorded output excludes login lines. Report the exact smoke command and successful assertions alongside the review artifacts.

## Future Windows acceptance

1. Wait for evidence that the Windows license and host gate is satisfied. Record the approved Windows and onPC versions, the disposable show baseline, the authorized test window, and the approved network path in the private run record.
2. Preflight the restricted command reader with the Linux fake. TCP 30001 is receive-only and is never used for a query. Require a positive allowlist for the exact read, a restricted console account, and zero Telnet commands for denied calls. Verify the reader fails closed on scope mismatch, unavailable endpoint, ambiguous response, or a mismatched show baseline.
3. On the approved offline host, run one reviewed read on TCP 30000 with normal scope, rights and licensing enforcement. Compare the returned VERSION value with the approved build recorded before the run. The prefix filter applies to parsed variables. The raw response can contain other variables and stays out of logs and public evidence. Compare observable show state before and after with no save or other state-changing validation commands.
4. End the session and record the observed result, user-visible side effects, and cleanup. Admit only sanitized outcomes to public docs. The broad live suite, app UI remote control, show changes and output control are outside this acceptance.
