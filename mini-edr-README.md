
# 🛡️ Mini-EDR + Auto-Isolation Platform

**Endpoint Detection + FIM + SIEM Ingestion + SOAR Automation — Proof of Concept**

---

## Project Summary

Mini-EDR is a compact, demo-friendly Endpoint Detection & Response (EDR) proof-of-concept that shows end-to-end telemetry collection, local detection, automated containment, SIEM ingestion, and SOAR orchestration. It is ideal for interviews, portfolio demos, and learning detection engineering and incident response automation.

**Key capabilities**
- Endpoint telemetry (processes, network connections, file changes)
- File Integrity Monitoring (FIM) with hash computation
- Local detection engine: rule-based (Sigma-like) + simple anomaly detection
- Automated containment: kill process, quarantine file, isolate host (configurable & safe)
- Telemetry pipeline → Collector → Elasticsearch/Kibana (SIEM)
- SOAR playbooks (Python) for enrichment, scoring, and automated actions
- MITRE ATT&CK mapping and demo PoCs (PowerShell, FIM tamper, anomaly)

---

## Repo layout

```
mini-edr/
├─ agent/              # Agent source, config, build scripts (Windows VM)
├─ collector/          # Collector service (indexes to Elasticsearch)
├─ siem/               # docker-compose for Elasticsearch + Kibana (+ Logstash)
├─ soar/               # Playbook runner and example playbooks
├─ poctools/           # PoC scripts (PowerShell payloads, file tamper, stress)
├─ tests/              # Test harness: replay logs, unit tests
├─ docs/               # Architecture diagrams, runbook, tuning notes
└─ README.md           # ← this file
```

---

## Architecture (high level)

```
[Agent (VM Win)]  -->  HTTPS (mTLS/API key)  -->  [Collector (Host)]
     |                                              |
     |-- local detection (rules, anomaly)            |-- index into Elasticsearch
     |-- local API (accepts containment commands)    |-- Kibana dashboards
                                                    |-- SIEM webhook -> SOAR
                                                          |
                                                          v
                                                    [SOAR Playbook Runner]
                                                          |
                                                          v
                                                  Calls Agent API to act
```

- **Agent (on a sandboxed Windows VM)** collects Sysmon/OSQuery telemetry, monitors FIM, applies local rules, and exposes a small API for containment (kill/quarantine/isolate).
- **Collector** normalizes events and indexes them into Elasticsearch for analysis and dashboards.
- **SOAR** receives alerts (webhook), enriches (VirusTotal/MISP mock), scores, and decides whether to call the agent for containment.

---

## Quickstart (local PoC)

> Recommended setup: Run the **agent inside a Windows VM** and run **collector + SIEM + SOAR on host** (Docker Desktop on Windows). This prevents accidental damage to your real host.

### 1. Clone repo
```bash
git clone <your-repo-url>
cd mini-edr
```

### 2. Start SIEM stack (host machine)
```bash
cd siem
docker compose up -d
# Visit Kibana: http://localhost:5601
```

### 3. Build & run collector (host)
```bash
# Example: Python Flask collector
cd collector
docker build -t mini-edr-collector .
docker run -p 8443:8443 --network host mini-edr-collector
```

### 4. Prepare Windows VM (endpoint)
- Create a Windows VM snapshot.
- Install **Sysmon** and apply provided `sysmon.xml`.
- Install **OSQuery** (optional but recommended).
- Place agent binary in `agent/` and configure `agent/config.yaml`.

### 5. Run agent (on VM)
- Start agent with Admin privileges:
```powershell
# Example for Go binary
.\mini-edr-agent.exe --config C:\mini-edr\config.yaml
```

### 6. Run PoC (from `poctools/`)
- Encoded PowerShell PoC:
```powershell
powershell -EncodedCommand <base64-payload>
```
- Check Kibana for indexed event and SOAR/collector logs.

---

## Detections & Playbooks

- **Rules**: Stored in `agent/detections/` as JSON (Sigma-like). Each rule: id, description, conditions, severity, action.
- **Local detection**: Agent evaluates rules; high-confidence alerts are forwarded to collector with `rule.id` and metadata.
- **SOAR playbooks** (`soar/playbooks/*.yml`): define enrichment steps, scoring weights, and decision logic. Example steps: `enrich: virustotal`, `score: {rule_high:50, vt_malicious:50}`, `decision: threshold:70`.

---

## Containment Actions (agent API)

Agent exposes a small REST API for remote actions (secured by token/mTLS):
- `POST /api/v1/action` — payload examples:
  - `{ "action": "kill_process", "pid": 1234 }`
  - `{ "action": "quarantine_file", "path": "C:\\temp\\bad.exe" }`
  - `{ "action": "isolate_host" }` (disables NIC — use on VM only)

**Safety defaults**
- `dry_run: true` by default in `config.yaml`
- `auto_contain: false` by default
- Allowlist & cooldown windows are implemented to reduce false positives

---

## Demo PoCs (recorded & reproducible)

1. **Encoded PowerShell (Auto-Isolate)** — demonstrates full pipeline: Sysmon -> Agent -> Collector -> SIEM -> SOAR -> Agent (isolate).
2. **File Integrity Change (FIM + Quarantine + Rollback)** — modify protected binary and show quarantine + restore.
3. **Anomaly Detection (CPU spike)** — local anomaly flags process; analyst approves kill via SOAR.

Each PoC includes scripts in `poctools/` and step-by-step runbook in `docs/poctools-runbook.md`.

---

## Testing & Metrics

- **Backtesting**: replay Sysmon logs to evaluate detection rules (FP/FN).
- **MTTD / MTTC** calculation scripts available in `tests/metrics.py`.
- **Unit tests**: rule matching, containment API behavior (dry-run), collector indexing.

---

## Security & Limitations

- This is a **PoC** — not production ready.
- Agent containment requires elevated privileges; always run on sandboxed VMs.
- For production: implement secure auth (mTLS), binary signing, encrypted storage for quarantined files, and hardened agents.
- Default configs include `dry_run` & allowlist to minimize destructive actions.

---

## How to present (demo script)

1. Start Docker stack and collector on host.
2. Start agent on VM (dry_run=false only for the demo rule).
3. Execute PoC (PowerShell encoded payload).
4. Show Kibana Discover the event, SOAR logs the playbook, and VM shows isolation action.
5. Revert VM snapshot.

Short demo videos are suggested: 2–4 minutes per PoC.

---

## Contributing

Contributions and improvements are welcome. Suggested first issues:
- Implement Sigma-to-rule translator
- Improve anomaly detector (autoencoder)
- Add VirusTotal integration (API key)
- Add Kafka buffering for collector -> SIEM

Please open PRs and follow `CONTRIBUTING.md` (TBD).

---

## License

MIT License — see `LICENSE` file.

---

## Contact

Harsh — project owner (add your email or GitHub profile link here).

---

Happy building — this PoC is designed to highlight detection engineering, incident automation, and secure containment practices suitable for SOC demonstrations and interview talking points.
