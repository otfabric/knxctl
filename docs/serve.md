# knxctl serve: a simulated KNXnet/IP server

`knxctl serve` runs a KNXnet/IP server (go-knx `server` package) with a
virtual KNX network behind it. KNXnet/IP clients — knxctl itself, ETS, Home
Assistant's KNX integration, xknx, Calimero, knxd's `ipt:` driver — connect
to it as to a KNX IP interface and exchange group telegrams with each
other and with virtual group objects. Every telegram on the virtual network
is printed to stdout (text lines or JSON Lines, see
[json-output.md](json-output.md)).

The printer runs apart from the server, so a stdout that does not take the
output (a pager that stopped reading, a paused terminal) holds up neither
the server nor its clients. Up to 1024 records wait for stdout; a telegram
beyond them is dropped and counted: the next record has a `dropped` field
(text: `[N dropped before]`), and serve ends with the warning `N telegrams
dropped (output too slow)` on stderr. After Ctrl-C, serve waits at most 2 s
for the waiting records; the ones not written by then are counted in that
warning.

```sh
knxctl serve --object 1/2/3:1.001:CRWU=off --object 1/2/4:9.001:CRT=21.5
knxctl serve --config site.json --listen 127.0.0.1:3671 --no-discovery
knxctl serve --config site.json --routing --interface eth0
```

## Flags

| Flag | Default | |
|------|---------|-|
| `--listen` | `:3671` | UDP address of the control and data endpoint |
| `--name` | `knxctl serve` | Friendly name in descriptions (at most 30 characters); overrides the configuration's `name` when given |
| `--address` | `15.15.0` | Individual address of the server |
| `--tunnels` | `15.15.250` | Tunnelling addresses, comma separated; one per connection, so their number is the connection limit |
| `--object` | | A group object (repeatable, below) |
| `--device-address` | `1.1.1` | Individual address of the device holding the `--object` objects |
| `--config` | | JSON configuration file (below) |
| `--routing` | off | Also route telegrams over IP multicast (224.0.23.12:3671); needs `--listen` on port 3671 of every address (`:3671`) |
| `--no-discovery` | off | Do not join the multicast group for search requests; directed (unicast) searches and descriptions are still answered |
| `--no-tcp` | off | Do not accept KNXnet/IP over TCP (TCP listens on the `--listen` port) |
| `--concurrent-busmonitor` | off | Let busmonitor connections coexist with tunnels (a real interface allows only one or the other) |
| `--multicast` | `224.0.23.12:3671` | Multicast group of routing and discovery |
| `--serial` | `00FA00000001` | KNX serial number, 12 hex digits |
| `--programming-mode` | off | Announce programming mode in DEVICE_INFO |
| `--secure-users-file` | | Read KNX IP Secure tunnelling users from a file, one `id:password[:tunnel address]` per line; empty lines and lines starting with `#` are skipped (env `KNXCTL_SECURE_USERS_FILE`); makes the server secure |
| `--secure-user` | | A KNX IP Secure tunnelling user `id:password[:tunnel address]` (repeatable, added to the file's); makes the server secure. A password on the command line is deprecated: use `--secure-users-file` |
| `--device-password` | | Device authentication password of the secure server |
| `--keyring`, `--keyring-password` | | Serve the secure tunnelling users of a keyring host; Data Secure telegrams of its groups are printed decrypted |
| `--keyring-host` | first secure interface's host | Keyring device whose tunnelling interfaces to serve |
| `--backbone-key` | the keyring's | KNX IP Secure routing backbone key with `--routing`, 32 hex digits |
| `--secure-session-timeout` | `1m0s` | End KNX IP Secure sessions idle for this long; needs a secure server |
| `--tool-key` | | Secure the remote device management of the server's device with this tool key, or `keyring` |
| `--device-password-file`, `--keyring-password-file`, `--backbone-key-file`, `--tool-key-file` | | Read the secret from a file instead ([SECURITY.md](../SECURITY.md#secrets): variables, precedence); the secret flags themselves are deprecated |
| `--interface` (global) | | Interface whose address is announced and on which the multicast group is joined |

The server listens until Ctrl-C (SIGINT/SIGTERM), then disconnects its
clients and exits 0. The bound address is reported on stderr (`serving on
127.0.0.1:3671 (2 devices; Ctrl-C to stop)`).

## --object

```text
--object group[+group...]:dpt[:flags][=value]
```

- `group`: one or more group addresses joined with `+`; the first is the
  sending address (read responses are sent to it). The object is named
  after this part.
- `dpt`: the datapoint type (`knxctl dpt list`), such as `1.001`, `9.001`.
- `flags`: communication flags, default `CRWU`:
  - `C` communication: the object takes part at all;
  - `R` read: answers `A_GroupValue_Read` with its value;
  - `W` write: takes over the value of `A_GroupValue_Write`;
  - `U` update: takes over the value of `A_GroupValue_Response`;
  - `T` transmit and `I` read on init are accepted but have no effect in the
    simulator (no application changes values on its own).
- `=value`: the initial value in the datapoint type's text form (`on`,
  `21.5`, `comfort`, `'Mon 12:30:00'`). Without one the object has no value
  and does not answer reads until it is written.

All `--object` objects belong to one device named `virtual` at
`--device-address`; they are added after the devices of `--config`.

## Configuration file

```json
{
  "name": "test site",
  "address": "1.0.0",
  "tunnels": ["1.1.30", "1.1.31"],
  "devices": [
    {
      "name": "living room",
      "address": "1.1.2",
      "objects": [
        {"name": "light", "dpt": "1.001", "flags": "CRWU", "groups": ["2/0/1", "2/0/2"], "value": "on"},
        {"name": "temperature", "dpt": "9.001", "flags": "CRT", "groups": ["2/1/1"], "value": "21.5"},
        {"name": "hvac mode", "dpt": "20.102", "groups": ["2/2/1"], "value": "comfort"}
      ]
    }
  ]
}
```

| Field | Type | |
|-------|------|-|
| `name` | string | Friendly name (`--name` overrides it) |
| `address` | string | Individual address of the server (`--address` when absent) |
| `tunnels` | array of strings | Tunnelling addresses (`--tunnels` when absent) |
| `devices` | array | Virtual devices |
| `devices[].name` | string | Name, for messages |
| `devices[].address` | string | Individual address: the source of its read responses |
| `devices[].objects` | array | Group objects |
| `objects[].name` | string | Name, for messages |
| `objects[].dpt` | string | Datapoint type |
| `objects[].flags` | string | Flag letters; `CRWU` when absent or empty |
| `objects[].groups` | array of strings | Group addresses, the first being the sending address |
| `objects[].value` | string | Initial value in text form (optional); a bit set also takes the names of its bits, comma-separated (`dpt describe`) |

Unknown fields are ignored. An invalid file, address, datapoint type, flag
or value exits 3 before anything is opened.

## What is simulated

- KNXnet/IP core services: search (multicast and directed), extended
  search, description, connect, connection state (heartbeat), disconnect;
  connections without heartbeat for 120 s are closed.
- Tunnelling on the link layer over UDP and TCP, including the extended
  CRI that requests a tunnelling address, route back (NAT) endpoints and
  tunnelling feature services. Each `L_Data.req` of a client is confirmed
  (`L_Data.con`) and delivered as `L_Data.ind` to the other clients, the
  virtual devices and, with `--routing`, the multicast group.
  The telegrams of one connection are delivered and printed in their
  order; those of different connections not necessarily in the order the
  server received them. Over UDP, a client that sends more than 5
  telegrams without waiting for their `L_Data.con` may get a negative
  `L_Data.con` for the telegrams beyond them (go-knx v0.18.0).
- Busmonitor connections (exclusive, or beside tunnels with
  `--concurrent-busmonitor`).
- Device management of the server's own device (`--address`): local
  device management connections and remote device management (property
  read, write and description) through a tunnel, with `--tool-key`
  secured by KNX Data Secure tool access. An answer in a transport
  connection that is not acknowledged within 3 s, or that the client
  refuses with T_NAK, is repeated at most three times; then the device
  ends the connection.
- Routing indications (`--routing`), sent at most 50 per second. Outgoing
  indications are queued and paced; after a ROUTING_BUSY from another
  router the server pauses for its wait time and then slows down.
- KNX IP Secure: secure tunnelling sessions (TCP and UDP) for
  `--secure-user`, `--secure-users-file` or the keyring's users, ended after
  `--secure-session-timeout` (default 60 s) without traffic, and secure
  routing with the backbone key.
- Group objects that store written values and answer reads according to
  their flags, at most one response per read per device.

## What is not simulated

- A physical KNX line: no bus timing, collisions, line couplers, filter
  tables, repetitions or bus load; every telegram arrives.
- Device management of the virtual devices (`--object`, `--config`), and
  of the server's device beyond properties: individual address
  assignment, memory, restart, ETS download.
- Raw tunnelling.
- KNX Data Secure group objects: Data Secure telegrams are passed on and
  printed (decrypted with `--keyring`), but the virtual objects neither
  decrypt nor answer them.
- Applications: no object changes its value on its own, so `T` never fires.

Use it for development, tests, demonstrations and training — not as a
replacement for a KNX IP interface in a building.
