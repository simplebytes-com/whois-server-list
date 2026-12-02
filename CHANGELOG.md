# Changelog

## 2026-12-02 — IANA sync repaired and data refreshed
- Fix `sync-iana.js` for IANA's redesigned root-zone pages: the old `<b>WHOIS Server:</b>` pattern matched nothing, so every sync since the redesign found 0 servers. The page's `-` placeholder now means "IANA lists none".
- Never drop a known server just because IANA shows `-`: IANA now shows `-` for operators that still run port-43 WHOIS (verified: `.uk` → `whois.nic.uk` answers). Existing entries are retained; only TLDs removed from the root zone drop out.
- `data.json` and `whois_servers.json` had diverged (1,260 vs 877 entries, with some data.json keys as raw Unicode/HTML-entity IDNs). The sync now merges both, normalizing IDN keys to punycode, so both endpoints publish the same 1,280-entry list.
- Data: 3 new TLDs, 28 changed servers (e.g. Tucows-backed TLDs → `whois.registry.click`, `.pr` → Identity Digital, `.bh` → `whois.bhregistry.bh`). Dropped retired TLDs no longer in the root zone: .bentley, .dabur, .dunlop, .goo, .helsinki, .juniper, .kerrylogistics, .lancaster, .lipsy, .redstone, .shaw, .wolterskluwer, .xihuan.
- Known follow-up: some retained servers are dead (`whois.nic.google` no longer resolves; `whois.nic.academy` replies "TLD is not supported"). A liveness check would be needed to prune them safely.
- The scheduled "Sync WHOIS Servers from IANA" GitHub workflow is disabled for inactivity (last run 2026-02-17).
