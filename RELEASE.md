# Releases

Releases are made by the Release workflow (Actions → Release → Run workflow,
with the version bump). It computes the tag, builds the binaries for linux
(amd64, arm64, armv7), darwin (amd64, arm64) and windows (amd64, arm64) and
publishes the GitHub release with the section of this file that matches the
version as its notes. Add the section before running it.

## v0.15.5

**Date:** 2026-12-14
**Previous release:** v0.15.4

Built on go-knx v0.22.0 (was v0.21.0). No command, flag, exit code or JSON field changes.

### Changed

- Built on go-knx v0.22.0 (was v0.21.0) (go-knx RELEASE.md, v0.22.0). go-knx reports the metrics of security-relevant facts on a queue of their own; knxctl sets no metrics, so nothing changes for it: its protocol log lines on stderr go through the same queue as before.
- Follows otfabric/engineering policy 1.11 (was 1.9).

---

## v0.15.4

**Date:** 2026-12-09
**Previous release:** v0.15.3

Built on go-knx v0.21.0 (was v0.20.0). No command, flag, exit code or JSON field changes.

### Changed

- Built on go-knx v0.21.0 (was v0.20.0) (go-knx RELEASE.md, v0.21.0). go-knx adds `device.Device.Remove`; `serve` builds its devices once from the configuration and does not use it. The KNX master data pin moves to version 334 with no subtype changes, so `dpt list` is unchanged.

---

## v0.15.3

**Date:** 2026-12-05
**Previous release:** v0.15.2

Built on go-knx v0.20.0 (was v0.18.0). No command, flag, exit code or JSON field changes.

### Security

- go-knx v0.19.0 closes the published advisories [GHSA-f8xx-4jw7-5f3f](https://github.com/otfabric/go-knx/security/advisories/GHSA-f8xx-4jw7-5f3f), [GHSA-52h5-hrrw-p7mq](https://github.com/otfabric/go-knx/security/advisories/GHSA-52h5-hrrw-p7mq), [GHSA-mpr2-jrhx-54wh](https://github.com/otfabric/go-knx/security/advisories/GHSA-mpr2-jrhx-54wh) and [GHSA-jmcp-vqf8-fgwg](https://github.com/otfabric/go-knx/security/advisories/GHSA-jmcp-vqf8-fgwg). What reaches the tool:
  - [GHSA-f8xx-4jw7-5f3f](https://github.com/otfabric/go-knx/security/advisories/GHSA-f8xx-4jw7-5f3f) (the tunnelling client and the routing connection call Metrics and the Logger for any host's datagrams before checking them): with `-vv` the stderr logger was called at Debug on the reader for a datagram that does not decode, from any host; a stderr that stalls held the reader. With v0.19.0 the logger runs on a goroutine of the connection's own.
  - [GHSA-52h5-hrrw-p7mq](https://github.com/otfabric/go-knx/security/advisories/GHSA-52h5-hrrw-p7mq) (the server runs `Subscribe` taps and device handlers on goroutines that every connection depends on): `serve`'s telegram subscription and virtual devices were also called from the server's janitor for the repeated answers of its own device. The subscription never blocks; with v0.19.0 the janitor runs neither.
  - [GHSA-mpr2-jrhx-54wh](https://github.com/otfabric/go-knx/security/advisories/GHSA-mpr2-jrhx-54wh) (the server's security events dropped under a peer's flood) and [GHSA-jmcp-vqf8-fgwg](https://github.com/otfabric/go-knx/security/advisories/GHSA-jmcp-vqf8-fgwg) (`mgmt.Responder` holds its lock across the application's properties) do not reach the tool: `serve` sets no event hook and serves no `mgmt.Responder` of its own.

### Changed

- Built on go-knx v0.20.0 (was v0.18.0) (go-knx RELEASE.md, v0.19.0 and v0.20.0). No goroutine of go-knx runs or waits for the application's code any more, and `Close` waits for it at most one second. What reaches the tool:
  - The protocol log lines on stderr (warnings; `-v` info, `-vv` debug) are written by a goroutine of each connection's own, in order, behind a queue of 1024 that drops and counts what does not fit; before, by the goroutine that logged. They are still written before `Close` returns.
  - `serve`: `Close` at the end waits for the telegram subscription at most one second; the subscription only queues the record for the printer and never blocks.
  - `Close` called from a callback of go-knx returns promptly (v0.20.0); no command calls `Close` from a callback.

---

## v0.15.2

**Date:** 2026-12-04
**Previous release:** v0.15.1

Built on go-knx v0.18.0 (was v0.17.0). No command, flag, exit code or JSON field changes.

### Security

- go-knx v0.18.0 closes the published advisory [GHSA-w843-v5vc-fv3r](https://github.com/otfabric/go-knx/security/advisories/GHSA-w843-v5vc-fv3r) (go-knx: connection and telegram decisions run on the KNXnet/IP server's single UDP read loop). `serve` sets no connect or telegram authorizer, but its telegram subscription and its virtual devices ran there as well. With v0.18.0 they run on a goroutine per tunnelling connection over UDP.
- go-knx v0.17.1: a logger method that panics, or a value whose formatting panics while it is logged, no longer ends the process; the entry is dropped.

### Changed

- Built on go-knx v0.18.0 (was v0.17.0) (go-knx RELEASE.md, v0.17.1 and v0.18.0). What reaches the tool, all in `serve` (docs/serve.md):
  - Its telegram subscription (the callback that hands the records it prints to its writer) and its virtual devices are called from several goroutines at once over UDP, one per tunnelling connection, in that connection's order. The telegrams of different connections are printed, and reach the devices, not necessarily in the order the server received them.
  - Over UDP, a client that sends more than 5 telegrams without waiting for their `L_Data.con` may get a negative `L_Data.con` for those beyond them. knxctl's own commands wait for each confirmation.
  - The deadline of a telegram decision (3 s) and the share per source of the connect decisions apply to the authorizers (`server.WithTelegramAuthorizer`, `server.WithConnectAuthorizer`), which `serve` does not set.

### Tests

- `TestServeClientsAtOnce`: four tunnelling clients write to `serve` at once; every write is confirmed, every telegram printed with its connection's source, one client's writes in their order, and the objects hold the last values written.
- `TestPrinterAddAtOnce`: records added from eight goroutines at once are each written or counted as dropped, each goroutine's in its order.

---

## v0.15.1

**Date:** 2026-11-30
**Previous release:** v0.15.0

Built on go-knx v0.17.0 (was v0.16.0). No command, flag, exit code or JSON field changes.

### Changed

- Built on go-knx v0.17.0 (was v0.16.0) (go-knx RELEASE.md, v0.17.0), the library's release for otfabric/engineering policy 1.7. What reaches the tool:
  - The telegram subscription of `serve` (the callback that queues the records it prints) runs on a goroutine of its own, which the server's goroutine waits for: a panic in it is logged and the server goes on, instead of ending `serve`'s UDP read loop. The client commands take telegrams from a channel subscription, which is not a callback, and are not affected.
  - `serve`: a client that connects again from the endpoints of an open connection, which the server answers by replacing it, is now counted as a disconnect and a connect by go-knx's metrics; knxctl does not configure metrics, so its output is unchanged.
  - The KNX master data pin moves to version 330; no datapoint subtype is added, removed or changed, so `dpt list` and `dpt describe` are unchanged.
- The server's new connect and telegram authorizers and events (`server.WithConnectAuthorizer`, `server.WithTelegramAuthorizer`, `server.WithEvents`) are not used by `serve`.

### Build

- The release workflow uses `otfabric/.github` go-binary-release.yml v3.9.0 (was v3.8.0), which refuses draft release notes.

---

## v0.15.0

**Date:** 2026-11-19
**Previous release:** v0.14.1

The bits of a bit set (DPT 21, 22, 26, 30) are shown and taken by name, from go-knx's `dpt.Type.Flags` (the KNX master data names). No command or flag is added, and no exit code or existing JSON field changes.

### Added

- `dpt describe` lists the named bits of a bit set, least significant first. In JSON, `dpt describe` and `dpt list` give them as `namedBits` (`bit`, `name`).
- Decoded bit sets name their set bits: `dpt encode`, `dpt decode` (`03  0b00000011: forceRequest, protection`) and the telegram records of `group read`, `group listen`, `group monitor`, `routing monitor` and `serve`. JSON adds `bitNames`, absent when no named bit is set; `text` is unchanged.
- A bit-set value can be given by name wherever a value is taken: `dpt encode`, `group write`, `group respond`, `group answer`, and the object values of `serve`. The input is comma-separated: a whole name (`forceRequest`), `bitN`, or a part of exactly one name (`out of service` for 21.001). Matching ignores case, spaces and punctuation, and `none` sets no bit. Numbers parse as before. An unknown or ambiguous name exits 3 and lists the bits.

---

## v0.14.1

**Date:** 2026-11-19
**Previous release:** v0.14.0

No command or flag is added or changed.

### Changed

- Built on go-knx v0.16.0 (was v0.15.0) (go-knx RELEASE.md, v0.16.0). Output and exit codes do not change. go-knx adds `dpt.Type.Flags`, the names of a bit set's bits, which `dpt` does not print yet. It also pins KNX master data version 327, whose one new subtype (253.600) it does not register. `dpt list` still lists 334 subtypes.

---

## v0.14.0

**Date:** 2026-11-18
**Previous release:** v0.13.3

No command or flag is added or changed. `dpt` knows 95 more datapoint subtypes.

### Changed

- Built on go-knx v0.15.0 (was v0.14.0) (go-knx RELEASE.md, v0.15.0). `dpt list`, `dpt decode` and `dpt encode` now cover 334 subtypes (was 239). The new ones include the DPT 20 and 23 enumerations and the composite types of the 200 range, whose field order follows the KNX master data for ETS schema 23. Subtypes that were already known decode and encode as before. Output for those subtypes, errors and exit codes do not change.

---

## v0.13.3

**Date:** 2026-11-16
**Previous release:** v0.13.2

No command or flag is added or changed.

### Changed

- Built on go-knx v0.14.0 (was v0.13.0) (go-knx RELEASE.md, v0.14.0). Output and exit codes do not change. `busmonitor` ends without an error when its `--duration` passes, whatever error `tunnel.Conn.Receive` gives for it. `discover`, `describe` and `diagnose` call `discovery.Search` and `Describe` with a context that has no deadline: their window is `discovery.WithTimeout(--timeout)`, whose error was and is `knx: timeout: discovery: …`, exit 5. `property read` and `property write` use devmgmt, whose message at a deadline is unchanged. knxctl classifies errors with `errors.Is`, and `knx.ErrTimeout` and `context.DeadlineExceeded` both give exit 5. No command prints a `*secure.RoutingTimer`.

---

## v0.13.2

**Date:** 2026-11-16
**Previous release:** v0.13.1

No command or flag is added or changed.

### Changed

- Built on go-knx v0.13.0 (was v0.12.0) (go-knx RELEASE.md, v0.13.0). Exit codes do not change: knxctl classifies errors with `errors.Is`, and a timeout was and is exit 5. Where the command's own `--timeout` ends `tunnel feature get` or `tunnel feature set` before the server answers, or ends the timer synchronisation of `--routing` with a backbone key, the error message now starts with `knx: timeout:` (for example `knx: timeout: tunnel: context deadline exceeded`, where it read `context deadline exceeded`). `keyring show`, `--secrets` included, prints as before: it copies the fields into its own strings.

---

## v0.13.1

**Date:** 2026-11-16
**Previous release:** v0.13.0

No command or flag is added or changed.

### Changed

- Built on go-knx v0.12.0 (was v0.11.1) (go-knx RELEASE.md, v0.12.0). Its `### Breaking` entries do not change what the tool prints or its exit status: knxctl already takes both `knx.ErrTimeout` and `context.DeadlineExceeded` as a time-out and `knx.ErrClosed` as a connection error, and `keyring show` writes keys from their octets, which the library's redacted `String` does not change. Ending the tool while a tunnel reconnects can take up to 1 s longer: the library then disconnects the channel the reconnection opened.

---

## v0.13.0

**Date:** 2026-11-15
**Previous release:** v0.12.1

Secrets from files, an output queue for `serve`, and stricter numeric flags. Built on go-knx v0.11.1, as v0.12.1.

### Added

- Every secret has a file alternative: `--keyring-password-file`, `--user-password-file`, `--device-password-file`, `--backbone-key-file` and `--tool-key-file`, and the variables `KNXCTL_KEYRING_PASSWORD_FILE`, `KNXCTL_USER_PASSWORD_FILE`, `KNXCTL_DEVICE_PASSWORD_FILE`, `KNXCTL_BACKBONE_KEY_FILE` and `KNXCTL_TOOL_KEY_FILE`. A file holds the value; a trailing newline is not part of it. A file that is empty, cannot be read or is larger than 16 MiB exits 3 before anything is sent; a secret given both directly and as a file (two flags, or two variables) exits 3 too.
- `serve --secure-users-file` (env `KNXCTL_SECURE_USERS_FILE`): secure tunnelling users from a file, one `id:password[:tunnel address]` per line, as `--secure-user` takes them; empty lines and `#` comments are skipped. An entry that is wrong is named by its line, without its password.
- `serve` records have a `dropped` field (text: `[N dropped before]`) when telegrams were dropped before them because stdout did not keep up (docs/json-output.md).
- `make e2e-race` runs the e2e suite against a binary built with the race detector; CI runs `make e2e` and `make e2e-race`.

### Changed

- The plain secret flags (`--keyring-password`, `--user-password`, `--device-password`, `--backbone-key`, `--tool-key`) and passwords in `serve --secure-user` still work and are marked deprecated in the help: use the file flags or the variables.
- The help output and `docs/cli.md` show no default for the secret flags; the environment is read after the command line is parsed. `make docs` runs the binary with no `KNXCTL_` variable set. See SECURITY.md, "Secret values in help output of earlier releases".
- `serve` prints its telegrams on a goroutine of its own, apart from the server: a stdout that does not take the output (a pager that stopped reading, a paused terminal) no longer holds up the server or its clients. Up to 1024 records wait; a telegram beyond them is dropped and counted, and serve ends with the warning `N telegrams dropped (output too slow)`. After Ctrl-C, serve waits at most 2 s for the waiting records.
- Integer flags (`--count`, `--repeat`, `--main`, `--user-id`) take a value only when the platform's `int` holds it: on 32-bit builds (linux/armv7) a value beyond 2147483647 or below -2147483648 is a usage error (exit 2) instead of being read as another number. 64-bit builds behave as before.
- Table and text output escapes control and bidirectional characters in strings from servers and files (a server's friendly name in `discover --format table` and `decode`, the creator, date and types of `keyring show`), as Go's `strconv.Quote` does, without the quotes; JSON is unchanged.
- The root help and SECURITY.md list `property read` and `property write` with `--device` among the commands that send telegrams, and `property write` without `--device` and `tunnel feature set` as changing the configuration of the KNXnet/IP server.

### Fixed

- `serve --config` with `--keyring`: a configuration without `tunnels` or `address` takes the keyring host's tunnelling addresses and address, as without `--config`; before, the server refused its own secure users (exit 3).

---

## v0.12.1

**Date:** 2026-11-15
**Previous release:** v0.12.0

No command or flag is added or changed.

### Changed

- Built on go-knx v0.11.1 (was v0.11.0) (go-knx RELEASE.md, v0.11.1). For the tool this means:
  - A tunnel command that is stopped between a request and its acknowledgement leaves the tunnel's sequence in step, so the next telegram reaches the bus; before, the gateway acknowledged it as a repetition and dropped it.
  - A feature request over UDP is acknowledged and repeated like a tunnelling request.
  - With secure routing, a time synchronisation that is cut short is reported as an error and no frame is accepted on it.
  - A command that waits for another send, also during a ROUTING_BUSY pause, ends when it is stopped or its time-out passes.
  - After an error of a read or accept the loop waits 5 ms before the next attempt (longer while errors follow each other), and the first reconnect attempt comes between half the minimum delay and the minimum.

---

## v0.12.0

**Date:** 2026-11-14
**Previous release:** v0.11.0

## Summary

Built on go-knx v0.11.0 (was v0.10.0), which tightens KNX IP Secure and KNX Data Secure session handling and adds input limits.

## Changes

### Changed

- `serve` with secure users: a session that has not authenticated ends after 10 s and gives way to a new session when all are taken. A secure tunnel sends only with its user's address. When the tunnelling channels are exhausted, a connect is refused with `E_NO_MORE_CONNECTIONS`.
- Keyring files are read with limits on size, nesting and element counts. Values out of range are refused.
- Secure routing collects timer sync answers for the whole sync window and uses the newest.
- Tunnel connections over TCP end when a write is not taken within the request timeout.

---

## v0.11.0

**Date:** 2026-11-08
**Previous release:** v0.10.1

## Summary

Built on go-knx v0.10.0 (was v0.9.0), whose codecs, discovery, tunnelling server and management responder were checked against recorded KNX traffic: a residential KNX TP1 installation (1.15 million telegrams) and sessions with an ABB IP-Router IPR/S and IPS/S2.1.

## Changes

### Changed

- `discover`: a gateway whose search or description response carries a malformed optional block (TUNNELLING_INFO, SECURED_SERVICE_FAMILIES) is listed; before, the whole response was dropped, so an ABB IPR/S did not show up.
- `serve`: busmonitor clients see the repeat flag of repeated routed indications.
- `serve`: the server's own device closes a management transport connection that has been idle for 6 s with T_Disconnect, as the recorded devices do; before, it dropped it silently.

---

## v0.10.1

**Date:** 2026-11-07
**Previous release:** v0.10.0

## Summary

Built on go-knx v0.9.0 (was v0.8.1). The own device of `knxctl serve` now repeats an answer in a transport connection that the client misses, as the KNX transport layer does: before, the client's next request got the missed answer's sequence number and the client timed out.

## Changes

### Changed

- go-knx v0.9.0, through v0.8.2. See go-knx's release notes.

### Fixed

- `serve`: the server's own device (`--address`) answered a request in a transport connection once. When the client missed the answer, the device answered the client's next request with the same sequence number, which the client took for a repetition, and the client timed out. The device now repeats an answer that is not acknowledged within 3 s, or that the client refuses with T_NAK, at most three times, then ends the connection. Calimero tools showed it now and then on a connected property read.

### Documentation

- docs/serve.md: the repetition.

---

## v0.10.0

**Date:** 2026-11-07
**Previous release:** v0.9.0

## Summary

`knxctl version` prints the one-line format shared by every OT Fabric CLI, and `version --json` (or `--format json`) the matching JSON object. Shell completion now covers the values of every flag and argument with a fixed set, in bash, zsh, fish and PowerShell.

**Upgrade notes:** the output of `version` changed (see Changed). Its JSON is no longer wrapped in the `schemaVersion`/`command`/`result` envelope; scripts that read `version --format json` must read the new keys (`goKnx` is now an entry of `libraries`, `buildDate` is `built`). No other command, exit code or JSON document changed.

## Changes

### Added

- `version --json`: one line, `{"name","version","tag","commit","built","libraries","go","platform"}` in that order, `libraries` the OT Fabric libraries as `[{"name":"go-knx","version":"0.8.1"}]`, every key present (`"dev"`/`"unknown"` when unknown, `"tag": ""` without a tag). `--format json` and `KNXCTL_FORMAT=json` print the same.
- Shell completion of values: `--format`, `--priority` (low, normal, urgent, system), `--service` (service families), `--dpt`/`-t` (every datapoint type, with its name), the datapoint of `dpt describe`/`encode`/`decode`, the feature of `tunnel feature get`/`set`, the object of `property read`/`write`. `--keyring` and `keyring show` complete `.knxkeys` files and `serve --config` `.json` files; every other flag and argument (addresses, numbers, hex) completes no file names.

### Changed

- `version` prints one line, `knxctl <version> (tag <tag>, commit <commit>, built <date>, go-knx <version>, <go>, <os>/<arch>)`, without the leading `v` and with the full commit; the tag part is left out without a tag. A development build (`go build`, `go run`, `make build` off a tag) reports `dev` and the commit with `-dirty` from the toolchain's VCS stamp; `go install …@vX.Y.Z` reports X.Y.Z. It was three lines: `knxctl v0.9.0 (commit)`, the go-knx version, the Go version and platform.
- `make build` injects the version and tag only when HEAD is exactly on a tag (without the leading `v`; otherwise the binary reports `dev`) and the full commit.

### Documentation

- docs/json-output.md: the `version` object. README: what shell completion completes.

---

## v0.9.0

**Date:** 2026-11-07
**Previous release:** v0.8.0

## Summary

Built on go-knx v0.8.1 (was v0.7.0): routing flow control, TCP connections kept over an unparsable frame, KNX IP Secure session timers and 30 more datapoint types. `serve` gets `--secure-session-timeout`, and docs/serve.md now describes what the simulator does.

**Upgrade notes:** a secure `knxctl serve` now ends KNX IP Secure sessions idle for 60 s (was 120 s); set `--secure-session-timeout` to change it. Routing senders (`group write --routing`, `serve --routing`) are paced and pause after a ROUTING_BUSY, so a burst of telegrams takes longer. Exit codes and JSON output are unchanged.

## Changes

### Added

- `serve --secure-session-timeout` (default 60 s): how long a KNX IP Secure session may stay idle. It needs a secure server (`--secure-user` or `--keyring`), and zero or a negative value exits 3.
- `dpt list`, `encode`, `decode` and `serve --object` know 30 more datapoint types from go-knx v0.8.0 (239, was 209), among them 5.100, 15.000, 20.107, 21.x, 22.x, 27.001, 217.001, 222.100/101, 234.001/002, 275.100/101.

### Changed

- go-knx v0.8.1, through v0.8.0. The routing client and the server's routing honour ROUTING_BUSY (pause for the wait time, then a reduced rate), and the server queues and paces its routing indications instead of dropping those over the rate. A TCP connection (secure tunnel or `serve`) is kept when one frame's body does not parse, the tunnel client answers a DISCONNECT_REQUEST for another channel with E_CONNECTION_ID and keeps the tunnel, and it sends its secure session keep alive after 30 s idle (was 45 s). A secure server ends sessions idle for 60 s. See go-knx's release notes.

### Documentation

- docs/serve.md: the flag table lists every flag. "What is simulated" now covers TCP, busmonitor, device management of the server's device, feature services, KNX IP Secure and routing flow control; until now it listed them as not simulated.
- README: routing sends follow flow control.

---

## v0.8.0

**Date:** 2026-11-05
**Previous release:** v0.7.2

## Summary

Built on go-knx v0.7.0 and Go 1.26. Static analysis (gosec, opengrep) at low/low is clean, with every finding fixed in code. A hardening pass fixed 15 defects where flags were not checked, a peer could hang or flood a command, or the exit code or JSON output was wrong. New chaos, signal and fuzz tests cover them.

**Upgrade notes:** Go 1.26 to build. Several invalid inputs that were accepted now exit 3 (see Changed).

## Changes

### Fixed

- `property --device`: a device listing more than 256 interface objects made an object at index 256 or later come back at a wrapped index (256 as 0), so the command addressed another object. Objects past index 255 are no longer found.
- Local `property read`/`write`: a server that acknowledged the request and never confirmed it hung the command forever. `tunnel feature get`/`set` waited 3 s whatever `--timeout` said. Both now end at `--timeout` (exit 5).
- `group read --all` kept every response, so a flood (routing multicast is open to the LAN) grew memory without limit. The read now ends at the 1000th response, with a warning on stderr (go-knx v0.7.0 `WithMaxResponses`).
- A very large `--timeout` wrapped to a negative deadline, and commands exited 5 at once. Deadlines now saturate.
- Ctrl-C during a remote property access exited 5 (timeout) instead of 130.
- `--format json` streams (monitor, busmonitor, routing monitor) that failed after their records appended an indented error document. stdout is now valid JSON Lines: the error is one compact line.
- `--count -1` on `busmonitor` and `group answer` exited 0 at once. On the monitors, a negative `--count` meant no limit and a negative `--duration` meant forever. A negative `group read --all` shortened the deadline, and a negative `tunnel connect --hold` was ignored. All of these now exit 3.
- `--raw` over 254 octets, property data over 1007 octets (248 with `--device`) and a feature value over 1012 octets were refused only after connecting. A local property write then tore the tunnel down (exit 4). They are now refused before connecting (exit 3, `invalid_value`).
- `--keyring` and `serve --config` read the whole file (`/dev/zero` or a FIFO grew memory or hung). Files over 16 MiB are refused.
- `diagnose` checked credentials only after the network checks. It now checks them first (exit 3).
- `dpt list --main` outside 0..65535 returned an empty list. It now exits 3.
- Hex input accepts a `0X` prefix like `0x`.

### Changed

- go-knx v0.7.0, through v0.6.0. v0.6.0 fixed the server reconnect sequence counters, exact-endpoint channel frames and Windows UDP read errors. v0.7.0 bounds search and group read results and device management waits, keeps a cancelled access apart from a timeout, and refuses oversized frames without dropping the tunnel. See their notes. Go 1.26 (CI on 1.26 and 1.27), `go fix` applied, shared workflows v3.3.1, pflag v1.0.10.
- Interrupted commands whose cause go-knx reported as a timeout exit 130 with code `canceled`, and the message starts with "interrupted: ".
- Tests: `cmd/chaos_test.go` (noise, flood and silent peers against every network command), `e2e/signal_test.go` (SIGINT to the binary), and fuzz targets for busmonitor records, the object list, raw values, search filters and redaction.

---

## v0.7.2

**Date:** 2026-10-31
**Previous release:** v0.7.1

### Changed

- Policy 1.2: build output in `bin/` and `release/`, a per-package coverage floor, and more tests and CI. No change in behaviour.
- Built on go-knx v0.5.2.

---

## v0.7.1

**Date:** 2026-10-31
**Previous release:** v0.7.0

### Fixed

- go-knx v0.5.1: `knxctl` commands that start a local server (and the tests) no longer fail on Windows with "no port free for UDP and TCP" (see its release notes).

---

## v0.7.0

**Date:** 2026-10-30
**Previous release:** v0.6.0

Exit codes converge on the organisation table (ADR-0006). **Scripts that test for these codes must change.**

| Case | Old | New |
|---|---|---|
| Operating system refused an operation (`permission`) | 7 | 9 |
| KNXnet/IP server refused the request (`rejected`) | 9 | 6 |

All other codes are unchanged. The JSON `kind` values do not change: `rejected` stays `rejected`. Exit 7 is now reserved for a partial result, which knxctl does not produce today.

`KNXCTL_OUTPUT_FORMAT` is now accepted besides `KNXCTL_FORMAT`, which is the canonical name and wins when both are set.

---

## v0.6.0

**Date:** 2026-10-30
**Previous release:** v0.5.1

## Added

- `property read` and `property write --device IA`: remote device
  management of a device on the KNX network through a tunnel
  (A_PropertyValue_Read/_Write; the object type is found in the device's
  interface object list), connectionless or with `--connected` in a
  transport connection.
- KNX Data Secure tool access: with the device's tool key (`--tool-key`,
  env `KNXCTL_TOOL_KEY`, or the device's entry in `--keyring`) the access is
  secured (S-A_Sync, then S-A_Data with tool access); results report
  `secured`.
- `serve --tool-key HEX|keyring`: the simulator's own device accepts only
  remote management secured with that tool key. The simulator's device now
  answers remote device management, and its friendly name is writable.

## Changes

- go-knx v0.5.0.

---

## v0.5.1

**Date:** 2026-10-30
**Previous release:** v0.5.0

## Fixes

- A command interrupted before it had a result (Ctrl-C while connecting,
  for example) exits 130 with kind `interrupted`, as the sibling CLIs do;
  it was reported as an internal error (exit 10).
- `tunnel connect --hold` says on stderr when it is connected and
  holding.
- Tests: the interrupt and server-gone tests of `tunnel connect` waited
  for the server to register the connection, which happens before the
  client has its CONNECT_RESPONSE; under load the client was interrupted
  while still connecting (the flaky failure). They now wait for the
  client's own notice.

---

## v0.5.0

**Date:** 2026-10-30
**Previous release:** v0.4.0

## Summary

On go-knx v0.4.1, the go-knx API features that were missing from the CLI.

## Additions

- `property write host object pid hex`: M_PropWrite (`--start`, `--count`,
  `--instance`).
- `tunnel feature get|set host feature`: the tunnelling v2 feature
  services, by name (max-apdu, bus-connection, address, info-service...)
  or number; TCP by default, `--udp` for UDP.
- `discover --programming-mode`, `--mac`, `--service family[:version]`:
  extended search with search parameters.
- `routing monitor --keyring/--backbone-key`: secure routing and Data
  Secure, like `monitor --routing`.
- `diagnose --tcp` and the secure session flags; a `security` check lists
  the secured services and tells when tunnelling needs a secure session.
- `--priority` on the commands that send telegrams.
- `serve --programming-mode`, `--serial`, `--multicast`.

## Fixes

- go-knx v0.4.1: a server on an ephemeral port keeps TCP.

---

## v0.4.0

**Date:** 2026-10-30
**Previous release:** v0.3.0

## Summary

On go-knx v0.4.0: secure sessions over UDP, secure routing in `serve`,
and S-A_Sync with the surrogate role.

## Additions

- `--udp` on every tunnelling command: the KNX IP Secure session over UDP
  instead of TCP.
- `serve --routing` routes securely with the keyring's backbone key or
  `--backbone-key`.
- With a keyring that has a tool key for knxctl's own address, knxctl
  answers S-A_Sync and group object diagnostics: Calimero tools send their
  Data Secure group telegrams through it.

---

## v0.3.0

**Date:** 2026-10-30
**Previous release:** v0.2.0

## Summary

KNX IP Secure and KNX Data Secure, on go-knx v0.3.0.

## Additions

- `--keyring` (ETS .knxkeys) on every command that reaches the network:
  secure tunnelling as a keyring user (`--tunnel-address`, `--user-id`, or
  the first user; user 1 is the host's management password), Data Secure
  for the keyring's groups, secure routing with its backbone key.
- `--user-id`, `--user-password`, `--device-password`, `--backbone-key`
  without a keyring. Secrets default to environment variables.
- `serve --keyring/--keyring-host` and `serve --secure-user
  id:password[:address] --device-password`: a secure simulator; Data
  Secure telegrams are printed decrypted when the keyring has the key.
- `keyring show`: verify and summarise a keyring (`--secrets` to show keys
  and passwords).
- Secured telegrams are marked `[secure]` / `"secure": true`.
- docs/cli.md now covers `busmonitor`, `property read` and `keyring`.

---

## v0.2.0

**Date:** 2026-10-29
**Previous release:** v0.1.1

## Summary

KNXnet/IP over TCP, busmonitor and device management, on go-knx v0.2.0.

## Additions

- `--tcp` on every tunnelling command (`group`, `monitor`, `tunnel
  connect`, `busmonitor`, `property read`): KNXnet/IP over TCP.
- `busmonitor host`: every bus frame through a busmonitor connection
  (L_Busmon.ind), decoded from the TP1 frame; text or JSON Lines.
- `property read host object pid`: interface object properties with local
  device management (`--start`, `--count`, `--instance`); objects by type
  number or `device`, `router`, `knxnetip`.
- `serve --no-tcp` and `serve --concurrent-busmonitor`.

---

## v0.1.1

**Date:** 2026-10-29
**Previous release:** v0.1.0

## Fixes

- `knxctl version` reports the module version of builds made with
  `go install github.com/otfabric/knxctl@vX.Y.Z` (it said "dev": such
  builds carry no link-time version).

---

## v0.1.0

**Date:** 2026-10-29
**Previous release:** none (first release)

## Summary

knxctl, a command-line tool for KNX over KNXnet/IP: discover and inspect
gateways, monitor group telegrams, read, write and answer group objects,
encode and decode datapoint types and frames, and run a simulated KNXnet/IP
server. Built on go-knx v0.1.0.

## Additions

- **Discovery and inspection:** `discover` (multicast search,
  `--extended`, `--unicast` directed search, `--repeat`), `describe`,
  `diagnose` (directed search, description, services, tunnel connect,
  heartbeat, disconnect; exit 1 when a check fails), `tunnel connect`
  (`--hold`, `--heartbeat`, `--tunnel-address`, `--nat`).
- **Monitoring (passive):** `monitor`, `group listen [group...]` and
  `routing monitor`, through a tunnel (`--gateway`, `KNXCTL_GATEWAY`) or
  routing (`--routing`, `--multicast`), decoding values with `--map
  group=dpt` and `--dpt`; `--count`, `--duration`; JSON Lines with
  `--format json`.
- **Group communication (transmits):** `group write` and `group respond`
  (DPT values with `--dpt`, booleans without, `--raw` octets, `--small`
  6-bit values), `group read` (`--all` window; exit 5 without a response),
  `group answer` (answers reads like a device with the R flag).
- **Offline:** `dpt list`, `dpt describe`, `dpt encode`, `dpt decode`;
  `decode` of KNXnet/IP frames and cEMI frames (`--cemi`).
- **Simulator:** `knxctl serve` with group objects from `--object
  group[+group]:dpt[:flags][=value]` or a JSON configuration (`--config`,
  docs/serve.md); tunnelling, discovery, optional routing; every telegram
  printed.
- **Output:** text, table and versioned JSON (`schemaVersion` 1.0), a JSON
  error document on failure, stable exit codes (docs/exitcodes.md); a hint
  for negative values read as flags (`--`).

## Verification

- Tests drive `cmd.Run` in process against real go-knx servers on
  127.0.0.1 and against `knxctl serve`; routing tests over multicast
  loopback (required in CI with `KNX_REQUIRE_MULTICAST=1`).
- Whole-module coverage gated at 85 % (`make coverage`).

---
