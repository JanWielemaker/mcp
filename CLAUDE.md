# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A pure-Prolog SWI-Prolog pack (`pack.pl`, requires SWI-Prolog >= 10.1.11) implementing a
Model Context Protocol (MCP, revision **2024-11-05**) server framework, plus ready-made
server modules for LLM-assisted Prolog development. It builds on `library(json_rpc_server)`,
`library(json_rpc_common)` and `library(json_schema)` from SWI-Prolog itself.

Code is loaded as `library(mcp/...)`, which resolves because the pack is attached (in the
developer setup `~/.local/share/swi-prolog/pack/mcp` is a symlink to this checkout). Nothing
to compile; `make install` is a no-op.

## Commands

```sh
make check                    # all PLUnit suites (tests/test_*.pl), one swipl process each
make -j8 check                # suites are independent, parallel-safe
make test_git                 # a single suite (target name = file basename)
swipl -g 'test_mcp,halt' -t 'halt(1)' tests/test_mcp.pl   # same, by hand
swipl -g 'run_tests(mcp:initialize),halt' tests/test_mcp.pl  # single test (unit:test)
make check SWIPL_FLAGS=-Dmcp_test_swipl_devel_root=/path/to/swipl-devel
```

Each suite file exports a 0-arity predicate named after the file that calls `run_tests/1`.
`tests/test_utils.pl` is a shared helper module (not a suite): `dispatch/2` runs
`mcp_dispatch/3` on a request dict and decodes the JSON reply; `tool_call/3` does a
`tools/call` and returns the single text item. Tests drive the dispatcher in-process; no
transport is involved. `test_source`/`test_git` need a swipl-devel checkout (default
`~/src/swipl-devel`) and skip themselves if it is absent.

Running servers: `swipl examples/prolog_help.pl` (stdio, full suite),
`swipl examples/prolog_help_http.pl` (HTTP on localhost:8080), or `swipl app/mcp.pl
[--no-target] [--devel]` (the pack's app; loads `examples/prolog_help.pl`; flags map to the
Prolog flags `mcp_target`/`mcp_devel`, which conditionally include `target_toplevel` and
`dev_reload`). Set `SWIPL_MCP_LOG=/path/file` to log incoming requests and target I/O.
`docker/` holds the production recipe (`examples/swipl_help_public.pl`, read-only modules
only, behind `http_unix_daemon` on port 3410).

## Architecture

- **`prolog/mcp/server.pl`** — the core. Declaration directives `mcp_tool/3`,
  `mcp_resource/3`, `mcp_resource_template/3`, `mcp_prompt/3`, `mcp_server_info/1` record
  entries in global registries (`tool/4`, `resource/4`, ... — dynamic *and multifile*, keyed
  by declaring module) so several server modules compose into one client-facing server.
  Tool schemas are compiled with `json_compile_schema/3` at declaration time.
  `mcp_dispatch/3` routes a decoded JSON-RPC request to `lifecycle.pl` (initialize),
  `tools.pl`, `resources.pl` or `prompts.pl`. `mcp_notify/2` sends server-initiated
  notifications via the stream set by the transport (`mcp_set_rpc_stream/1`).
- **Tool handler contract** — `mcp_tool(Name, Desc, Schema)` binds to `Name(+ArgsDict,
  -Result)` in the declaring module. Result is a string (wrapped as text), a content dict, or a
  list of content items (`content.pl`). Exceptions become a result with `isError:true` (so
  the LLM can recover); schema-validation failures become JSON-RPC `-32602`.
- **Transports** — `stdio.pl` (`mcp_stdio_run/0`): newline-delimited JSON-RPC; it captures
  the real stdout and rebinds `user_output` (and possibly `user_error`) to null streams, so
  never write to stdout from tool code — return content instead, or use `mcp_log/2`.
  `http.pl`: POST for requests (reply as `application/json`; notifications-only POSTs get
  202), GET SSE stream for notifications, sessions keyed by `Mcp-Session-Id`.
- **`messages.pl`** — `run_collect_messages/3,4` captures `print_message/2` warnings/errors
  from a goal (e.g. `make/0`, xref) so tools can report them instead of printing.
- **`prolog/mcp/servers/*.pl`** — independent server modules (`prolog_help`, `source`,
  `git`, `swipl_kernel`, `target_toplevel`, `dev_reload`) that each just declare tools.
  `git` reuses `source`'s roots (`mcp_server_source:source_root/2` multifile, plus the
  `mcp_source:swipl_devel_root` setting); paths are verified to stay inside a root.
  `swipl_kernel` uses setting `mcp_swipl_kernel:c_source_root`.
- **Target toplevel** — `servers/target_toplevel.pl` spawns child `swipl` processes
  (named targets, `target_proc/5`) loaded with `target_toplevel/mcp_target.pl`. The child
  hooks `message_hook/3` and the prompt to emit structured events framed as
  `SOH(0x01) <one-line JSON with "k" field> ETX(0x03)` interleaved with plain output;
  `target_toplevel/parser.pl` (`drain_until_prompt/3`) demultiplexes the child's stdout up
  to the next prompt event. Profiling/coverage run in the child (`mcp_profile/2`,
  `mcp_coverage/3`) so the server process is not contaminated.

## Conventions

- Source files carry the SWI-Prolog BSD-2 license header and PlDoc (`%!`) comments.
- Commit messages use the SWI-Prolog prefixes (`ADDED:`, `FIXED:`, `MODIFIED:`, ...).
- When adding a server module or tool, update the tool tables in `README.md`.
