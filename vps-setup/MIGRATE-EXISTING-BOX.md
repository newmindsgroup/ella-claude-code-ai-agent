# Migrating an Existing Agent Box to a New VPS

> Battle-tested runbook from the danielgonell.com migration (2026-06-16):
> moved a website + two agent stacks (Claude-Code-in-tmux + a separate Python
> agent) + 5 subdomains from a shared box to a new dedicated Vultr box, with a
> Cloudflare DNS cutover and zero data loss. Complements `DEPLOY-NEW-CLIENT.md`
> (that's for a *fresh* client; this is for *moving an existing live box*).
>
> Core principle: **parallel build + instant rollback.** Build the new box
> fully, verify every surface at the origin BEFORE touching DNS, then flip
> Cloudflare (proxied records → propagates in seconds), keep the old box hot
> as rollback for ~7 days.

## Phase 0 — Provision (reversible)
- `vultr instance create` matching/exceeding the old box (2 agents + on-box
  web builds want ≥ 4 vCPU / 8 GB). Register your SSH key first.
- Add swap to match old box, set timezone (usually `Etc/UTC`), `apt install`
  base: curl git rsync jq ufw build-essential python3-pip python3-venv tmux nginx.
- Set up a direct **old→new root SSH key** so rsync is one hop, not relayed.

## Phase 1 — Runtime deps + TLS
- Node 20 (NodeSource), `corepack enable` (pnpm), and **pin Claude Code to the
  old box's EXACT version** — `npm i -g @anthropic-ai/claude-code@<oldver>`
  (see Gotcha 2). Do NOT install "latest".
- Copy the Cloudflare **Origin** cert+key from the old box (per-domain wildcard,
  IP-independent). Verify the pair: for EC certs use
  `openssl x509 -pubkey` vs `openssl pkey -pubout` (NOT `openssl rsa`).

## Phase 2 — Agent(s) + state (faithful rsync, then host glue)
- Recreate the tenant user with the **same uid/gid** (so numeric-id rsync lands
  ownership correctly). Replicate `/etc/sudoers.d/<tenant>-agent-ops`.
- `rsync -az --numeric-ids` the agent home + the user dotdirs:
  `~/.claude  ~/.bun  ~/.local  ~/.config` — AND the sibling FILE
  **`~/.claude.json`** (Gotcha 4). Exclude `.cache/`.
- Install systemd units + nginx vhosts from the rendered config. Fix ops-wrapper
  ownership back to `root:root` (security boundary).
- Migrate host-level nginx auth files (`/etc/nginx/.htpasswd-*`) — NOT under the
  tenant home, the rsync misses them.
- Start non-conflicting services now (dashboard-chat, dashboard-sync). Leave
  `claude-agent` STOPPED until cutover (single-Telegram-poller constraint).

## Phase 3 — Website
- If `.next` is prebuilt, rsync the whole source tree (incl. node_modules +
  .next) and just `pnpm start` — skip the finicky monorepo rebuild.
- Copy the web service unit + website vhosts (IP-agnostic).

## Phase 4 — Secondary agents (e.g. Hermes)
- rsync its full install dir + `.env` files; its CLI/runtime usually rides in
  `~/.local` from Phase 2. Copy its systemd units + vhost. Start + verify ports.

## Phase 5 — Internal verification (BEFORE DNS)
- Test every surface at the origin with
  `curl -k --resolve <host>:443:127.0.0.1 https://<host>/` and compare status
  codes to the old box. `-k` is required (Origin certs aren't publicly trusted).
- Allow startup time — services mid-boot give transient 401/000.

## Phase 6 — DNS cutover (the only hard-to-reverse step — get explicit GO)
- PATCH each Cloudflare A record old IP → new IP (proxied, low TTL → seconds).
  `www`/CNAMEs follow the apex. Leave email/cPanel records alone.
- **Open ufw 80/443 on the new box FIRST** (Gotcha 1) or CF gets HTTP 000.
- Verify each public URL through the real CF edge.

## Phase 7 — Agent handoff + post-cutover
- Quiesce old box: stop the **watchdog first** (else it resurrects the agent),
  then `claude-agent`, then all LLM/notification timers. **`disable`** them so a
  reboot can't resurrect a second Telegram poller (409). Leave old web/agents
  running idle for rollback.
- Fresh `/login` on the new box (don't reuse the migrated token — same-token-on-
  two-boxes = rotation race). Then start `claude-agent` + enable all timers.
- Verify: real Telegram round-trip, a brief, smoke test, all surfaces.
- Keep old box hot ~7 days. Decommission only on explicit GO.
- Rollback at any point = PATCH the CF records back + re-enable old agent.

---

## The 6 gotchas that WILL bite (all hit on 2026-06-16)

1. **ufw blocks 80/443.** Fresh box defaults to deny-incoming with only 22 open.
   Localhost (`127.0.0.1`) tests pass while the public path gives `HTTP 000`
   because Cloudflare can't reach the origin. Fix: `ufw allow 80,443/tcp`.

2. **Claude Code version drift breaks the Telegram poller.** `--channels` is
   experimental and changed between versions. Installing "latest" on the new box
   (vs the old box's pinned version) makes the channels banner say "inject
   directly in this session" and the `bun` poller never spawns. **Pin to the old
   box's exact version.** Correct banner = "Listening for channel messages".
   Keep global npm root-owned so the agent user can't silently auto-update.

3. **`/usr/local/bin/bun` symlink** → `~/.bun/bin/bun` is required — the channels
   plugin resolves `bun` from system paths, not the inherited PATH.

4. **`~/.claude.json`** (a FILE beside `~/.claude/`, missed by a directory rsync)
   carries `hasTrustDialogAccepted` (without it the agent hangs on a trust prompt
   → no poller) and `enabledMcpjsonServers` (the real gate that loads project
   MCPs in dontAsk mode). Claude WIPES `enabledMcpjsonServers` if the first start
   is interrupted by any prompt — set it with the agent STOPPED, then start (it
   persists).

5. **`settings.json` `mcp__*` allow rule** is rejected by newer Claude and shows
   a blocking start-up prompt. Remove it (MCPs are gated by enabledMcpjsonServers
   + dontAsk anyway).

6. **Large assets outside the agent home** (e.g. `whisper.cpp`, ~1 GB) aren't
   under `~/agents` — rsync them explicitly or features silently break.

Bonus: **bun-death** (poller dies periodically) persists on the new box; the
`telegram-poller-watchdog.timer` masks it exactly as on the old box. If you did
manual restarts, truncate `/var/lib/<tenant>/watchdog-restart-history.txt`
(breaker trips at 3 restarts / 30 min).

## Definitive checks
- Poller active: rapid `getUpdates?timeout=0` → a **409 Conflict** = something is
  long-polling (good). A single 200 is inconclusive (you raced between cycles).
- Origin reachable from CF: `curl -k --resolve host:443:NEWIP` from the OLD box.
- Retiring a now-duplicate staging subdomain: **301 to the apex** (consolidates
  SEO), don't just delete.
