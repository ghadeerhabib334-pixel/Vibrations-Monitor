# Vibrations Monitor

**A real-time dashboard for machine vibration and temperature.** It reads wireless Erbessd Phantom sensors over MQTT, rates vibration by severity, and lets an AI assistant query the live data.

### [▶ Open the dashboard](https://vibrations-monitor.vercel.app)

![Dashboard with severity gauges and trends](docs/images/dashboard.jpg)

*The screenshot uses simulated sensor data.*

## Purpose

Rising vibration is often an early sign of machine wear. This dashboard makes the change visible, so maintenance can be planned before a breakdown.

## Features

- **Three-axis vibration gauges** (X, Y, Z) with colour-coded severity zones based on ISO 10816
- **Temperature** with session minimum and maximum
- **Sensor health**: battery voltage, signal strength and time since the last message
- **Trend charts** of the latest 50 readings
- **Configurable MQTT connection** and topics
- **AI access** through a Model Context Protocol (MCP) server with 13 tools
- Responsive layout with light and dark themes

## How it works

```mermaid
flowchart LR
    S[Phantom EPH-V11E sensor] --> B[MQTT broker]
    B -->|secure WebSocket| D[Browser dashboard]
    D <-->|local WebSocket| M[MCP server, Node.js]
    M <-->|stdio| A[AI assistant]
```

With the MCP server running, you can ask an assistant questions such as *"Has vibration on the Y axis increased?"*, and it answers from the dashboard's data.

### Severity zones

| Zone | RMS velocity |
| --- | --- |
| Good | below 1.1 mm/s |
| Satisfactory | 1.1 to 2.3 mm/s |
| Unsatisfactory | 2.3 to 7.1 mm/s |
| Danger | 7.1 mm/s and above |

The right limits depend on the machine's class and mounting, so check them before relying on the alarms.

## Run locally

**Dashboard:** open `index.html`, choose **Settings**, enter your MQTT broker and topic, then connect.

**MCP server** (Node.js 18 or newer):

```bash
npm install
npm start
node test-mcp.js   # basic check, with the server stopped
```

See the [quick start](docs/QUICKSTART.md) to connect an AI assistant.

## Documentation

| Document | Contents |
| --- | --- |
| [Quick start](docs/QUICKSTART.md) | Setup in a few steps |
| [MCP server guide](docs/README-MCP.md) | All tools and examples |
| [Architecture](docs/ARCHITECTURE.md) | Data flow and message formats |
| [Test report](docs/TEST-REPORT.md) | Results from January 2026 |

## Project structure

```text
index.html        Dashboard
mcp-server.js     MCP server
test-*.js         Server checks
Hardware_Test/    SolidWorks and STL files for a motor test rig
docs/             Guides, reports and images
```

## Built with

JavaScript, MQTT.js, Chart.js, Tailwind CSS, Node.js, Model Context Protocol SDK, SolidWorks

## Limits

- History is kept in memory and clears when the page reloads.
- The local WebSocket has no authentication, but it only accepts connections from the same computer.
