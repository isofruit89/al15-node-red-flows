# AL15 Node-RED Flows

A collection of reusable Node-RED flows and examples for AL15 devices.

## Structure

- `system/` - system and engineering utilities
- `mqtt/` - MQTT integration examples
- `opcua/` - OPC UA examples
- `examples/` - simple starter flows

Each flow should include its own README with purpose, prerequisites, import steps, configuration, and security notes.

## Available flows

- [AL15 Linux Console](system/linux-console/README.md) - browser-based command execution interface. **Security-sensitive: do not deploy without access controls.**
- [Performance Monitor](system/performance-monitor/performance-monitor.json) - lightweight runtime and system monitor with a built-in web dashboard.
- [OPC UA Server Example](opcua/opcua-server-example/al15-node-red-opcua-server.json) - OPC UA server with robust variable registration and user management.
- [EIP to MQTT Example](mqtt/eip-to-mqtt%20example/eip-to-mqtt.json) - reads EtherNet/IP process data and publishes it in batches via MQTT.

### Performance Monitor

`system/performance-monitor/performance-monitor.json`

Monitors the Node-RED process and the device without `exec` nodes, additional palettes, or external resources.

- Samples every 5 s into a fixed-size ring buffer (720 samples = 60 min history); no context store, no flash writes
- Metrics: system CPU, Node-RED process CPU, RSS, V8 heap (used/total), external memory, event loop lag (mean/max), system RAM usage, load average
- `GET /perfmon` - HTML dashboard (`http://<host>:1880/perfmon`, or `<httpNodeRoot>/perfmon`)
- `GET /perfmon/api?since=<seq>` - JSON API returning only new samples
- Interval and history length are configurable via `INTERVAL_MS` and `CAPACITY` in the *On Start* tab of the `PerfMon` function node

**Prerequisites:** Node-RED >= 2.0, `functionExternalModules` must not be `false` (built-in modules `os`, `fs`, `v8`, `process`, `perf_hooks`). The endpoints are protected by `httpNodeAuth` if configured.

### OPC UA Server Example

`opcua/opcua-server-example/al15-node-red-opcua-server.json`

Runs an OPC UA server on the AL15 (port `53880`) and manages its variables reliably.

- **Central variable list:** variables are defined only in the function node *Init verification state* (name, nodeId in `ns=1`, datatype, active)
- **Readback-first registration (every 5 s):** each variable is read first; `addVariable` is only sent on `BadNodeIdUnknown`, followed by a verification readback. This prevents an existing variable from being reset to 0.
- **Health check (every 60 s):** reads all verified variables and re-registers them if they disappear; after 3 consecutive errors a variable is marked as not ready
- **Write if ready:** send `msg.payload = { variable: "Name", value: x }` to *Write if ready*; the datatype is taken from the definition list. Values are blocked until the variable is verified. A `Counter2` example demonstrates this.
- **Error handling:** a catch node records server exceptions per variable
- **User management:** writes and checks `/data/users.json` with OPC UA users and roles (e.g. operator, admin). Security mode *Sign & Encrypt* (Basic256Sha256), anonymous access disabled.

**Prerequisites:** palette `node-red-contrib-opcua`. **Change the example passwords in the user list before deployment.** Note that unknown client certificates are auto-accepted in this example.

### EIP to MQTT Example

`mqtt/eip-to-mqtt example/eip-to-mqtt.json`

Reads EtherNet/IP process data of the AL15 with a Node-RED EIP scanner and publishes it to an MQTT broker.

- **EIP scanner:** an `eip-io` scanner connects to the AL15 EtherNet/IP adapter (EDS file of the AL1590 included, RPI 10 ms) and reads values from the input assembly, e.g. *Port 1 Druck* (Int16 at byte offset 190)
- **Metadata:** a change node adds sensor ID, process value ID, unit, and display name (e.g. `port1` / `pressure` / `bar`)
- **Batching:** values are collected per identifier and sent after `MAX_VALUES` values or at the latest after `MAX_AGE` ms
- **Heartbeat:** since `eip-io in` only emits on value change, the last known value is re-sent after `MAX_AGE` if nothing changes
- **MQTT output:** topic `<DEVICE_ID>/<TOPIC>` (default `AL1590-01/EIPtoMQTT`), QoS 1, no retain. Payload: `{ identifier, unit, values: [{ timestamp, value }] }`
- Configuration (`MAX_VALUES`, `MAX_AGE`, `DEVICE_ID`, `TOPIC`) in the function node *Init Edge Config*

**Hardware prerequisite - bridge cable:** The EtherNet/IP adapter runs on the fieldbus port, while Node-RED runs on the IoT port of the device. Both ports must be connected with an **Ethernet cable M12-M12 (bridge between fieldbus port and IoT port)** so that the EIP scanner in Node-RED can reach the EtherNet/IP adapter of the device.

**Prerequisites:** palette `@serafintech/node-red-contrib-eip-io`. Adjust the IP addresses of the scanner (IoT port) and the EIP connection (fieldbus port) as well as the MQTT broker address to your network.

## Importing a flow

In the Node-RED editor, select **Menu > Import**, choose the JSON file, review the nodes and settings, then deploy only in an appropriate environment.

## Security

Never commit credentials, private keys, tokens, internal addresses, or customer-specific configuration. Review every flow before publishing or deploying it. Public repository content is accessible to everyone.

## License

No license has been selected yet. Confirm publication and licensing rights before adding one.
