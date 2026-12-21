# RpiDNS change log
[CB] - Changed Behaviour
## 2026-12-20 v2.1.7
- **Security:** both containers move to Alpine 3.25 (3.25.1). The web image gets PHP 8.4.29, which fixes the December 2026 PHP CVEs (15 listed by Alpine, including CVE-2026-128988 and CVE-2026-150185), and nginx 1.30.9, which fixes six further nginx CVEs. Alpine 3.24's community repository, where PHP comes from, stopped receiving updates when 3.25 was released.
- PHP no longer comes from Alpine edge: 3.25 ships the fixed version itself, so the temporary `@edge` repository is removed.
- The bind image picks up BIND 9.20.30 from Alpine 3.25.
- Frontend: `vite` 8.3.5 → 8.4.4.
- **Pull the updated images and recreate the containers**: `docker compose pull && docker compose up -d`.
## 2026-12-01 v2.1.6
- Frontend dependencies bumped for published advisories: `follow-redirects` 1.16.1 → 1.16.3 (GHSA-mrwp-f3q8-3g9p, high), and `minimatch` 9.0.9 → 11.0.10 (GHSA-g3hv-75wg-m249, denial of service). `minimatch` and `glob` are only used by the test-only `@vue/test-utils` → `js-beautify` chain, and no release of it depends on a fixed `minimatch`, so both are set through `overrides` in `package.json`. `glob` moves 10.5.0 → 14.0.7 with it, because glob 10 finds no files when run on `minimatch` 11; this also fixes GHSA-3g3m-2fjr-6pw4 in `glob` and GHSA-ghv9-86vm-4v8m in `cross-spawn`. Remove the overrides once `@vue/test-utils` depends on the fixed versions. Nothing in the shipped bundle changes.
## 2026-11-19 v2.1.5
- **Security:** [CB] the web container runs Alpine's `nginx` 1.30.7 with its Lua module (`nginx-mod-http-lua`) instead of OpenResty, fixing the "NGINX2Root" vulnerabilities CVE-2026-123007, CVE-2026-123633, CVE-2026-121810, CVE-2026-123634 and CVE-2026-113425. The image served HTTP/2 on port 443, which CVE-2026-123007 needs. No patched OpenResty release exists yet: the newest one, 1.31.8.1, bundles the vulnerable nginx 1.31.8. The dynamic block-page certificates, the admin interface and the block page behave as before. Custom `nginx.conf` files mounted over the image's must add `include /etc/nginx/modules/*.conf;` at the top and drop `/usr/lib/nginx/lualib` from the Lua paths.
- **Security:** PHP 8.4.28, fixing CVE-2026-129289, CVE-2026-129481, CVE-2026-115560 and CVE-2026-126714. CVE-2026-129182 only affects PHP 8.5, and CVE-2026-109619 was already fixed in 8.4.27 (v2.1.4). Alpine 3.24 does not ship 8.4.28 yet, so the PHP packages temporarily come from Alpine edge.
- **Pull the updated web image and recreate the container**: `docker compose pull web && docker compose up -d web`.
## 2026-10-21 v2.1.4
- **Security:** fixed unauthenticated download of the SQLite database and the PHP sources from the web container. Over HTTP, port 80 answered anything except `/blocked.php` with `try_files $uri`, so every PHP file was served as source (`/rpi_admin/` downloaded `index.php`) and `/db/rpidns.sqlite` was served in full. The database was reachable over HTTPS as well, because its deny rule matched `\.db$` and the file is named `rpidns.sqlite`. The database holds the `users` table (password hashes), live `sessions` tokens, and the query, hit and asset history. Both servers now work as allowlists: port 80 serves only the block page, its assets and the CA certificate, `/db/` returns 404 on both servers, any other path in the web root gets the block page, and only `index.php`, `auth.php` and `rpidata.php` in `rpi_admin` reach PHP-FPM. Reported privately by a user. **After upgrading, sign out all sessions and change every account password**: `docker exec rpidns-web sqlite3 /opt/rpidns/www/db/rpidns.sqlite 'DELETE FROM sessions;'`. Any database file that was exposed must be treated as disclosed.
- [CB] `http://<host>/rpi_admin` now redirects to HTTPS. It never rendered the admin interface over HTTP.
- **Security:** the web image requires PHP 8.4.27 or later, fixing CVE-2026-109618 and CVE-2026-109619 ("PHP2Shell", unauthenticated RCE). The published image carried 8.4.26.
- Frontend dependencies bumped for published advisories: `vite` 8.0.16 → 8.3.5, `vue` (with `@vue/server-renderer`) 3.5.38 → 3.5.44, `source-map-js` 1.2.1 → 1.2.2, `follow-redirects` 1.16.0 → 1.16.1, `brace-expansion` 2.1.2 → 2.1.7, and `vitest` 4.1.11 → 4.1.12 (dev only). `npm audit` reports no vulnerabilities.
- **Pull the updated web image and recreate the container** to apply both fixes: `docker compose pull web && docker compose up -d web`.
## 2026-09-11 v2.1.3
- Fixed every API request returning HTTP 500 after upgrading to v2.1.1. The web image listed the backend PHP files to copy one by one, and the three files added by the v2.1.1 security work (`ApiAuth.php`, `NsUpdate.php`, `ImportFile.php`) were not on that list, so `rpidata.php` failed on `require_once` before reaching any endpoint. The image now copies all of `www/rpi_admin/*.php`, and the build fails if any absolute `require_once` target is missing from the image or any shipped PHP file does not parse. **Rebuild the web image** (or pull the updated one) to recover.
## 2026-09-10 v2.1.2
- Frontend test tooling bumped: `vitest` and its `@vitest/*` packages from 4.1.9 to 4.1.11. Development dependencies only - nothing in the shipped bundle or the containers changes.
## 2026-08-29 v2.1.1
- [CB] **The whole data API now requires a session.** `rpidata.php` calls the new `requireApiSession()` guard before it parses the request, opens the database or builds any SQL, so every endpoint is protected - settings, database/CA/log downloads, assets, allow/block lists, RPZ feeds and database import included. Previously only the Research endpoints checked the session, which left the rest of the admin surface reachable without logging in. Unauthenticated calls get HTTP 401 and the UI returns to the login screen. Anything outside the UI that called `rpidata.php` directly must now send the `rpidns_session` cookie.
- Fixed three SQL injection paths in the query/hits endpoints: the `fields` parameter is reduced to known columns, `pp` stores the validated integer instead of the raw request string, and filter values are placed in properly escaped single-quoted literals (the previous double-quoted form was not escaped by SQLite at all). Column choices, page sizes and searches behave as before.
- `nsupdate` provisioning of the allow/block lists no longer goes through a shell. The new `NsUpdate` helper starts `nsupdate` with an argument vector and writes the update script to its stdin, and re-validates every indicator - including those read back out of the database by the expiry job and the database import, which is what previously allowed a crafted backup file to run commands as root.
- Database import no longer shells out: the uploaded file's type is identified from its magic bytes, `gzip`/`unzip` are started with argument vectors writing straight to the destination, the extracted file is confirmed to be a SQLite database, and the requested object list is checked against the groups the importer understands.
- TLS 1.0 and 1.1 are no longer offered by the web server (TLS 1.2/1.3 only).
- The SNI value used to name dynamically generated block-page certificates is validated as a hostname before it becomes a filename, so a malformed value cannot write outside the certificate cache.
## 2026-08-06 v2.1.0
- New **Research** page (tab between RPZ log and Admin, deep-linkable as `#i2r/3/{unique|sql|tools}`) with three sections:
 - **Newly seen queries** - allowed FQDNs requested for the first time in the selected period and never before it, with filtering, sorting, pagination and CSV export;
 - **SQL Query** - administrator-supplied read-only `SELECT` statements against the RpiDNS database, with table list, row cap, truncation indication, pagination and CSV export;
 - **Tools** - one target and one **Analyze** action that runs every applicable tool and shows the results side by side: RDAP/WHOIS, DNS records, NS/MX, reverse DNS (PTR), GeoIP, ASN, ping, traceroute, TLS certificate, reputation/threat intel, and a website preview.
- **Analyze** action added to the Query log, RPZ log and Newly seen queries context menus, and to the dashboard TopX Allowed/Blocked Requests widgets. It opens the shared tools panel with the right-clicked target prefilled.
- Results with a structured upstream are rendered readably with a per-card switch to the original: RDAP/WHOIS, reputation, GeoIP and ASN as summaries over their raw JSON, and the DNS tools (DNS records, NS/MX, PTR) as a record list over dig's full output.
- DNS records queries A, AAAA, HTTPS and TXT rather than A alone, and is offered for domain targets only - reverse DNS is the tool for an address.
- RDAP/WHOIS looks up the registrable domain rather than the hostname, using the bundled Public Suffix List - `test.example.com` is queried as `example.com`, and `www.bbc.co.uk` as `bbc.co.uk` because `co.uk` behaves as a TLD. The substitution is stated in the result. The list is refreshed with `scripts/update_psl.php`.
- New setting **Research tools DNS resolver** (Admin > Settings, `$research_dns_server` in `rpisettings.php`). Every tool honors it, so blocked domains can be investigated as they appear from outside: the dig-based tools query it directly, ping/traceroute/TLS/preview have their target resolved through it first, and the API-based tools pin their endpoint host to it. Blank keeps the appliance resolver. A single run can override the value from the Tools panel and reset back to the default.
- Research endpoints are session-guarded, execute no shell (every input is a discrete argv slot), bound each tool to 30s, cap probe counts and output size, and record rejected inputs to an audit log. SQL is restricted to read-only statements on a separate read-only connection.
- Help page gained a Research section covering all three views and the tools.
- [CB] The web image installs the standalone `traceroute` (its default UDP mode needs no privileges) instead of relying on the busybox applet, which probes with a raw socket and cannot run as the unprivileged `www-data` user. The binary is also capability-marked (`cap_net_raw+ep`) for the privileged `-I`/`-T` modes, and the web container requests `NET_RAW` alongside `NET_ADMIN` so that marking can take effect. **Rebuild the web image and recreate the container** after upgrading, otherwise traceroute fails with `socket(AF_INET,3,1): Operation not permitted`.
- [CB] The web image adds `chromium` (plus its runtime libraries and fonts) for the website preview and `whois` for the port-43 fallback, which makes the image noticeably larger. Drop that Dockerfile layer if the preview is not needed.
- Existing installs keep their bind-mounted `rpisettings.php`; the new resolver setting defaults to blank until saved from the Settings page.
## 2026-06-17 v2.0.4
- Time-limited (TTL) allow/block indicators - an indicator can be given an expiry, shown as such in the allow/block lists and on the dashboard.
- Dashboard block/allow actions became "smart": blocking a domain that is on the allow list removes it from there instead of creating a conflicting rule, and vice versa.
- Alpine, Node, PHP and BIND base images and the frontend dependencies were bumped; the Vite 8 chunking build was fixed.
- Fixed a web container crash loop on startup caused by a missing `/usr/bin/php`.
- Bundled maintenance scripts are now synced into the mounted scripts directory on startup (`RPIDNS_SYNC_SCRIPTS=false` preserves customized host scripts).
- [CB] Database schema v3 adds the `expires_dt` column to `localzone`. The migration is applied automatically at container startup.
## 2026-04-26 v2.0.3
- Right-click context menu on the Query log and RPZ log: external research links plus per-row actions (block/allow, filter by value).
- Action menus added to the dashboard widgets, with restyled widget popovers.
- Fixed the client, options and request-type filters.
## 2026-04-19 v2.0.2
- Container health check improvements; BIND now starts in IPv4-only mode when the container has no IPv6.
- Documentation set added under `docs/` (architecture, backend API, database, frontend, scripts, BIND and Docker configuration).
- Dependency and vulnerability updates (axios, follow-redirects and others).
## 2026-01-18 v2.0.1
- Fixed adding indicators, and editing/deleting/importing allow and block list entries, including editing the same item several times in a row.
- Fixed the maximum backup upload size.
## 2026-01-02 v2.0.0
- [CB] RpiDNS is now deployed as Docker containers - a BIND container and a web container (OpenResty, PHP-FPM, rsyslog) orchestrated by `docker-compose`, with multi-architecture images (amd64/arm64) published to GHCR by GitHub Actions. The Raspberry Pi install script remains for bare-metal setups.
- [CB] Frontend migrated from Vue 2 to Vue 3 with Vite and bootstrap-vue-next (Bootstrap 5), replacing the previous build.
- [CB] User authentication added: login flow with server-side sessions, a default administrator created on first start, and password change with complexity rules and confirmation. Database schema v2 creates the authentication tables and imports existing htpasswd users.
- RPZ feed management from the UI - add, edit and retransfer feeds, with BIND configuration written, validated with `named-checkconf` and reloaded via `rndc`, rolling back automatically when validation fails. `nsupdate` reworked to operate against the containers.
- Help and Donate pages added; auto-refresh with a visible timer and a custom period picker across the dashboard and logs.
- Restyled block page, fixed certificate download and database import in the container.
## 2023-07-02 v1.2.0
- Debian 11 support and install script updates.
- Fixed drilldown from the TopX servers widget.
- Local JS/CSS libraries and Bootstrap refreshed.
## 2020-09-10 v1.1.0
- Database import
## 2020-09-07 v1.0.0
- List of provisioned RPZ feeds and possibility to retransfer a feed (permission changes are required check the rpidns_install.sh);
## 2020-04-30 v0.9.5
- Multiple features were addded including:
 - System widget
 - UX/UI drilldown
 - Statistics
## 2020-03-25 v0.9.0
- Initial release
