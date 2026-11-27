# Handover: Hubitat Operations Automation Assessment

**Date:** 2026-11-21  
**Workspace:** `\\wsl.localhost\Ubuntu\home\me\repos\hubitat01` (public drivers & integrations repo)  
**Related Private Repo:** `\\wsl.localhost\Ubuntu\home\me\repos\home\hubitat` (local Hubitat operations & automation project, private GitHub)

---

## 1. Context & Goal

This document records the discussion and findings from this chat regarding the feasibility of fully automating **Hubitat Elevation** operations across three areas:
1. **Device configuration**
2. **App & driver management**
3. **Log reading**

> **Note for Next Agent / Session:**  
> This repository (`hubitat01`) holds custom Hubitat drivers, integrations, and HPM package manifests (`repository.json`).  
> Operational tooling, log streaming, config exports, and MCP/rule bridges live in the **private** local Hubitat project at `\\wsl.localhost\Ubuntu\home\me\repos\home\hubitat` (including `log-streamer/`, `scripts/`, `agentic-control/`, `rule-server-bridge/`, and `backups/`). Check that repo before building any new operational automation.

---

## 2. Chat Summary: Automation Feasibility by Area

Hubitat Elevation does **not** expose an official administrative REST API. Automation beyond basic device control relies on internal WebSocket/HTTP endpoints, community CLI tools, or UI/browser automation.

### 2.1 Log Reading — Easy
Hubitat exposes both real-time and buffered log endpoints:
- **Real-time Streaming (WebSocket):**  
  `ws://<hub-ip>/logsocket` (and `/eventsocket` for device state events). Any standard WebSocket client (Python, Node.js, Node-RED) can subscribe and receive JSON log entries.
- **Past Logs Buffer (HTTP GET):**  
  `http://<hub-ip>/logs/past/json` returns the current circular past-logs buffer (limited in size, ~10 MB, not suitable as a long-term archive).
- **Long-term Retention:**  
  Use a WebSocket daemon or community **Syslog** forwarder driver to ship logs off-hub (e.g., to `rsyslog`, Splunk, Logstash, or InfluxDB).

### 2.2 App & Driver Code Management — Medium-Hard
- **No Official Admin API:** Installing or updating apps/drivers is designed around the Hubitat Web UI (**Apps Code** / **Drivers Code**).
- **Code Push/Pull (Unofficial CLIs):**
  - `jason0x43/hubitat` (TypeScript CLI): reverse-engineers internal developer endpoints (`POST /developer/driver/save`, `POST /developer/app/save`) to support `hubitat push` / `pull` workflows.
  - `dpb587/hubitat-cli` (Go CLI): focused on system tasks such as backups and certificate updates.
- **Package Management (HPM):**  
  **Hubitat Package Manager (HPM)** is the standard for community packages, but it has no headless CLI. Automating HPM requires browser automation or reverse-engineering its state submission payloads.
- **Risk:** Unofficial endpoints may break across Hubitat firmware updates.

### 2.3 Device Configuration — Hard / Brittle
- **Maker API Limitation:**  
  The official **Maker API** only handles *device control and state queries* (`/devices`, `/devices/[id]/[command]`). It cannot edit device preferences, rename devices, assign rooms, or swap drivers.
- **Automation Options:**
  1. **Reverse-engineered UI POST requests** (e.g., `/device/update`, `/device/save`) captured from browser DevTools using session cookies/headers.
  2. **Headless Browser Automation** (Playwright / Puppeteer) navigating `/device/edit/<device-id>` and driving form controls.
- **Risk:** Tightly coupled to the Hubitat Web UI; firmware updates can break selectors or form payloads.

---

## 3. Existing Implementation State (Cross-Reference)

In the private Hubitat operations repo (`\\wsl.localhost\Ubuntu\home\me\repos\home\hubitat`), significant pieces of this architecture are already implemented:
- **`log-streamer/`**: `hubitat_streamer.py` (`asyncio` WebSocket client for `/logsocket` and `/eventsocket`), `rsyslog` config, `logrotate`, and `systemd` units for deployment to `ai-box`.
- **`scripts/`**: `export_hubitat_config.py` (exports `/hub2/devicesList`, `/hub2/appsList`, `/hub2/roomList` into JSON + `HUBITAT_CONFIG_SUMMARY.md`), `hubitat_log_analyzer.py`, and `hubitat_rule_manager.py`.
- **`agentic-control/` & `rule-server-bridge/`**: Local CLI and MCP server/bridge integrations for device/room/rule inspection and control.

---

## 4. Recommended Next Steps for Handover

1. **Do not duplicate operational scripts in `hubitat01`:** Keep `hubitat01` focused on public drivers, integrations, and HPM manifests.
2. **Use `\\wsl.localhost\Ubuntu\home\me\repos\home\hubitat` for ops/automation:** Review `README.md`, `scripts/export_hubitat_config.py`, and `rule-server-bridge/` there to see what is already covered before adding new automation (such as Playwright-based device config or HPM automation).
