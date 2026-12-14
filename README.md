# G(E)A(L)L — Sovereign AI Agent Studio

100% local sovereign AI agent with Relate graph memory, Ada/SPARK formal verification, and QNX8 RTOS support.

## Use case

AI agents leak data to the cloud. For sensitive domains — industrial, medical, legal — this is unacceptable. G(E)A(L)L is a sovereign agent that runs entirely on local hardware: it dispatches tool calls written in Ada/SPARK (formally verified with GNATprove), runs inference on a local RTX 3070 (Gemma4 7.5B), and stores every agent interaction in a Relate graph so the agent can query its own history.

The relationships that matter:
- `Agent -[:HAS_TOOL]-> Tool` — which formally verified tools the agent can call
- `Agent -[:USES_MODEL]-> Model` — which local LLMs are available and on which hardware
- `Session -[:HAS_PROMPT]-> Prompt -[:GOT_RESPONSE]-> Response` — full interaction memory
- `Agent -[:PROTECTED_BY]-> Veil` — LATRATUS (no key leakage) + NON (no prompt injection)

## How it uses Relate

- **Mode:** single file
- **Why this mode:** one `.rl` file is easy to include in the repo, inspect without a server, and query with `relate query` — judges can verify the graph without installing anything beyond the `relate` binary
- **What the graph models:** agent identity, Ada/SPARK tools with formal proofs, available local LLMs with hardware mapping, session interaction history, and the Protective Veil security layer

```
User prompt → ARGON Router (Rust) → Tool dispatch (Ada/SPARK)
                     ↓
             Relate Graph Memory
             nodes: Agent, Tool, Model, Hardware, Session, Prompt, Response, Veil
             edges: HAS_TOOL, USES_MODEL, HOSTED_ON, HAS_PROMPT, GOT_RESPONSE, PROTECTED_BY
                     ↓
             Gemma4 7.5B / Qwen3-80B / DeepSeek R1
             (local hardware, RTX 3070, 100% private)
```

## Setup and run

**Prerequisites:** Node.js 20+, `relate` binary v1.6.0+

Install Relate:
```bash
curl -fsSL https://relate.app/install.sh | sh
# or: download from https://relate.app
```

Install and run:
```bash
npm install
npm run dev
```

Query the agent graph directly:
```bash
relate query --database data/geall-agent.rl "MATCH (n) RETURN labels(n)[0] AS type, count(n) AS count"
relate query --database data/geall-agent.rl "MATCH (a:Agent)-[:HAS_TOOL]->(t:Tool) RETURN a.name, t.name, t.lang"
relate query --database data/geall-agent.rl "MATCH (s:Session)-[:HAS_PROMPT]->(p)-[:GOT_RESPONSE]->(r) RETURN s.id, p.text, r.tool"
```

Serve the graph over MCP (for Claude Desktop or any MCP client):
```bash
relate serve --mcp stdio --database data/geall-agent.rl --read-only
```

REST API endpoints (once server is running on :3000):
```bash
curl http://localhost:3000/api/relate/graph    # full graph
curl http://localhost:3000/api/relate/tools    # Ada/SPARK tools
curl http://localhost:3000/api/relate/sessions # agent interaction history
```

Verify Ada/SPARK tools with GNATprove (Obelisk):
```bash
cd qnx_target
gnatprove -P qnx_spark.gpr -u qnx_neutrino_ipc_guard.adb --level=2 --report=statistics
# Expected: Success: all checks proved (26 checks)
```

## Where the data lives

`data/geall-agent.rl` — single Relate file, included in this repo.

Contains: 1 Agent node, 5 Tool nodes (Ada/SPARK verified), 3 Model nodes, 3 Hardware nodes, 2 Veil nodes, 2 Session examples with Prompt→Response chains.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│  GEALL CLI (Rust · geall_agent · --port flag)       │
│  Protective Veil: LATRATUS + NON                    │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│  ARGON Router (Rust · a19_core v0.4.23)             │
│  Tool dispatch · PJAY interlanguage · VeilContainer │
└──────┬───────────────┬───────────────────────────────┘
       │               │
┌──────▼──────┐  ┌─────▼──────────────────────────────┐
│  Relate     │  │  Ollama Inference                  │
│  Graph DB   │  │  gemma4:latest  (RTX 3070 8GB)     │
│  single-    │  │  qwen3-next-80b (NAS 152GB)        │
│  file .rl   │  │  deepseek-r1    (NAS ~100GB)       │
└─────────────┘  └────────────────────────────────────┘
```

## Ada/SPARK Tools (formally verified)

| Tool | Description | Verified |
|------|-------------|---------|
| `verify_standard_700` | Mint calculation: 12g Ag = 1 Pražský Groš, Standard 700 | ✅ GNATprove |
| `solve_avatar_kinematics` | 3D sign language avatar, 120Hz, 21 joints | ✅ GNATprove |
| `sparkdog_formal_audit` | Runs GNATprove on Ada/SPARK contracts | ✅ GNATprove |
| `pjay_babel_translate` | Translation via Q8_0 tensor core and PJAY interlanguage | ✅ GNATprove |
| `mcp_resource_read` | MCP protocol resource loader | ✅ GNATprove |

QNX 8 target: `qnx_target/` — formally proved QNX Neutrino IPC guard (26 checks, GNATprove 16.1.0 + CVC5).

## Demo

- **YouTube:** https://youtu.be/KIUu16QWo2A
- **Devpost:** https://devpost.com/software/g-e-a-l-l-sovereign-ai-agent-studio

## Built with

Rust · Ada/SPARK 2022 · Neo4j Relate · Ollama · Gemma4 · Qwen3 · QNX 8 RTOS · GNATprove · TypeScript · React

## License

GPL-3.0 — see [LICENSE](./LICENSE)
