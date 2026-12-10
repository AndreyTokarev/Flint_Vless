# Changelog

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow [SemVer](https://semver.org). The current version is in `kit/VERSION`; every version has a `vX.Y.Z` git tag. [Русский](CHANGELOG.md)

Versions before 1.0.0 were assigned afterwards from the commit history.

## [1.16.3] — 2026-12-10

### Fixed
- **The demo script could leave an invented local name in the router's real list.** `tests/demo.sh` writes `nas01 → 192.0.2.120` (a documentation-range address) so that the real NAS never reaches a screenshot, and relied on the `/etc/xray` snapshot that `restore_state` restores. An interrupted run left that name in the real settings, the next snapshot made it legitimate, and the router answered `nas01.local` with two addresses: the real one and a dead one. A client that got the dead one waited for a timeout — which is what "nas01 loads too slowly" looked like. The `/etc/xray/dns-hosts` file is now saved and restored explicitly as well, after the snapshot, and dnsmasq rereads the list.
- On the router the value is fixed: `nas01 → 192.168.0.145`, `nas01.local` returns one address, and the page opens in 7–11 ms.
## [1.16.2] — 2026-11-10

### Fixed
- **Buttons in the panel no longer "load forever".** An action ran inside the HTTP request, and changing a server, turning the VPN on or refreshing a subscription ends with `flint-node apply` — an Xray restart that waits for the transparent port to be free of TIME_WAIT sockets. That is up to four minutes, while uhttpd kills a CGI much earlier, so the page never arrived and only opening the home page by hand helped. The slow actions (server, routing, VPN, subscriptions, own servers and sites, TLS fingerprint, mux) now run in a separate process: the panel answers in half a second, says "Working…" and reloads itself until it can show the result.
- **Uploading settings hung as well.** `start-stop-daemon` was called without `-b`, and without it the program runs in the foreground, so the request waited for the whole import (measured: 75 s). With `-b` control comes back at once, but `-b` also sends the output to /dev/null, so the report is written by a separate `flint-import-bg` rather than by the command itself.
- The helpers `flint-panel-bg` and `flint-import-bg` exist because `start-stop-daemon` refuses to start `/bin/sh` ("is already running") and cannot pass an environment, and building a shell command out of request parameters is not acceptable.
## [1.16.1] — 2026-11-09

### Changed
- **The documentation is split into pages.** The README was a single 778-line file where installation, the panel, DNS, ad blocking, the Telegram proxy, backups, commands and troubleshooting followed one another, and reading it whole was unpleasant. The README is now a short entry point (about 140 lines): what it is, features, quick start, screenshots, the diagram and a table of links to eight pages in `docs/en/`: [Installation](docs/en/install.md), [Web panel](docs/en/panel.md), [Servers and subscriptions](docs/en/servers.md), [DNS and ad blocking](docs/en/dns-adblock.md), [Telegram proxy](docs/en/telegram-proxy.md), [Maintenance](docs/en/maintenance.md), [Troubleshooting](docs/en/troubleshooting.md) and [How it works](docs/en/internals.md). Every page has a table of contents linking to its own sections and links to its neighbours; all of them were checked by a script for missing files and anchors. The Russian documentation is split the same way (`docs/`), with no text lost.
- "Troubleshooting" was rewritten: the symptom table is fuller (`n/a` on the Status tab, the proxy on a busy port), and there are separate sections on slow server switches caused by `TIME_WAIT`, a forgotten PIN, devices that bypass the router, and the limitations — including the note that changing VPN settings drops connections for a few seconds.
- The `flint-*` usage text no longer depends on line numbers: it is taken from the `# Usage:` block in the comment above the code (it used to be `sed -n '8,15p'`). `flint-adblock` and `flint-sub-update` now print their usage in full instead of losing the last line.
- Line endings in `kit/` are LF again, as `.gitattributes` declares: on Windows the working copy used to get CRLF, so git showed whole files as changed and `sh -n` on the router refused to parse them (only the `sed` in `deploy.ps1` saved the day).

### Fixed
- **The subscription update broke on a provider that answers Happ with a config instead of links.** GruVPN started replying to `User-Agent: Happ/1.0` (the one the updater sent) with a whole Xray config in JSON, 523 KB, and not a list of links. The parser found no `vless://` at all, so every attempt ended with "no supported servers in the subscription" — while the same subscription returned 65 links, 62 of them usable, to any other client. The profile name and the limits still come from the Happ answer; when that answer is a config rather than a list, the script asks again as a plain client. Checked on the live subscription: the list went from 29 to 41 servers and the error is gone.
- **The Status tab waited up to 8 seconds for the exit address.** The address is fetched through the VPN, so while the tunnel did not answer the tab opened exactly at the timeout — which looked like a hung panel. The last answer is now cached for two minutes (a working tunnel refreshes it, a broken one shows the previous address or `n/a` at once) and the timeout is down to 4 seconds. Measured: 8.5 s on every request before, 0.5 s now, 1.0 s in the worst case.
- **A server that does not answer is no longer chosen on failover.** Almost every provider name is a DNS balancer with several addresses, some of them dead: Xray resolves the name per connection and lands on a dead address about a third of the time. That is where "sometimes it works, sometimes it does not" came from. For checking there is now `tools/switch-server.sh`: it switches the server on the router, verifies that traffic really passes, and puts the previous server back by itself when it does not (it runs detached through `start-stop-daemon`, so a dropped connection on the computer cannot leave the router on a dead server).
- **The GitHub releases lagged behind the tags.** A tag was pushed but no release was written: the Releases page still showed `1.10.0` as the latest while tags had reached `v1.16.0` (versions 1.11–1.16 existed as tags only and were invisible in the release list). Releases for those six versions have been published from the CHANGELOG sections, and `.github/workflows/release.yml` closes the gap for good: pushing a `vX.Y.Z` tag makes it take that version's section from `CHANGELOG.md` and publish the release, and with no such section it **fails** rather than leave a release without notes. The workflow is described in [CONTRIBUTING.md](CONTRIBUTING.md).
- Tests no longer leave the Telegram proxy switched off: a scenario remembers what ran before the run and puts it back (`tests/router/lib.sh`).
- The test wrappers (`tests/run.ps1`, `tests/run.sh`) now finish when the router briefly disappears: the deadline is checked before talking to the router, not after, so an unreachable router no longer parks the wrapper until it is killed by hand.
- `tests/router/job.sh` keeps its log and run id: without them the wrappers never saw the "run finished" marker and could not pick up a finished run (the scenarios themselves passed).
- Two checks in the panel scenario no longer depend on the router's state: the proxy switch is compared with the current state, and "a busy port" accepts a range refusal too (the router's only candidate is port 443, where Xray listens). The scenario now has 129 checks.

### Added
- The license explained in plain language: an "In short" block at the top of [LICENSE](LICENSE), [LICENSE.ru.md](LICENSE.ru.md) and [LICENSE.en.md](LICENSE.en.md), a short terms notice at the top of both READMEs, a section index in `LICENSE`, and a pointer from it to the summaries.
- Crediting the original is mandatory when reusing a part of the code, not only for a full fork: the "Notices" section of `LICENSE`, "Name and logo" and "Mandatory condition" in the summaries were made explicit. Forks and builds that use the project's code must say so honestly.
- Machine-readable license tags `SPDX-FileCopyrightText` and `SPDX-License-Identifier: LicenseRef-Flint-VPN-Noncommercial-1.0` in the scripts, init scripts and the panel: a company's license scanner sees the noncommercial terms automatically.
- The README now says it plainly: the source is open, but the license is noncommercial (source-available, not OSI).

### Documentation
- `docs/code-review-1.10.md` — review of the project at 1.10.0: three findings about blocking circumvention (outdated Xray 1.8.7 and the pinned `v1.8.24`, both older than the REALITY fix in v25.6.8; the DoH mode that does not help when the resolver name is blocked; the parallel-TLS profile of a transparent gateway), plus state file lists, command usage text, line endings, panel size and the test wrapper.
- `docs/improvement-plan-1.10.md` — improvement plan with code sketches, checks, effort and risks for every finding; stages 1.11.0 (Xray and DNS), 1.12.0 (structure), 1.13.0 (tooling).
- `docs/research-bypass-2026.md` — research on circumvention transports (Xray/REALITY, XHTTP, FinalMask, alternatives; what the Russian DPI does in 2025–2026; conclusions grouped as works today / add next / watch / dead end) with source links and confidence tags.

## [1.16.0] — 2026-10-11

### Fixed
- **Both addresses on the Status tab were gone** ("IP via VPN" and "Provider IP" showed `n/a`). The address of the service that reports the external IP is defined in `lib.sh`, and the panel never sourced that file: the variable was empty and curl was asked for an empty URL. Sourcing `lib.sh` as a whole is not an option — it defines its own `t()`, `fail()` and `lock()` while the panel has its own, and pulling it in silently broke the settings import (the page kept rendering). The value is defined in `ui.sh` now, and `flint.env` can still override it.
- **Failover undid a server the user had chosen by hand.** Switching a server restarts Xray, the tunnel needs a few seconds, and the health check that runs in that moment saw a dead tunnel and moved to another server — which is why the panel showed the previous one. `flint-node apply` now records when the switch happened and the watchdog leaves the next two minutes alone.
- Waiting for a free port before starting Xray goes in four rounds instead of a single window: sockets from earlier connections release the port gradually, and giving up meant staying on the old server.
- **The `panel` scenario checked for something the page does not contain**, so it failed on a healthy panel: the address checks look at the value now (the address of the service is not printed in the HTML), and the import diagnostics print the size of the answer and whether the uploaded file reached the router.

### Added
- **The panel screenshots are refreshed with one command.** `tests/demo.sh` on the router fills the panel with invented data and saves every tab in both languages, and `tools/screenshot.js` captures them through a headless browser (Chrome is driven over its DevTools protocol, with no third-party packages). The data is deliberately made up: documentation IP ranges, invented servers and keys, and the addresses the panel reads from the router are replaced with `192.0.2.10`, so neither the external address nor the household's device addresses reach a published picture. The demo restarts nothing: Xray is not touched. Every screenshot in the READMEs is refreshed and `whitelist.png` is gone — that is a collapsed section inside the Servers tab, not a screen of its own.
- **The service the router asks for its own external address is a setting** (`IP_LOOKUP` in `/etc/xray/flint.env`, `https://ifconfig.me` by default); it used to be written in four places.
- `tools/check.ps1`, the local equivalent of the CI job: it runs on a developer machine what GitHub Actions runs.
- **A measurement of parallel TLS connections** — `tests/tls_parallel.sh` (read-only: it looks at the connection table and writes a log) and the report `docs/measurement-parallel-tls.md`. The first sample showed up to eight devices connected to one address at once, so the "more than three connections to one address" condition holds on this line. The decision about mux stays as it was: off by default, with an automatic rollback.
- **The panel and the READMEs explain what to do when the encrypted DNS stops working** (plan item I.2): another DoH server does not help when the resolver's name is blocked; the order is to check that DNS is the problem, try DNSCrypt, then the tunnel mode, with plain UDP as the last resort.
- The `tests/router/adblock.sh` scenario: it checks that ad blocking survives a restore. The filter list URLs, your rules and exclusions live in `/etc/xray` and are part of a backup, while the downloaded filter cache in `/etc/flint-adguard` is not; the scenario deliberately throws the cache away and verifies that AdGuard Home downloads the lists again, that blocking answers, and that the original cache is put back.
- A pre-commit secret check (`tools/check-secrets.sh`, hook `.githooks/pre-commit`): it refuses to commit a subscription link, the panel PIN, a Wi-Fi password or a private key. Enable it once: `git config core.hooksPath .githooks`.
- Router-free checks (`tools/check-scripts.sh`) and CI (`.github/workflows/checks.yml`): the syntax of every kit script, the absence of CRLF, the Xray template being valid JSON, a warning about a placeholder nobody substitutes, and `shellcheck`.

### Note
- **The improvement plan is closed**: all sixteen items of `docs/improvement-plan-1.10.md` are done or deliberately left with the reason written down. The tunnel DNS mode stays off and marked experimental: some servers do not answer through the tunnel, and the router then returns to the previous mode.

## [1.15.0] — 2026-10-11

### Fixed
- **The panel served the settings file without a PIN.** While splitting the panel, the settings export lost its condition line and ran on **every** request: the answer was the file with subscriptions and servers — without a password, to anyone — and the login form was never shown. That was a leak, not cosmetics. The export now lives in `ui.sh` behind the check "the PIN is right **and** the request really asks for the export", and the entry point ends the request when the PIN is wrong (`return` in a sourced file ends only that file).
- **The panel page was rendered twice** — the PIN form appeared one after another. The page header and the login form were left in both `panel.cgi` and `ui.sh`; the markup is now in `ui.sh` only, and `panel.cgi` sends the HTTP headers **before** sourcing it (a CGI response whose first line is not a header is rejected by the server — that was the 502).
- **The installer did not upgrade an old Xray.** A reflash (or `opkg install xray-core`) brings back the GL.iNet build 1.8.7, and REALITY before v25.6.8 does not imitate the target's post-handshake records, so active probing can tell such a router apart. The installer replaced Xray only when it was **missing**; it now compares the version and replaces anything older than 25.6.8.
- **Needless Xray restarts.** The service was restarted on every apply, even when the config was byte for byte the one already running. A restart is not free: it drops every LAN connection, and Xray binds the transparent port without `SO_REUSEADDR`, so the sockets the LAN left in TIME_WAIT (about a minute each) keep the new process from taking the port — a server switch took 80–110 seconds. The running config is remembered in `config.json.running` (the file is in both lists) and a match leaves the service alone.
- **Loading settings through the panel broke the connection.** The import ran inside the CGI request and ended with an Xray restart, so uhttpd dropped the request: the browser showed a broken page although the import had worked. The panel now takes the file, answers at once and starts the import separately with `start-stop-daemon` (the firmware has neither `setsid` nor `nohup`, and a plain `( … ) &` is killed with the CGI). Without `-b`: that option closes the output and the status file stayed empty.

### Added
- The `panel` scenario checks what was missing: no export without a PIN, with a wrong PIN or with a right PIN alone; with the right PIN and `export=1` it happens and is not a page; the login page and an open page each render **once** (one `DOCTYPE`, one PIN form, one `layout`); the settings upload answers at once and its result is checked in the status file.

### Note
- Operations that really change the config (choosing a server, switching the routing mode, importing settings) still need a new Xray process and therefore briefly interrupt the LAN while the port is held by sockets from earlier connections. Left as is by decision; the way to remove this entirely — keeping the transparent port held across a restart — is written down in the plan.

## [1.14.0] — 2026-10-11

### Added
- **The TLS fingerprint is settable from the panel and the console.** `flint-node fingerprint [chrome|firefox|safari|edge|random]` — which browser the router claims to be to the REALITY server. It used to be hard-coded in the template (`firefox`) and changed only by editing a file. The choice is on the Servers tab.
- **Connection multiplexing (mux) is off by default.** `flint-node mux [on|off] [concurrency]` and a button on the same tab. To be honest about it: the Xray documentation says mux reduces the number of handshakes but does **not** raise the speed, and usually lowers it for video and downloads; on a test against the user's server traffic did not go through the tunnel with mux at all. Turning it on therefore tests the tunnel first and **turns mux back off by itself** when a page does not load: the router is not left without a VPN.
- The options live in `/etc/xray/xray-opts` (`key=value`) and are part of a backup and of the panel's settings file; the `settings` scenario checks that the file is not missing from either list.

### Fixed
- **The main cause of failures when switching a server, and during installs: port 12345 held by TIME_WAIT sockets.** Xray binds the port without `SO_REUSEADDR`, and procd respawns the service. A restart therefore failed with "address already in use" although nothing was listening: an install reported "Config did not come up" on a healthy router, and a server switch silently did not happen. Xray is now stopped first, the port is waited for (up to 90 seconds, with a message in the log) and only then is the service started; if the config still does not come up, the previous one is restored. Three switches in a row were verified: about 16 seconds each, all successful.
- **`flint-sub-update` no longer repeats the same code in three commands.** Adding a subscription, changing its link and updating all of them did the same things: download, remember the server count, rebuild the files, apply the config. These are shared steps now (`fetch_one`, `write_changed`, editing the list through `subs_edit`), so each command says what it does. A bug surfaced on the way: the "servers: N" message had an empty count, because the number was computed in a subshell while the message was built before that.
- The `failover` scenario prints how many sockets are in TIME_WAIT on the port, and the `panel` scenario prints what the panel answered to the settings import: these lines show the cause, not only the fact of a failure.

## [1.13.0] — 2026-10-11

### Changed
- **The web panel is split into parts.** `panel.cgi` used to be a single 763-line file mixing the markup, the handling of some thirty actions and all nine tabs. `panel.cgi` is now a 250-line entry point, next to it live `ui.sh` (markup, language switch, the PIN gate, the settings export) and one file per tab: `status.sh`, `subs.sh`, `servers.sh`, `own.sh`, `dns.sh`, `routing.sh`, `adblock.sh`, `telegram.sh`, `settings.sh`. They live in `/usr/share/flint/panel/` and are sourced rather than run: they are fragments, and the syntax check skips them. Behaviour and markup did not change: the `panel` scenario still gives 130 checks, every tab answers with 200, and the PIN gate, the PIN change, the export and the import work.

### Fixed
- **An exported settings file is accepted by the import again.** While splitting, the `Content-Type: text/plain` line ended up inside the export block, so the file began with it and `flint-settings import` refused to read it ("This is not a Flint VPN settings file"). The entry point sends the headers now, and the export sets a flag that keeps the HTML headers from following it.
- **The panel parts no longer end the whole request**: inside the sourced files `exit 0` became `return 0`, otherwise the first return (the login form) cut the whole response short and the browser got an empty page.
- **The `panel` scenario no longer depends on traces of an earlier run**: the test site is removed before the import check, otherwise it ended up in the exported file and the "the site is gone after the import" check failed on the test's own leftover rather than on the panel.
- The `failover` scenario prints the state of the interception rules after a server switch, so the line shows whether the config brought the firewall rules back.

## [1.12.0] — 2026-10-11

### Added
- **One list of user settings** — `/usr/share/flint/settings-files`. The list of files the settings file carries used to be written inside `flint-settings`, while a second list (`kit/state-files`) lived next to it for backups, and the two were never compared: a new state file was easy to add to one and forget in the other, and the setting silently stopped travelling. `flint-settings` reads the shared list now, and the `tests/router/settings.sh` scenario checks that both lists agree and that no file in `/etc/xray` is left out of both.
- **Locking by a live process** (`lock` in `lib.sh`): the lock directory holds a pid. Locks used to expire by age (`find -mmin +10`), so a slow subscription update could lose its lock and a second run would start in parallel. The test scenarios use the same rule: a `/tmp/flint-test.lock` left by an interrupted run is now removed instead of blocking every check for good.
- **The Xray transparent port is read from the template**: `firewall.user` and `install.sh` take it from `/etc/xray/template.json` instead of repeating the number. It used to be written in three places, and changing one broke traffic interception.

### Changed
- The installer waits for the previous Xray to release its ports (transparent, 1087, 1080) before applying a node: a race on a redeploy reported "Config did not come up" on a healthy router and failed the install.
- The `/etc/xray` snapshot in test scenarios is more visible: when it is missing, the scenario says outright that the router may be left with test settings.

### Fixed
- The `failover` scenario no longer demands one exact "first" server: it checks that the fake server is gone and that the current server is in the list (with the choice by latency the order differs, and the old check failed on a healthy router).

## [1.11.0] — 2026-10-11

### Added
- **Xray is updated to 26.3.27**: the version and its SHA-256 are pinned in `install.sh`, the archive is checked by that sum, and the previous binary is kept as `/usr/bin/xray.previous`. Xray below v25.6.8 does not imitate the post-handshake records of the cover site, so active probing can tell REALITY apart (that is what the Aparecium tool does). The server needs the update too: with a provider server older than v25.6.8, updating only the router changes nothing.
- **The "Through the tunnel" DNS mode** — a fourth mode in `flint-dns` and a card on the DNS tab: dnsmasq asks the Xray input (`127.0.0.1:15353`) and queries leave through the VPN. It is the only mode that survives a provider blocking DoH and DNSCrypt by the resolver name; like the others, it checks the new setup and rolls back. Needs a working VPN and Xray v25.6.8 or newer on the server.
  > **State: experimental, off by default.** On the test router it did not answer reliably: the query reaches Xray, but the answer does not always come back through the tunnel, and the mode rolls back to the previous one — that is the check working as intended, not a breakage. Use DoH or DNSCrypt; this mode is finished separately.
- **Three guards against "the router left without VPN"**: the tunnel DNS port is checked to be free before switching (on GL.iNet port 5353 belongs to `avahi`, so the input lives on 15353); `flint-node` refuses a config that did not come up or does not pass traffic and restores the previous one; `install.sh` puts the previous Xray binary back if the new one does not start.
- **The watchdog switches DNS back to DoH** when the tunnel mode stops answering: otherwise dnsmasq waits for an answer that will never come and the whole network loses name resolution. The input check and the check through dnsmasq are separate, so the watchdog does not depend on DNS itself.
- **Server replacement by latency**: `flint-node probe` measures the connection time to every server (`code<TAB>ms`, sorted by time), `flint-node fastest` returns the quickest one, `flint-node probe-mode fastest|first` sets the rule, and the Servers tab gained a "Switch to the fastest" button. The measurement uses the same SNI as the working tunnel: without it the cover server closes the connection, so a plain TCP handshake measures nothing. Nodes that did not answer are shown as `-`, and they are still tried at failover — the measurement only changes the order.

### Changed
- The install prints the Xray version and a warning when it is older than 25.6.8.
- `flint-dns` has `answercheck` and `forwardercheck` commands, used by the watchdog.

### Fixed
- **Critical: switching servers when the current one disappears.** In `flint-node pick()` the current code was not cleared, so the router tried to apply a config for a server that no longer exists: empty address and port, invalid JSON (`invalid character ','`), a failed apply, and the router left on the previous config with a "current" code that is gone. The code is cleared now and the first available server is used (or the quickest one in `fastest` mode).
- The tunnel DNS input can no longer land on a busy port: that broke the Xray start (a restart loop) and left the router without VPN and with an overloaded control plane.
- The `nonIPQuery` option, deprecated in Xray 26.x, is gone; the outgoing DNS query is sent directly, otherwise Xray tries to resolve the server address through itself and no answer comes back.
- The config check no longer fails an install because of a slow server: a rollback happens only on a clear start failure (the port is not listening), while "no traffic" is a warning.
- The `subscription` and `failover` scenarios wrote their output to `/tmp/flint-test.log` — the same file the test wrapper writes — and deleted it at the end, so results went missing. They have their own file now.
- `tests/run.ps1`: `$PSScriptRoot` is empty when started through `powershell -File`, so the path comes from the invocation; a lock now prevents two runs from one machine.
- The `failover` scenario demanded one exact "first" server code; it now checks that the fake server is gone and that the current server is in the list.

## [1.10.0] — 2026-10-07

### Added
- Telegram proxy: a Telegram tab — an MTProto proxy on the router ([tg-ws-proxy-rs](https://github.com/valnesfjord/tg-ws-proxy-rs)), so Telegram works without the VPN: on devices without VPN, while the VPN is off, and without spending subscription traffic. "Add to Telegram" buttons for the Flint network, the main router's network and the internet; switches for the route to Telegram (directly or via VPN), the Cloudflare fallback and access from the internet; port, FakeTLS masking, a new secret and a proxy check. The proxy archive (v2.5.2, aarch64) is kept in the repository, in `kit/bin/`, and a deploy installs it without a download, checked by SHA-256. If the kit lacks it, the router downloads the same version from GitHub when the proxy is turned on. On the router: `flint-tg`. The settings go into backups and the settings file.
- Advanced Telegram proxy settings, as in the desktop tg-ws-proxy: own secret (can be carried over from another proxy), data center addresses, own Cloudflare domains and Cloudflare Worker, TLS to Cloudflare off, the WebSocket pool, the proxy log (off, on, verbose) with the last lines on the tab, and a check for a newer version on GitHub.
- Flint VPN survives a firmware upgrade with Keep Settings: `install.sh` puts the list of its files into `/lib/upgrade/keep.d/flint` (settings, scripts, panel, services and their autostart, Xray and the geo databases, the Telegram proxy, cron), and `sysupgrade` carries them over to the new firmware. A deploy ends with a check by `sysupgrade -l`; the README has a Firmware upgrade section.

### Changed
- README and screenshots updated for Devices without VPN and Local names on the Routing and DNS tabs.
- README: a detailed walkthrough of how the Telegram proxy works; screenshots retaken, with the Telegram tab added.

### Fixed
- `tests/run.ps1` without a scenario list could not follow the run: the run id got a trailing space and did not match the one on the router.

## [1.9.0] — 2026-10-05

### Added
- Devices without VPN: Routing → Devices without VPN — the chosen devices (by MAC) always go online directly, the rest still go via VPN. On the router — `flint-node direct`. The list is part of the settings file.

### Changed
- QUIC (UDP 443) is dropped by a separate `FLINT_QUIC` chain instead of a rule in `FORWARD`, so devices without VPN keep it; the old rule is removed on update.

## [1.8.1] — 2026-10-04

### Changed
- `install.sh` no longer shows the firmware firewall warnings (`[!] ...`) about GL's own rules; a failed firewall reload is still shown and stops the install.
- `tests/run.ps1` / `tests/run.sh`: install and the scenarios run in the background on the router (`tests/router/job.sh`); the script follows the log and survives a dropped connection. Running the same code with the same scenarios again follows the run in progress or the finished one instead of starting over; `-Force` / `--force` starts a new run. The `deploy -KeepKit` / `--keep-kit` switch is replaced with `-UploadOnly` / `--upload-only`: upload the kit without installing.

## [1.8.0] — 2026-10-04

### Added
- Uninstall Flint VPN: `uninstall.ps1` / `uninstall.sh` (on the router — `kit/uninstall.sh`). A backup runs first; network, Wi‑Fi and the firmware stay, devices go online directly.
- Local names for network devices in the panel: DNS → Local names (`nas01` → IP; `nas01.lan` and `nas01.local` work too). On the router — `flint-dns hosts`. The names are part of the settings file.

### Changed
- Completed audits and refactoring plans moved to `docs/archive/`.
- `LOCAL_HOSTS` in `flint.env` only seeds the local names on a fresh router; on update the existing names move to the panel.
- `restore.ps1` / `restore.sh` bring back every panel setting from the backup: the chosen server, VPN and routing modes, DNS, local names, ad blocking state, intervals and the watchdog. Before, only `flint.env`, servers, sites and ad blocking lists were restored.
- `flint-settings export <dir>` exports the settings from a copy of `/etc/xray`, e.g. from a backup.

### Fixed
- A redeploy no longer resets the routing mode chosen in the panel to `ROUTING` from `flint.env`.

## [1.7.2] — 2026-10-04

### Changed
- Panel tab order: Status, Subscriptions, Servers, Own servers, DNS, Routing, Ad blocking, Settings.
- The README screenshots are re-shot for the current design; the DNS and Settings tabs are added.

## [1.7.1] — 2026-10-04

### Changed
- DNS tab: removed the "Turn on …" buttons that duplicated "Use …".

## [1.7.0] — 2026-10-04

### Added
- DNS modes on the new DNS panel tab and in `flint-dns`: DoH (default, as before), DNSCrypt and plain DNS over UDP. Each mode keeps its own server; switching the mode does not reset it.
  - DNSCrypt: AdGuard DNS (filtering and not), Quad9 (filtering and not), dnscry.pt (Moscow, Stockholm) or your own `sdns://…` stamp. A fallback when DoH is blocked on the network.
  - UDP: Cloudflare, Google, Quad9, AdGuard DNS, Yandex, the main router's DNS or your own IP addresses. dnscrypt-proxy is stopped in this mode.
- A new DNS setup is checked; if it does not answer within 15 seconds, the previous one comes back.

### Changed
- The DNS settings moved from Settings to the DNS tab; the DNS link on Status leads there too.
- The dnsmasq upstream is set by `flint-dns` instead of the installer, so the chosen mode survives a redeploy.

## [1.6.0] — 2026-10-04

### Added
- DNS server (DoH) choice in the panel (Settings → DNS server) and with `flint-dns`: Cloudflare (default, as before), Google, Quad9, AdGuard DNS or your own `https://…` address. A new server is checked; if it does not answer, the previous one stays. The choice survives a redeploy and goes into the settings file.
- Status: besides the IP via VPN, the provider IP (before VPN) is shown, and the current DNS server.

### Changed
- The dnscrypt-proxy config (`/etc/dnscrypt-proxy2/flint-doh.toml`) is now written by `flint-dns` instead of being copied by the installer.
- README: PIN change, moving settings with a file, "Sites without blocking" and "Recently blocked", fixed addresses for main-network devices, new troubleshooting rows.

## [1.5.5] — 2026-10-04

### Fixed
- PIN change: characters other than letters and digits are rejected with a message instead of being silently dropped (`ab#12` used to be saved as `ab12`).

## [1.5.4] — 2026-10-04

### Changed
- Restored the previous panel logo: SVG mark and text (`UI_TITLE` / `UI_TAGLINE`), as before 1.5.3.

## [1.5.3] — 2026-10-04

### Changed
- Panel logo and favicon: new skeleton-pirate brand image instead of the SVG mark and text. `UI_TITLE` remains the browser tab title.

## [1.5.2] — 2026-10-04

### Added
- Settings tab: change the panel PIN (current, new and confirmation). The PIN is written to `flint.env` on the router; a deploy from the computer will use the PIN from `config/flint.env` again.

## [1.5.1] — 2026-10-04

### Changed
- The "YOUR NETWORK. YOUR RULES." strip at the bottom of the panel is no wider than the menu and content instead of the whole window.

## [1.5.0] — 2026-10-04

### Added
- Settings tab: export the settings to a file and import them from a file (works from a phone too). The file holds subscriptions, own and manual servers, sites, ad blocking, modes and intervals; the PIN and network (`flint.env`) are not included, so the file also fits another Flint. Import replaces these settings and applies them at once; the previous ones stay in `/tmp/flint-settings-prev.txt` until a reboot.
- Command `flint-settings export` / `flint-settings import [file]`.

### Fixed
- Test scenarios no longer run at the same time (lock `/tmp/flint-test.lock`), each has its own `/etc/xray` snapshot, and `/etc/xray` is never removed without one. Two parallel runs could wipe the router's settings before.

## [1.4.0] — 2026-10-04

### Added
- Ad blocking tab: a "Sites without blocking" card — the site and its subdomains are not blocked (an `@@||site^` exception). Ads from other domains on that site are still blocked at the DNS level.
- Next to it, a "Recently blocked" list (domain and device) with an Allow button, to find the domain a broken site needs. AdGuard Home keeps the last 1000 queries for it in memory only; command `flint-adblock blocked`.

### Changed
- The panel reads `/etc/xray/flint.env` directly; the deploy removes the `/usr/share/flint/env` link.
- The panel takes the action from the request parameter itself: hidden `a=` fields are gone from every form, and parameters are read only in their action's branch.
- On the Servers tab, manual servers next to a subscription are titled "Manual" instead of repeating "Servers".
- `flint-adblock` parses AdGuard Home replies with `jsonfilter` instead of regular expressions; the installer checks that `jsonfilter` is present.
- New `tests/router/panel.sh` scenario: panel tabs and the main actions through `panel.cgi`. Scenarios no longer start when `/etc/xray` could not be snapshotted (the scenario's exit could wipe it before).

## [1.3.0] — 2026-10-04

### Removed
- `kit/upstream-access.sh`: the deploy sets up access from the main router's network from `UPSTREAM_IF` / `UPSTREAM_NET` in `flint.env` (the script had the network and interface hard-coded). After a network change, edit `flint.env` and redeploy.

### Changed
- Migrations from older kits (`gru-*` leftovers, `#@` groups in `nodes.conf`) moved from `install.sh` to `kit/migrate.sh`; each one says when it can be deleted.
- dnsmasq settings and firewall rules are applied with one `uci batch` instead of dozens of separate `uci set` calls; the resulting settings are the same.
- `flint-node` and `flint-custom` no longer use `set -e`: failures to write files or restart Xray are checked explicitly with a clear message. Only `install.sh` keeps `set -e`.

## [1.2.2] — 2026-10-04

### Changed
- The user files (`flint.env`, servers, subscriptions, sites, ad blocking) are listed once, in `kit/state-files`. Deploy, backup, restore and the installer read it; before, the list was copied into seven places.
- The backup pulls these files as one archive, `backup/<date>/state.tar.gz` (one connection instead of nine), and unpacks it into `config/`.
- `tests/run.ps1` / `tests/run.sh` deploy the working copy first, so every scenario checks the current code. `deploy` got a `-KeepKit` / `--keep-kit` switch.

## [1.2.1] — 2026-10-04

### Fixed
- A redeploy no longer replaces subscription servers with a stale copy: `config/nodes.conf` holds only manually set servers, and an old file with `#@` groups no longer overwrites existing `nodes.d/<id>.conf` files.
- A `nodes.d/<id>.conf` file of a subscription that is not listed (e.g. after a restore) no longer works invisibly: its servers are not used, and the file is removed on update.
- `flint-custom del` exited with an error when the deleted server was not the current one.

### Removed
- `tools/sub2nodes.py`: the router builds the subscription server list itself, no Python needed on the computer.

### Changed
- The server file layout and line parsing live in one place (`/usr/share/flint/lib.sh`), used by `flint-node`, `flint-custom`, `flint-sub-update`, the firewall and the tests.

### Added
- Second code quality audit and fix plan (in Russian): `docs/archive/code-quality-audit-1.2.md`, `docs/archive/refactoring-plan-1.2.md`.

## [1.2.0] — 2026-10-04

### Changed
- Each subscription's servers live in `/etc/xray/nodes.d/<id>.conf`, own servers in `nodes-custom.conf`, manual ones in `nodes.conf`. The `#@` markers in a single file are gone.
- On install, a legacy `nodes.conf` with `#@` groups is split into files (a copy is kept as `nodes.conf.bak`).
- Backup, restore and deploy carry the `nodes.d/` directory.

### Added
- Code quality audit and refactoring plan: `docs/archive/code-quality-audit.md`, `docs/archive/refactoring-plan.md`.

## [1.1.2] — 2026-10-04

### Changed
- Panel styles moved to `/panel.css`.
- Panel actions go through an `a=` parameter (one `case` instead of a long `elif` chain).
- The panel reads state via `flint-node current`, `flint-sub-update status` and `flint-watchdog last`, not by opening `/etc/xray/` files directly.

## [1.1.1] — 2026-10-04

### Added
- Router test scenarios: `tests/router/` and `tests/run.ps1` / `tests/run.sh` wrappers (no-servers mode, subscription, own server, failover when the current server disappears).
- Shared library `/usr/share/flint/lib.sh` (`t`, `node_lines`, `host_of`).

### Changed
- `flint-node apply` picks the server itself: the current one if it is still listed; otherwise the first with a switch message; otherwise the no-servers mode. Firewall and watchdog treat a missing `config.json` as "no servers".
- Panel header: logo on the left, the RU | EN switch and "Sign out" in the top right on desktop and phone. The login page has the language switch at the top right too; the version moved to the bottom, under the motto.
- The Ad blocking tab explains where ads remain and who bypasses the blocking.
- README: a "Where ads remain" section, a "Devices on the network" section in the English README; screenshots re-shot, a "No servers" screen added.

### Fixed
- The "Add a subscription" and "Add an own server" links in the no-servers mode were barely visible on the dark background — they are buttons now.

## [1.1.0] — 2026-10-03

### Added
- Install without servers: a deploy needs only `config/flint.env` with `UI_PIN`; `config/nodes.conf`, `SUB_URL` and `VLESS_UUID` are optional. While there are no servers, Xray stays down and devices go online directly; the Status and Servers tabs link to "Add a subscription" and "add an own server". The first subscription or own server added turns the VPN on by itself.
- With `SUB_URL` set and no servers yet, the install downloads the subscription's servers right away.

### Changed
- The last subscription can now be deleted: the router switches to the no-servers mode.
- "Copy and edit" on the Own servers tab is hidden while there is nothing to copy.

### Fixed
- Deleting the last own server while it was the current one no longer leaves Xray on the old config.

## [1.0.0] — 2026-10-03

### Added
- Subscriptions tab: several subscriptions from different VPN providers (v2rayN / Happ / Hiddify format — a list of `vless://` links, plain or base64). Add a subscription by link, change its link or name, delete it.
- The subscription name comes from the `profile-title` header, the expiry date and traffic from `subscription-userinfo`; both are shown in the subscription list.
- The Servers tab groups servers by subscription, own servers in a card of their own.
- `flint-sub-update list | add | set | url | del` commands.
- Versioning: `kit/VERSION`, the version at the bottom of the panel menu and on the login page, `/usr/share/flint/version` on the router; a deploy prints the version it installs and the one that was there. This changelog.

### Changed
- Subscription refresh and the auto-update interval moved from the Servers tab to Subscriptions; "Update all subscriptions now" refreshes every subscription.
- A subscription that fails to download keeps its previous servers; the error is shown next to it.
- `SUB_URL` in `flint.env` is now only the first subscription on a fresh router; the list lives in `/etc/xray/subscriptions` and goes into backups (`config/subscriptions`).
- A redeploy no longer replaces the router's `nodes.conf` with the PC copy when the router has subscriptions.
- The hosts of all subscriptions bypass the VPN.

### Fixed
- Installation no longer fails when the `DEFAULT_NODE` server is missing: the first server is used.
- Russian messages say "серверов: 3" instead of the ungrammatical "3 серверов".

## [0.7.0] — 2026-10-03

### Changed
- The project is renamed: the `gru-` prefix is now `flint-` in all scripts, services and paths (`flint-node`, `flint-adblock`, `/www/flint`, the `FLINT_DNS` chain, the `FLINT_LANG` variable); the settings file is `config/flint.env`.
- Provider mentions are gone: the project works with any VLESS + REALITY subscription.

### Added
- `install.sh` migrates an installed router to the new names: removes the old services, files, cron jobs, firewall rules and the `GRU_DNS` chain, and keeps the downloaded AdGuard filters.
- `restore` accepts backups made before the rename (`gru.env`).

## [0.6.0] — 2026-10-03

### Added
- DNS ad blocking with the AdGuard Home binary from GL firmware, a separate instance in front of dnsmasq. Turned on with a button on the Ad blocking tab.
- Filter lists: AdGuard DNS filter by default, ready-made lists (HaGeZi, OISD, Steven Black and more) and your own by URL; auto-update and "Update the lists now".
- Own "Block" / "Allow" rules in AdGuard syntax.
- Devices without blocking (by MAC address), picked from the connected devices.
- 24-hour stats; if AdGuard Home fails, the watchdog restarts it, and if that does not help, DNS goes straight to dnsmasq.

### Fixed
- Installation no longer aborts when the VPN check after switching the server times out; the final check makes three attempts.

## [0.5.0] — 2026-10-03

### Added
- English panel: language from the browser or `UI_LANG`, RU · EN switch, the choice is remembered.
- Script messages and background records (subscription check, failures) in the panel language.
- Full backup and restore instructions in the English README.

## [0.4.0] — 2026-10-03

### Added
- Public README in Russian and English with screenshots, setup, troubleshooting and limitations.
- Flint VPN Noncommercial License 1.0 (based on PolyForm Noncommercial 1.0.0) with Russian and English summaries.
- Vector logo and panel icon.

## [0.3.0] — 2026-10-03

### Added
- Failover: the VPN is checked every 2 minutes; the subscription is refreshed and the first working server is picked.
- Subscription auto-update interval in the panel.
- "White list" servers (bare IPs) in a block of their own; gRPC transport.
- Logo, icon and the motto at the bottom of the panel.

### Changed
- The subscription host always bypasses the VPN.

## [0.2.0] — 2026-10-03

### Added
- The server list is built from the subscription (`tools/sub2nodes.py`, `flint-sub-update` on the router) with readable names; provider servers bypass the VPN.
- Panel: own servers, own sites, geo filter, VPN button, subscription auto-update, custom logo text, PIN login screen, sidebar with tabs.
- Panel address `vpn.lan`.
- `restore.ps1` / `restore.sh`; `-Full` also brings back network, Wi‑Fi and firewall.

## [0.1.0] — 2026-10-03

### Added
- Install kit for GL.iNet GL-BE6500: transparent Xray (VLESS + REALITY) for the whole network, DNS over DoH (dnscrypt-proxy), panel on port 81.
- Russia geo filter: Russian sites and IPs go direct.
- Access to the main router's network without the VPN.
- Packages installed from scratch; deploy and backup for Windows, macOS and Linux.

[Unreleased]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.16.3...HEAD
[1.16.3]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.16.2...v1.16.3
[1.16.2]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.16.1...v1.16.2
[1.16.1]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.16.0...v1.16.1
[1.16.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.15.0...v1.16.0
[1.13.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.12.0...v1.13.0
[1.14.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.13.0...v1.14.0
[1.15.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.14.0...v1.15.0
[1.12.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.8.1...v1.9.0
[1.8.1]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.7.2...v1.8.0
[1.7.2]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.5.5...v1.6.0
[1.5.5]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.5.4...v1.5.5
[1.5.4]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.5.3...v1.5.4
[1.5.3]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.5.2...v1.5.3
[1.5.2]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.2.2...v1.3.0
[1.2.2]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v0.7.0...v1.0.0
[0.7.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/AndreyTokarev/Flint_Vless/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/AndreyTokarev/Flint_Vless/releases/tag/v0.1.0
