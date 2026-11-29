# Prompt — add the ZK-MC3 node system to any panel

Paste everything below the line into an AI coding agent working on your other
panel. It describes a **complete, working implementation**, including the parts
that are easy to get wrong. Nothing here is aspirational — every mechanism below
exists in `SKYDO234/ZK-MC3` and can be read there for reference.

---

## Your task

Add a **remote node system** to this panel, so one panel instance can run game
servers and apps on any number of other machines.

Users call it a "node". The important part is the shape of the connection:
**the remote machine dials out to the panel over an authenticated WebSocket.**
It never listens on a port and never needs a firewall rule, a public IP, or a
reverse proxy. This is what makes it work behind NAT, on a home connection, in a
Codespace, or on a VPS with no inbound rules.

Build these five things:

1. A **node record** and admin API to create it, list it, rotate its token and
   delete it.
2. A **daemon** — a standalone program that runs on the remote machine.
3. A **gateway** on the panel that authenticates and manages daemon sockets.
4. A **request/response protocol** layered over the socket.
5. A **packaging + one-command installer**, so adding a node is copy-paste.

---

## 1 · Node record

```ts
interface NodeRecord {
  id: string;                                  // "node_xxx"; the built-in local node is "local"
  name: string;                                // operator-chosen, the only required input
  hostname: string;                            // reported by the daemon; "" until it connects
  ip: string;                                  // public address reported by the daemon
  port: number;
  type: "local" | "daemon";
  token: string;                               // credential; "" for the local node
  cpuCores: number;                            // all of these start at 0 and are
  memoryMb: number;                            //   filled in from the daemon's hello
  diskMb: number;
  location: string;
  status: "online" | "offline" | "maintenance";
  lastSeen: string | null;
  createdAt: string;
  description?: string;
  connected?: boolean;                         // live-socket flag, not persisted
}
```

**Seed a built-in `local` node at first run** (id `"local"`, no token). The panel
always has somewhere to run a server even with no remote machines.

**Token rules — these matter:**
- Generated on create, prefixed `zkn_`, long and random (≥32 bytes of entropy).
- Returned to the client **exactly once**, in the create response. Every later
  read returns `token: ""`. It is the node's password; a list endpoint that
  leaks it to any admin with page access is a credential leak.
- Rotating issues a new token, sets the node `offline` and forces a reconnect.
  The daemon on the machine must be restarted with the new value.

**The create response carries the install command.** Do not make the operator
assemble it:

```json
{
  "id": "node_abc", "name": "vps-1", "token": "zkn_...",
  "panelUrl": "https://panel.example.com",
  "installCommand": "node . --token zkn_... --panel https://panel.example.com",
  "warnings": ["…"]
}
```

**Derive `panelUrl` from the request**, not from a config default — it must be
the address this admin actually reached the panel on. Then validate it and return
`warnings` the UI shows next to the command:

| Condition | Warning |
|---|---|
| host is `localhost`, `127.0.0.1`, `0.0.0.0`, `::1` | Another machine cannot reach that. Open the panel on its public address and generate the command again. |
| host ends in `.app.github.dev` (Codespaces) | Port must be **Public** in the Ports tab, or the daemon cannot connect. |
| plain `http://` on a public host | The token crosses the network unencrypted. Put the panel behind HTTPS. |

These three warnings prevent almost every "node won't come online" report.

---

## 2 · The daemon

A standalone Node program, **zero build step**, two dependencies at most
(`socket.io-client`, `fs-extra`). It must run with `node index.js`.

### Configuration
- `config.json`, mode `0600`, next to the code — the token is a credential.
- CLI overrides it: `node . --token zkn_xxx --panel https://…`
- Environment also works: `ZK_PANEL_URL`, `ZK_TOKEN`.

### Connect
```js
io(`${panelUrl}/daemon`, {
  transports: ["websocket"],
  reconnection: true,
  reconnectionDelay: 2000,
  reconnectionDelayMax: 15000,
  auth: { token, nodeName: os.hostname(), daemonVersion: VERSION },
});
```
Never give up. Retry forever with capped backoff — a machine that reboots at 3am
must come back by itself with no operator action.

### On connect, send `node:hello`
```js
{
  daemonVersion: "1.0.0",
  system: { hostname, cpuModel, cpuCores, platform, arch, uptime,
            memoryTotalMb, memoryUsedMb, memoryPercent,
            diskTotalMb, diskUsedMb, diskPercent, loadPercent, java },
  address: { host: <detected public IP>, source: "upnp" | "iface" | "echo" }
}
```
Detect the public address with an ordered fallback chain (a public-IP echo
service, then the first non-loopback interface). Record **which** method worked
in `source` — when a node reports the wrong address, that field is the whole
diagnosis.

### Heartbeat
Every 5 s while connected:
```js
socket.emit("node:stats", { system: await snapshot(), uptime: process.uptime(),
  servers: [...processes.keys()].map(id => ({ serverId: id, pid: processes.get(id).child.pid })) });
```
The server list in the heartbeat is what lets the panel reconcile its own state —
a server the panel thinks is running but the node has forgotten is a real failure
mode after a daemon restart.

### While disconnected
Every 15 s, actively probe why and print it in plain language: DNS failure,
connection refused, TLS error, 404 (wrong path), 502 (proxy). A silent daemon is
the worst outcome. Print the diagnosis to the terminal and to
`journalctl -u <service>`.

### Own the processes
The daemon owns its children. Server output goes **up** to the panel:
```js
socket.emit("server:log", { serverId, text });
socket.emit("server:status", { serverId, status, pid });
socket.emit("server:exit", { serverId, code, stopping });
```
A dropped socket must never kill a child. Wrap every emit in try/catch.

---

## 3 · The gateway (panel side)

Mount a **separate namespace**: `io.of("/daemon")`. Do not share the browser's
namespace — different credentials, different lifetime, different trust.

**Authenticate in middleware**, before the connection is accepted:
```js
daemon.use(async (socket, next) => {
  const token = socket.handshake.auth?.token || socket.handshake.query?.token;
  if (!token) return next(new Error("Missing node token"));
  const node = (await listNodes()).find(n => n.id !== "local" && n.token && n.token === token);
  if (!node) return next(new Error("This token does not belong to any node. Copy the install command again."));
  socket.nodeId = node.id;
  next();
});
```
Compare against stored tokens by equality on a full match; never substring-match,
never accept `token` from the message body.

**One socket per node.** On connect, if a socket is already registered for that
`nodeId`, disconnect the old one first. A machine that reboots leaves a ghost
socket; without this it appears twice and half its events go nowhere.

**On disconnect, only mark offline if the disconnecting socket is still the one
recorded for that node.** The displaced ghost also fires `disconnect` — if it
clears the map, a live node shows offline forever.

```js
if (sockets.get(nodeId)?.id === socket.id) {
  sockets.delete(nodeId);
  if (node.status !== "maintenance") await updateNode(nodeId, { status: "offline" });
  io.emit("node:update", { nodeId });
}
```

**Authorization on every inbound event.** A node may only speak about servers
assigned to it:
```js
const server = await findServer(serverId);
if (!server || server.nodeId !== nodeId) return;
```
This is the difference between a bug and a remote code execution: without it, any
holder of one node's token can drive every server on the panel.

**Persist telemetry as it arrives**, not only in memory. Write `lastSeen`, usage,
`hostInfo` on every `node:hello` and `node:stats`. A node card that only knows
what the socket told it this second shows "unknown" for everything after a panel
restart.

---

## 4 · Request/response over a one-way socket

Socket.IO acknowledgements do not survive reconnects and cannot express an error
without inventing a second channel. Use an explicit correlation id:

```
panel → daemon:  <action>   { id, ...payload }
daemon → panel:  reply      { id, ok: true,  data }
                 reply      { id, ok: false, error: "message" }
```

- Panel keeps `Map<id, {resolve, reject, timer}>`.
- Every request has a **timeout** (20 s default). A daemon that hangs must
  surface as an error, never as a spinner forever.
- On socket close, reject every pending request with "The node disconnected".

Actions worth having: `start`, `stop`, `kill`, `command`, `provision`, `fs:op`.

**Sending a file (jars, 60 MB is normal).** Socket.IO frames cap near 1 MB, so
stream it:
```
writeChunk { serverId, file, chunk: <base64>, index, total }
```
The daemon writes on `index === 0`, appends otherwise, and reports completion. Do
not raise the frame limit — set `maxHttpBufferSize` high enough for one chunk and
no more.

---

## 5 · Packaging and install

Ship the daemon as a **zip served by the panel**, built in CI/build step, so a
node never clones the repo and never runs `npm install`:

```
dist/downloads/zkdaemon.zip
  index.js  package.json  node_modules/ (socket.io-client, fs-extra)
  install.sh  config.example.json  README.md
```

Generate `install.sh` at build time — its contents must match the release:

```bash
sudo bash install.sh <token> <panel-url>
```

It should:
1. Refuse to run without both arguments, printing what each one is and where to
   find it.
2. Verify `node` exists and is **v20 or newer**; print the exact command to fix it
   if not.
3. Write `config.json` mode `0600`.
4. Install a **systemd** unit (`Restart=always`, `RestartSec=5`,
   `After=network-online.target`) so it survives reboot.
5. If systemd is unavailable, fall back to `setsid nohup … &` and say so.
6. After starting, verify with `systemctl is-active` and print
   `journalctl -u <service> -f` — and **exit non-zero if it failed to start**.

An installer that says "done" without verifying is how a node silently never
connects.

---

## Panel UI

**Nodes page** — one card per node showing name, status dot, hostname, cores, RAM,
disk, last seen, daemon version, and a live usage bar. Status must come from the
socket, not a cached flag.

**Add node** asks for a **name only**. Everything else is discovered. On success,
show the install command **once**, with a copy button and the `warnings`, and
state plainly that the token is not shown again. Offer **Rotate token** for when
it leaks.

**Assignment** — every server has a `nodeId`. Creating or editing a server picks
a node from a dropdown showing live status; an offline node must be visibly
offline there, not silently accepted.

---

## Things that will bite you — implement these from the start

1. **Ghost sockets.** Rebooted machine, new socket, old one still in the map →
   duplicate events, half of them lost. Displace on connect, and only clear on
   disconnect if the id still matches.
2. **`localhost` in the install command.** The single most common cause of a node
   that never connects. Derive the URL from the request and warn.
3. **Codespace ports are private by default.** Warn explicitly; do not let it
   surface as "connection refused" later.
4. **Token in a list endpoint.** Return it only on create and rotate.
5. **No timeout on requests.** One hung command = one permanently spinning UI.
6. **Big frames.** Stream files; never send a jar in one emit.
7. **Unvalidated `nodeId` on inbound events.** One node's token must not reach
   another node's servers.
8. **Marking a node online without persisting telemetry.** After a panel restart
   the card is blank until the next heartbeat.
9. **A silent daemon.** Always print the reason it cannot connect.
10. **An installer that does not verify.** Check `systemctl is-active` and fail.

---

## Acceptance test

Do not call this done until all of these pass:

- [ ] Create a node → token and install command appear **once**; reloading the
      page shows no token.
- [ ] Run the install command on a clean machine → systemd unit active; node card
      flips **online** with real hostname, cores, RAM, disk within ~5 s.
- [ ] `systemctl stop` the daemon → node shows offline immediately.
      `start` → back online with no panel action.
- [ ] Reboot the machine → daemon returns by itself; node online.
- [ ] Start a server assigned to the node → console output streams into the panel.
      Reload the page → the log is still there.
- [ ] Panel restart while a node is connected → node reconnects, servers still
      listed, **stop** still finds the process.
- [ ] Rotate the token → node goes offline; restarting the daemon with the new
      token brings it back.
- [ ] Point the install command at `localhost` → the warning appears.
- [ ] Kill the network between them → daemon prints a concrete reason, retries,
      and reconnects when the network returns.
- [ ] Send a 60 MB jar to a node → arrives intact (chunked), server starts.

Build it in that order: record → gateway/auth → hello → heartbeat → lifecycle
events → request/reply with timeouts → chunked upload → packaging → UI. The first
three are what "online" means; everything after that is what makes it useful.
