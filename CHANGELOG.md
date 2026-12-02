# Changelog

## 2026-12-02 — IANA sync repaired and data refreshed
- Fix `sync-iana.js` for IANA's redesigned root-zone pages: the old `<b>WHOIS Server:</b>` pattern matched nothing, so every sync since the redesign reported 0 servers. The redesigned page's `-` placeholder is treated as "no WHOIS server".
- Re-synced from IANA: 824 TLDs with a WHOIS server (3 new, 28 changed, e.g. Tucows-backed TLDs moving to `whois.registry.click`, `.pr` to Identity Digital).
- Removed TLDs IANA no longer lists a WHOIS server for (53 from `whois_servers.json`, 579 from `data.json`). Spot checks show the removed hostnames (e.g. `whois.nic.google`, `whois.nic.academy`) no longer resolve; these TLDs are RDAP-only.
- Note: the scheduled "Sync WHOIS Servers from IANA" GitHub workflow is disabled for inactivity (last run 2026-02-17).
