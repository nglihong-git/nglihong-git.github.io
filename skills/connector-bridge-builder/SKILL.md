# Connector Bridge Builder
Version: 1.0.0 (2026-12-29)
Build agent connectors for services with no Muse connector, using VM, Windows PC, or Mac as bridge host. Learn as we go: every build updates this skill, local git commit + annotated semver tag + changelog before sharing.

## Decision tree
1. Existing Muse connector? Use it. Search catalog first.
2. Official API/MCP with OAuth/API key? Custom connector setup, vault API access.
3. Official open protocols (CardDAV/CalDAV/IMAP/SMTP/WebDAV)? Tier 1, app-specific password, VM direct. Example iCloud contacts/calendar.
4. Local app CLI/MCP only (Spark Desktop)? Bridge host PC/Mac next to app, stdio MCP wrapped HTTP bearer, tailnet only, hidden autostart watcher loop.
5. Reverse-engineered web API (pyicloud, pycync, hydroxide)? Tier 2, real password + 2FA once, session token chmod 600, fragile, break-and-patch cadence.
6. Partner-gated MCP (Credit Karma)? Akamai/allowlist test first, no metadata means no Muse route, browser workaround + feedback filing.

## Host choice
- VM: official protocols, tokenless pollers, session-token APIs. Datacenter IP may trigger CAPTCHA/limits (Proton hydroxide, pyicloud SRP).
- Windows PC: residential IP auth, local app bridges (Spark), USB pairing (iloader). ARM64 quirks: amd64 cloudflared emulation breaks origin, no ARM64 build; Tailscale tailnet direct beats tunnels.
- Mac: Apple ecosystem native (Notes/Contacts AppleScript, iCloud Drive folder), AltServer. Work Mac may be offline/managed, verify.

## Credential rules
- Vault card = browser autofill only, scripts cannot read back. Say so upfront.
- Script auth: transient password stdin once, never stored/logged/memory/git. Session token only, state/ chmod 700, files 600, gitignored.
- App-specific passwords preferred, revocable, separate failure domain per tier.
- One code per attempt, no resend storms, stop on limit/lock signals.
- Pairing files, session files, tokens are credentials: private transfer only, never public GitHub, expiring links warned.

## Build pattern
1. Research official docs, existing MCP/API, GitHub maintained forks, recent issues (Dec 2026: Apple SRP salt bug, header change).
2. Scaffold ~/workspace/custom-connectors/custom.<name>/ bin/ state/ CONNECTOR.md BUILD_LOG.md .gitignore
3. Read-only verify live first, counts only, no content dump.
4. Write test throwaway create/verify/delete, etag/conflict check.
5. Harmony: tiers separate credentials/failure domains, one CLI routes automatically.
6. Autostart: Task Scheduler/VBS watcher loop Windows (restart-on-failure needs waiting launcher), systemd unit copy watchdog enrollment VM.
7. Stress test: read load timing, rate limits, failure isolation per tier.
8. Log decisions, versions, hashes, verification. Update this skill, commit, tag.

## Failure traps learned
- Cync: owner account Savant backend, api.gelighting.com no record; invited automation account works. One live connection per account, connect on demand.
- Spark: cloudflared amd64 on ARM64 empty reply; Tailscale direct fixed. CREATE_NO_WINDOW or closing CMD kills subprocess. Task Scheduler Ready not Running means launcher detached.
- Proton hydroxide: CAPTCHA then [2028] unusual activity, account-side limit, residential same, cooldown + one retry.
- iCloud: Apple ID is <your-email>, not a different username; app password 401 wrong account, 207 correct. pyicloud invalid combination can be SRP salt bug 1/256, Dec header change, or lock wrap; browser vault test separates password vs path.
- Credit Karma: public MCP URL, Akamai blanket 302, partner egress only.
- SideStore: pairing file credential, split remote/lockdown, WireGuard loopback one VPN slot iOS.

## Menu map template
Per connector record: auth route, host, endpoints, tools list, read/write scope, session lifetime, re-auth trigger, health check command, kill switch/revoke path.

## Changelog
- 1.0.0 2026-12-29 initial, distilled Cync/Spark/Proton/iCloud/Credit Karma/SideStore builds.
