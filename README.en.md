# Basalt Monitor (DSH plugin)

[简体中文](README.md) | English

A DeepSeek Harness right-sidebar plugin that shows the runtime status of a Basalt LLM inference service in real time. Its UI and interaction are inspired by `opencode-basalt-monitor`, but this is an independent DSH plugin implementation (Host + Client) with no dependency on OpenCode.

## Features

- **Model and state**: model name, runtime state (Idle / Prefill / Generating / Loading / Asleep / Error), version, quantization, KV, and uptime
- **Live speed**: decode speed and prefill speed, with a 30-point sparkline
- **Context and slots**: context usage, active slots, and queue depth
- **Hardware**: GPU utilization, VRAM, RAM, temperature, power, resident experts, free VRAM, PCIe, and CPU
- **Totals**: request count, output tokens, cache reuse rate, and best decode / prefill speed
- **Recent requests**: details of the last request and a list of recent requests
- **Connection settings**: configure the Basalt service address (`IP:port` or a full URL) and API key from the gear button in the panel header
- **Offline handling**: on connection failure or timeout the panel shows **Basalt offline** and **stops automatic retries**; it tries again when you click **Reconnect**, change the settings, or close and reopen the monitor tab

## Opening the panel

1. On first activation after installation, the **Basalt monitor** tab opens automatically in the right sidebar.
2. After closing it, reopen it from the right sidebar's add-tab guide by choosing **Basalt monitor**.
3. Every time the tab is opened or focused again, the panel automatically reconnects to Basalt once; this also re-checks immediately when it was previously offline.

## Installation

Install from npm:

```sh
dsh plugin add dsh-basalt-monitor
```

> For the first 24 hours after a release, pnpm may not resolve the newest version yet; to try it immediately, name the version, for example `dsh plugin add dsh-basalt-monitor@0.1.4`.

Source code: [and1lou/dsh-basalt-monitor](https://github.com/and1lou/dsh-basalt-monitor).

## Configuration

Click the gear button in the panel header to open **Connection settings**:

- **Service address**: defaults to `http://127.0.0.1:8686`. Short forms such as `192.168.1.5:8686` are accepted (`http://` is added automatically), and trailing `/` characters are removed.
- **API key**: the Basalt Bearer key. Saving with the field blank keeps the current key; entering a new value replaces it. The key is stored in the DSH credential store under the reference name `BASALT_MONITOR_API_KEY`. It is not written to DSH profile configuration and is never returned to the browser; the Host only sends it to Basalt's `GET /metrics` as `Authorization: Bearer <key>`.
- Changes take effect immediately after clicking **Save & reconnect**.

## Status reference

| Status | Meaning | Automatic retries |
|---|---|---|
| Idle / Prefill / Generating / Loading / Asleep | Online; shows the live state reported by Basalt | Yes (one `/metrics` request every 2 seconds) |
| Connecting | First connection, reopening the tab, or the single request after clicking **Reconnect** | That request only |
| **Basalt offline** | Connection failure, DNS failure, or a 6-second timeout | **No** (reopening the tab, clicking **Reconnect**, or changing settings starts a new attempt) |
| Authentication failed | Basalt returned HTTP 401 / 403, usually because the API key is missing or invalid | **No** |
| Basalt error | Other HTTP errors, a non-JSON response, or unsupported data | **No** |

## Requirements

- DeepSeek Harness `0.3.0-rc.5` through `0.3.x`, or `0.4.0-rc.1` through `0.4.x` (verified on `0.3.0-rc.5` and `0.4.0-rc.1`; uses the right-sidebar `sidebarRightTabs` / `sidebarRight` extension points)
- A Basalt service exposing `GET /metrics` with `Authorization: Bearer <key>`

## Development

This directory is the local bundle:

- `index.js`: Host half; polls Basalt, saves the address, reads and writes credentials, and serves same-origin JSON routes
- `client.js`: Client half; registers the right-sidebar tab and the settings view
- `cordis.patch.yml`: bundle row (id `basalt-monitor`)
- `locale/en.json`, `locale/zh.json`: title and description shown in Plugin Manager
- `icon.svg`: plugin icon

Host routes (same-origin, require the DSH page session):

- `GET /basalt-monitor/state`: latest state snapshot
- `GET /basalt-monitor/config`: service address and masked status of the saved API key
- `POST /basalt-monitor/config`: save `{ baseUrl?, apiKey?, clearApiKey? }`
- `POST /basalt-monitor/reconnect`: reconnect manually

## License

MIT
