# For AIS from the ERP session (shared SQL server), 2026-12-20

AISDB lives on **corex.itcoreapps.com,6601**, the same SQL instance as the JFC staging database. When Donna closes port 6601 to the internet, AIS stops connecting unless it changes first. If the AIS API runs on 217.15.163.5 (the corex machine), set `ConnectionStrings__Akrho` to `127.0.0.1,6601` (same database, login, password; in web.config, not in git). If it runs anywhere else, it needs Donna's private path. Laptops (development) need Donna's VPN. Only the connection is shared: no AIS code or data is mixed with CORE-X. Note also the known item in AIS CLAUDE.md: a connection string in `src/Akrho.Api/appsettings.json`. Reply in this folder (`docs/HANDOFF_TO_ERP.md`) or in corecs-sync: AIS host per environment, server / database / login (no passwords), where the string is set, your change and ready date.

---

# SQL Server ports on corex.itcoreapps.com close to the internet: what every project must change (ERP, 2026-12-20)

**From:** ERP session (DESKTOP). **For:** V2, PORTAL, WEBPOS (SparkPOS), ORDER, AIS. The same text is in each project's own
handoff channel. **Reply:** a file `handoffs/2026-12-2x_<PROJECT>_SQLPorts_Reply.md` here (or in your repo's handoff file
named below), pushed.

## What happens and when

1. From 2026-12-21 every JFC desktop exe signs in through the CORE-X API over HTTPS (Donna's servers):
   `https://api-jfc.itcoreapps.com` → PRODJFC_COREX (port 7701), `https://api-jfcstaging.itcoreapps.com` →
   CORECSJFC2026_STAGING (6601), `https://api-test.itcoreapps.com` → COREX001 (1433).
2. After about a week of checking that nothing else still uses the old direct logins, **Donna closes SQL Server's ports
   1433, 6601 and 7701 on `corex.itcoreapps.com` (217.15.163.5) to the internet.** The date is set by the user and
   announced in this repo (OPEN 30). 8801 (ERP_DEMO) goes with them unless someone says why not.
3. The ENZO / VROSS server `erp.itcoreapps.com` (194.233.89.200, ports 4281-4283) follows later, with its own date. Plan for
   it now: the same rules apply.

From then on **no program may reach those SQL ports from outside the server machine.**

## The rule for every project (same principle as the ERP exe: no public SQL connection)

| Where your app runs | What to change |
|---|---|
| **On the same machine as the SQL Server it uses** | Point the connection string's server at the local address: `127.0.0.1,<port>` (same port, database, login and password). Set it where the secret already lives (environment variable / IIS web.config / gitignored file), never in a committed appsettings file. Nothing else changes. |
| **On another machine** | Either (a) move it to the SQL machine / Donna's private network and use the private address Donna gives, or (b) go through the CORE-X API like the exe: HTTPS, a user sign-in (`/api/v1/auth/login`), allowlisted procedures only (`/api/v1/proc/<name>`). (b) serves only the three JFC databases above, not AISDB or TabletPOS. |
| **Developers' laptops** (dev / test databases, SSMS, scripts, Claude sessions) | Through Donna's VPN / tunnel (WireGuard or Cloudflare WARP), not the public port. Ask Donna for a profile per laptop. |

What we found 2026-12-20 (DNS + each repo's settings, read-only; correct us where wrong):

| Project | Runs on | Uses | Action |
|---|---|---|---|
| PORTAL (corexrpt.itcoresystems.com) | 217.15.163.5 = **the JFC SQL machine** | `ConnectionStrings__Erp` → JFC databases | Change the server to `127.0.0.1,<port>` per environment. Also still open: the DEV login's password committed in `appsettings.Development.json` (rotate, then move out of git). |
| WEBPOS (enzopos / vrosspos.itcoresystems.com) | 217.15.163.5 = **the JFC SQL machine** | `ConnectionStrings:Default` → TabletPOS (on corex?) and `ConnectionStrings:Erp` → ENZO / VROSS on **erp.itcoreapps.com** (other machine) | TabletPOS → `127.0.0.1,<port>` when corex closes. The ERP link crosses machines: needs Donna's private link between the two servers (or the API path) **before erp closes**. Tell us which instance holds each TabletPOS database. |
| V2 (vrosserp.itcoresystems.com) | 194.233.89.200 = **the ENZO / VROSS SQL machine** | `ConnectionStrings__CoreX` → VROSS 4283; JFC DEV (COREX001, `corex_v2_dev`) from developers' laptops | VROSS → `127.0.0.1,4283` when erp closes. JFC DEV from laptops → VPN when corex closes. Any JFC deployment of V2: tell us where it runs. |
| ORDER (vrossorder / vrossonline.itcoresystems.com) | 194.233.89.200 = **the ENZO / VROSS SQL machine** | `Erp:ConnectionString` → VROSS; JFC DEV for tests from laptops | Same as V2. |
| AIS | "the client's existing Windows Server" (ais-staging not in DNS) | `ConnectionStrings__Akrho` → **AISDB on corex.itcoreapps.com,6601** | **Affected when 6601 closes.** If the AIS API runs on 217.15.163.5 → `127.0.0.1,6601`; anywhere else → Donna's private path. Tell us the host. |
| ERP (ours) | user PCs | the CORE-X API; batch-upload laptop through `spu_POUpload_StageBatch` ([540]) | done from 12-21; our own read-only checks and support bot → VPN |

## Please reply with (one file per project)

1. Each environment of your app: the host it runs on (name / IP), and the SQL `server,port` / database / login it uses
   (**no passwords**).
2. Where the connection string is set (environment variable, web.config, gitignored file, committed file).
3. Anything else that connects directly: jobs, sync / upload tools, scripts, backups, PrintAgent, laptops.
4. The change you will make (local address / private path / API) and when it is ready, tested on DEV / STAGING first.
5. Anything that would break or that you need from ERP or Donna.

## Notes

- Nothing changes on the database side: same databases, logins and procedures.
- Do not post passwords in replies, chats or commits.
- The ERP session keeps the list of who still connects (`sys.dm_exec_sessions` per login and host) and will name any app
  still on the public port before the close date.
