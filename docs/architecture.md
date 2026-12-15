# Architecture

## Overview

```
┌────────────────────┐
│ User (natural      │  "Create a 5G network with two UEs ..."
│ language)          │
└─────────┬──────────┘
          ▼
┌────────────────────┐   OpenAI-compatible chat API with tool calling
│ LLM Agent          │   (local Ollama by default, cloud model optional)
│ src/provisioning/  │
│ agent.py           │
└─────────┬──────────┘
          │ tool calls (JSON)
          ▼
┌──────────────────────────────────────────────────────────┐
│ Tool layer  src/provisioning/tools.py                    │
│  create_config · validate_config · start_core            │
│  add_subscriber · start_ran · get_ue_status              │
│  test_connectivity · get_logs · get_network_status       │
│  teardown                                                │
│  - fixed commands only, no shell, container allow-list   │
└───────┬───────────────────────┬──────────────────────────┘
        │                       │
        ▼                       ▼
┌────────────────┐     ┌──────────────────────────────┐
│ configgen.py   │     │ docker compose / docker exec │
│ intent → YAML  │     │ open5gs-dbctl (MongoDB)      │
│ + validation   │     └──────────────┬───────────────┘
└────────────────┘                    ▼
             ┌─────────────────────────────────────────────┐
             │ Open5GS core (NRF AMF SMF UPF AUSF UDM UDR  │
             │ PCF NSSF BSF + MongoDB)  ◄─N2/N3─►          │
             │ UERANSIM gNB  ◄──►  ue1 … ueN               │
             └─────────────────────────────────────────────┘
```

## Design decisions
1. **Intent, not files.** The LLM fills in a structured `NetworkIntent` (JSON). Python code
   generates the YAML files from the template's working `basic/ueransim` scenario. This avoids
   hallucinated config keys and keeps the result close to a known-good configuration.
2. **Validate before start.** `validate_config` checks cross-file consistency
   (PLMN in AMF/gNB/UE, TAC, S-NSSAI in AMF/NSSF/gNB/UE, SMF/UPF subnet, gNB→AMF address,
   compose file references). Containers are only started with a valid configuration.
3. **Least privilege.** The agent cannot run arbitrary commands. Every tool executes a fixed
   command with validated arguments, and only on containers of the current network.
4. **Verification from the network itself.** Success is decided from UERANSIM logs
   (registration, PDU session, TUN IP) and a ping through `uesimtun0`, not from the LLM's opinion.
5. **Scripted baseline.** The same tools run in fixed order without an LLM (`--no-llm`), which
   gives a reference for success rate, time and number of steps.

## Possible extension
Expose the tools as an MCP server (cf. Group 5 – MCP Network Controller) so that any
MCP-capable client can provision the network.

## Tools
All tools are in `src/provisioning/tools.py` and return a JSON dict with at least `ok`.
With `PROVISION_DRY_RUN=1` the commands are only recorded and returned in `cmd`.
`<compose>` stands for `docker compose --env-file build-files/open5gs.env -f compose-files/generated/<name>/docker-compose.yaml`.

| Tool | Input | What it does (command) | Output |
|---|---|---|---|
| create_config | intent (JSON: name, UEs, PLMN, slice, ...) | Parses the intent into a `NetworkIntent` and generates the configs + compose file (`configgen.create_config`); stores it as the current network (no command) | `ok`, `config_dir`, `compose_file`, UE names |
| validate_config | – | Cross-file checks of the generated configs (PLMN, TAC, S-NSSAI, subnets, gNB→AMF, compose refs) via `configgen.validate_config` (no command) | `ok`, `errors`, number of `checks` |
| start_core | – | `<compose> up -d db nrf ausf udm udr nssf bsf pcf amf smf upf webui` | `ok`, `cmd`, `output` |
| add_subscriber | `ue_index` (1..number of UEs) | `open5gs-dbctl --db_uri=... remove <imsi>` then `open5gs-dbctl --db_uri=... add_ue_with_slice <imsi> <key> <opc> <apn> <sst> <sd>` | `ok`, `cmd`, `output` (error if index out of range) |
| start_ran | – | `<compose> up -d gnb ue1 … ueN` | `ok`, `cmd`, `output` |
| get_ue_status | `ue` (allowed container), `wait_s` (default 20) | Polls `docker logs --tail 200 <ue>` every 2 s until the PDU session is up or `wait_s` expires | `ue`, `registered`, `pdu_session`, `ip`, last `errors`, `ok` |
| test_connectivity | `ue`, `target` (default 8.8.8.8), `count` (1–20, default 4) | `docker exec <ue> ping -I uesimtun0 -c <count> <target>` | `ok` (0 % loss), `packet_loss_pct`, `avg_rtt_ms`, `output` |
| get_logs | `container` (allowed container), `lines` (clamped to 1–300, default 50) | `docker logs --tail <lines> <container>` | `ok`, `cmd`, `output` |
| get_network_status | – | `<compose> ps --format "table {{.Name}}\t{{.State}}\t{{.Status}}"` | `ok`, `output` (container table) |
| teardown | – | `<compose> down` | `ok`, `cmd`, `output` |

Allowed containers: `db`, the core NFs, `webui`, `gnb` and `ue1 … ueN` of the current network. Any other name is rejected with `ValueError`.
