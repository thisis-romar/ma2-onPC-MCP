---
title: GrandPA2-Buddy lab review
version: 1.0.0
last_updated: 2026-12-21T19:51:00Z
---

# GrandPA2-Buddy lab review

![Architecture showing the isolated Linux read, a gated Windows host and three independent optional views](architecture.svg)

[Editable Mermaid architecture](architecture.mmd) · [Full-size SVG](architecture.svg) · [Animated SVG walkthrough and source](walkthrough.svg)

**Review decision.** Start with the public Python service and a deterministic peer on isolated Linux loopback. A local MCP client can exercise the protocol and response parser without a Windows host. Leave Windows execution behind [the license and host decision](https://github.com/thisis-romar/ma2-onPC-MCP/issues/70).

![Sequence from MCP initialization through one ListVar call and clean shutdown](read.svg)

[Editable Mermaid sequence](read.mmd) · [Full-size sequence](read.svg)

## Read the specification

1. [Implementation and decisions](design.md) covers the process boundary, container contents, environment contract, one-shot exchange, failure handling, CI jobs and milestones.
2. [Platform and interface evidence](platform.md) maps source files and vendor documentation to the proposed design.
3. [Verification plan](verification.md) identifies coverage by surface, repeatable checks, failure cases and the separate Windows gate.

The diagrams describe a target architecture. The SVGs are hand-laid-out views of the adjacent Mermaid sources. Keep node labels, flow direction and approval boundaries in sync when editing. No production service, test harness, container or workflow changes are included.

## What ran

The review used the public checkout at `105c1dd1a4e771eeb821577ffad1da5d7f2676e1` with Python 3.12.14 and MCP 1.29.0. These are observations from a temporary local test setup.

| Check | Result and limit |
| --- | --- |
| MCP startup and discovery | Two positive runs of `python -m src.server` initialized over stdio, negotiated protocol `2025-06-18`, listed 32 tools in this checkout and exited normally. The catalog count is an observation, not a compatibility target. Startup also reported a skipped graph skill sync due to an unexpected `known_tools` argument. Skill sync remains unverified. |
| One scoped read per run | With `gma2:discover`, the fixture observed a synthetic login, exactly one `ListVar` and EOF. Both runs returned only `$VERSION = LAB-01` in the parsed map. The unfiltered raw field contained the second synthetic variable. Never publish a real raw reply. |
| Missing discovery scope | A separate request without that scope returned a denial. The fake observed zero TCP connections. |
| Explicit reconnect | A separate session-manager probe reused a connected session, disconnected it explicitly, reacquired a fresh client and released it. Unexpected peer loss, retries and fragmented replies need their own tests. |
| Non-live checks | Direct invocation of all 36 command-builder test methods in [test_info.py](../../tests/test_info.py) passed. Local pytest collection was blocked by missing pytest. Full CI also requires authorized dependency checkout. |
| Remaining boundaries | This probe used the real server, tool, session manager, Buddy client and a TCP socket on IPv4 loopback. A temporary text-stream adapter stood in for missing `telnetlib3`. It restricted Python connections to the fixture. Telnet negotiation, namespace-level isolation, the installed launcher, VS Code activation, real onPC and all visual integrations remain unverified. |

## Walkthrough

Open [walkthrough.svg](walkthrough.svg) directly in an SVG animation-capable browser. If a preview is static, download the source and open it locally. It plays once, silently, for 40 seconds. Reload to replay. For a motion-free alternative, read the two diagrams and the five steps below.

| Time | What to watch |
| --- | --- |
| 00–08 s | The client asks the Python MCP server for its tool catalog over stdio. |
| 08–16 s | The proposed Linux test sends one discovery request through scope, license and rights checks to the loopback fake. |
| 16–24 s | The parsed version is retained. The raw result still contains another field. |
| 24–32 s | The future Windows command reader needs explicit authorization. The System Monitor connection receives only. |
| 32–40 s | A remote desktop shows actual pixels. WebGL replays synthetic events. MA 3D participates in an MA-Net session. |

The animation is a standalone SVG with editable text and timed groups. All glyphs are original geometric drawings. No external assets or scripts are required. Font availability can change the layout. To revise a scene, edit its labeled group and adjust the absolute start times of its animations. Check the five holds at 4, 12, 20, 28 and 36 seconds and both sides of each transition.
