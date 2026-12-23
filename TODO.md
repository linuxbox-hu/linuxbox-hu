# TODO

Known gaps and planned work around the switch to the Chirpy Hugo theme (`geekifan/hugo-theme-chirpy`).

## i18n

- [x] ~~Hungarian i18n translation for the theme~~ - done (2026-08-18). The theme actually ships a
  Hungarian translation (`_vendor/github.com/geekifan/hugo-theme-chirpy/i18n/hu-HU.yml`), it just never
  matched: Hugo resolves the i18n bundle by the language key defined in `languages.toml` (`hu`), not by the
  `locale` field - so `hu-HU.yml` never matched, and footer/copyright strings rendered blank. Fixed by
  adding `i18n/hu.yaml` as a local override (a copy of `hu-HU.yml`).
- [ ] **Upstream PR about the `hu`/`hu-HU` filename mismatch** - opened 2026-10-25:
  https://github.com/geekifan/hugo-theme-chirpy/pull/14 (awaiting merge). Worth flagging to
  `geekifan/hugo-theme-chirpy` that the translation shipped as `hu-HU.yml` never actually matches any Hugo
  config using `[hu]` as the language key in practice - either rename it to `hu.yaml`, or document that
  `languages.toml` needs to use `hu-HU` as the language key to pick up this translation.

- [ ] **`preview-img` bug PR upstream** - opened 2026-10-25:
  https://github.com/geekifan/hugo-theme-chirpy/pull/15 (awaiting merge). Both `layouts/index.html` and `layouts/post/single.html` put the
  `preview-img` class directly on the `<img>` instead of on a wrapper div around it - this distorts/stretches
  the image instead of letting the theme's own SCSS (`.preview-img { aspect-ratio: 40/21; overflow: hidden;
  img { object-fit: cover } }`) crop it correctly. Local fix already done (see `layouts/index.html` and
  `layouts/post/single.html` in this repo), only the upstream PR is outstanding.
- [x] ~~Small-hero opt-in for logo-style front-matter images~~ - done (2026-08-18). `2015-02-03-backuppc`,
  `2026-02-15-routeros-dns-adlist`, `2026-08-08-etckeeper-etc-git-alatt` had their front-matter `image:` +
  duplicate inline body image deduped first, but the post-page hero still rendered at the site-wide
  `.preview-img` size (full-width, 40/21 aspect ratio) - too big for a small square/wide logo (vs. a real
  photo). Added an opt-in `image.small: true` front-matter flag, read in `layouts/post/single.html`, that
  caps the hero to `max-width: 30%` only on posts that set it; the homepage card (`layouts/index.html`) and
  every other post's default full-width banner (e.g. `welcome-to-jekyll`) are untouched.
  **Follow-up fix (2026-08-19):** the `max-width: 30%` cap wasn't enough on its own - the hero still sat
  inside the `preview-img` wrapper, which forces a 40/21 aspect-ratio box with `object-fit: cover`, so a
  square/wide logo (MikroTik, BackupPC, etckeeper) got cropped down to a sliver instead of showing in full.
  `small: true` images now skip the `preview-img` wrapper entirely and scale to their natural aspect ratio
  inside the 30%-width box; non-small posts are unaffected. Verified by building the site locally with a
  matching Hugo version and inspecting the rendered HTML for both cases.
- [ ] **English translation of all posts (low priority).** All ~440 posts are Hungarian only. The theme and
  `languages.toml` already support multiple languages (that's what the Hungarian i18n fix above was about),
  but no English content tree exists yet. Would need an `en` language block in `languages.toml`, translated
  Markdown for every post (large effort given the post count, likely worth batching/prioritizing by post
  rather than doing all ~440 at once), and a language switcher in the theme nav if Chirpy doesn't already
  provide one.

## Other known gaps

- [x] ~~12 multi-image posts~~ - done (2026-08-18). All 11 posts pointing at broken Drupal images turned
  out to be **recoverable**: the old Drupal codebase and uploads are still intact on the server
  (`/var/www/linuxbox.hu/www.linuxbox.hu/web/sites/default/files/`). All 36 individual images downloaded
  and rehosted under `static/assets/img/posts/`, posts converted to Markdown. 4 posts had their whole body
  duplicated (a migration bug) - fixed. The 12th post (backuppc) was already fine.
- [x] ~~~65 broken Drupal-era image links across the whole archive~~ - done (2026-08-18). Found 83 dead
  `/sites/default/files/*` references across 30 posts (plus one `.txt` attachment link), all recoverable
  the same way from the old Drupal files on the server. All 84 files fetched and rehosted under
  `static/assets/img/posts/` (images) and `static/assets/files/posts/` (the one text attachment), all 30
  posts rewritten to clean Markdown with fixed paths.
- [x] ~~Config secrets (Mapbox/Algolia-style keys)~~ - checked (2026-10-25), not needed. The active
  `config/_default/*.toml` has no such keys; they only exist (empty/unfilled) in
  `archive/config-loveit-pre-chirpy-migration.toml`, kept as a historical record. Chirpy's layouts read no
  Mapbox or Algolia params - its search is client-side, built from the theme's own `index.json`. Nothing to
  remove or fill in.
- [ ] `site.webmanifest` favicon file is missing (PWA is currently disabled, `site.Params.pwa.enabled` isn't
  set, so this isn't an issue for now - but it'll be needed if we ever want PWA support).
- [x] ~~`static/tools/run.sh` and `test.sh`~~ - removed (2026-08-18). These old Jekyll-era dev scripts
  (`tools/run.sh`, `tools/test.sh`) ended up under `static/` by mistake during the migration, so they were
  being published live on every build (`linuxbox.hu/tools/run.sh`, `/tools/test.sh`) - scripts referencing
  jekyll/html-proofer that are now irrelevant, sitting out there publicly. Removed.
- [x] ~~Remove the `themes/LoveIt` git submodule~~ - done (2026-08-18). Leftover from before the switch to
  Chirpy; the theme now loads via Hugo Modules (`go.mod`, `geekifan/hugo-theme-chirpy`). `.gitmodules` and
  the `themes/LoveIt` submodule entry removed.
- [x] ~~Automatic deploy (GitHub Actions or similar) instead of the current manual `git pull` + `hugo
  build`~~ - done (2026-08-18). `.github/workflows/deploy.yml` added: SSHes into the server as a dedicated
  unprivileged deploy user (own OS user, no sudo) and runs
  `git fetch <public HTTPS URL> main && git reset --hard FETCH_HEAD` (an explicit URL, not touching the
  checkout's own `origin` remote, so manual pushes/pulls from the same checkout keep working over SSH
  untouched) then `hugo --gc --minify --cleanDestinationDir`, then explicit `chmod 755`/`644` on `public/` -
  this makes the build output world-readable directly, sidestepping the `www-data` group-membership approach
  entirely for future deploys. Server-side account/access setup was done out of band, not tracked here.
- [x] ~~Hugo v0.165.0 -> v0.166.0 upgrade (EC2 server + local dev)~~ - done (2026-09-17). Not tracked by
  Dependabot (the `hugo` binary isn't a `go.mod` dependency, just whatever's installed on the server/dev
  box). Verified safe by diffing `hugo --gc --minify` output between both versions: build stats identical
  (569 pages, 872 aliases), zero warnings either version. Only content diffs were two pre-existing broken
  auto-links in very old posts (`2008-05-25-ha-nincs-ipv6-cmed-de-szeretnl`,
  `2011-01-04-osmand-vektoros-trkpszoftver-android-platformra-ingyen`) where the old markdown auto-link
  parser swallowed a trailing `)` into the URL (e.g. rendered `href=http://www.sixxs.net/%29` instead of
  stopping before the `)`) - v0.166.0's link-boundary fix corrects both automatically. No regressions found.
- [x] ~~Hugo v0.166.0 -> v0.168.0 upgrade (EC2 server + local dev)~~ - done (2026-10-25). Verified by diffing
  `hugo --gc --minify --cleanDestinationDir` output between both versions: build stats identical (569 pages,
  872 aliases), no warnings. Only differences: the generator meta tag on 37 HTML pages, and the RSS summaries
  of 7 old posts getting longer (v0.167 no longer ends automatic summaries inside an open list/blockquote;
  additions only, HTML cards unchanged). Both boxes now install the extended `.deb` via `dpkg`.
- [x] ~~Hugo v0.168.0 -> v0.170.0 upgrade (EC2 server + local dev)~~ - done (2026-11-15). Verified by diffing
  `hugo --gc --minify --cleanDestinationDir` output between both versions: only the generator meta tag and 2
  RSS summaries (now escaping `&`/`<`) differ. v0.170.0 dropped the extended edition, so both boxes now
  install the standard `hugo_0.170.0_linux-amd64.deb` (checksum verified); Dart Sass is the prerequisite
  (server 1.102.0, local 1.97.2). The first deploy on 0.170.0 succeeded.
- [x] ~~Hugo v0.170.0 -> v0.173.0 upgrade (EC2 server)~~ - done (2026-12-23). Test build compared unminified
  output: fixed `ftp://` links in one old post's RSS summaries, one summary escaping fix, otherwise only cosmetic
  differences. One warning: the theme's `post-description.html` uses the deprecated `.Params.description`.
  Local dev box still on v0.170.0.

## Article ideas

Carried over from the old Jekyll repo's TODO.md (2026-08-18) - small, self-contained Linux tips/tricks from
earlier homelab work, one topic per short post (see `2026-08-08-etckeeper-etc-git-alatt.md` for the
length/style baseline).

- [x] ~~etckeeper~~ - `/etc` under git with automatic version tracking - published 2026-08-08
  (`2026-08-08-etckeeper-etc-git-alatt.md`)
- [x] ~~Midnight Commander + gruvbox skin~~ - published 2026-11-15 (`2026-11-15-midnight-commander-temak`).
  Grew into a themes overview: built-in and GitHub skins with star counts, Tokyo Night from the dev branch,
  One Dark, gruvbox, and how to make a skin the default (including the `COLORTERM=truecolor` requirement for
  truecolor skins).
- [x] ~~chrony vs ntpd~~ - published 2026-10-25 (`2026-10-25-chrony-ntp-helyett-debian-13`). Debian 13 dropped
  the `ntp` package; the post compares chrony with ntpsec, openntpd and ntpd-rs and links the homelab
  `configure_ntp` role.
- [ ] **A fresh box's basic security kit in 5 minutes** - fail2ban + rkhunter + lynis via 3 apt commands, as a
  "hardening checklist"
- [ ] **LVM: extending a filesystem live, no downtime** - `lvextend` + `resize2fs`, a concrete, practical
  sysadmin trick
- [ ] **systemd graceful shutdown / grace periods** - why not just pull the plug; how systemd's shutdown
  ordering and timeouts actually work, generalized beyond the Kubernetes-specific case
- [ ] **SSH keys from a password manager/vault, not plaintext** - the general "don't hardcode your SSH keys"
  pattern (no infra-specific part, just the principle)
- [ ] **Sprucing up the Bash/WSL2 shell** - fzf + oh-my-posh + bash aliases roundup post, zero infra content,
  easy to share
- [ ] **WSL2 gotchas** - `systemd = true`, networking mode, port-bind oddities; concrete "why doesn't this
  work" debugging stories, could work as standalone posts too
- [ ] **Firefox HSTS cache reset trick** - deleting `SiteSecurityServiceState.bin` when the browser gets stuck
  on a certificate it thinks is stale
- [ ] **A full email server with Ansible, tried out in a sandbox first** - walk through the homelab
  `setup_email-server` role (`kecsi-san/homelab`, `roles/setup_email-server`: Postfix + Dovecot 2.4 +
  Rspamd + OpenDMARC, DKIM, DANE outbound TLS, PAM/Maildir mailboxes, multi-domain virtual map via
  `mailbox_users`) and show it running in a throwaway test environment (Docker container, or Vagrant, the
  typical Ansible test setup) before touching a real host. Ideas to cover: a minimal inventory with
  `example.com`-style placeholder domains, a test user (the role expects system users to exist already),
  self-signed or staging certs since certbot reuse needs `setup_apache2`, sending/receiving a test mail
  locally, checking the DKIM signature and Rspamd headers, and what can't be tested in a sandbox (real
  DNS/PTR, DANE, port 25 reachability, deliverability). Open questions: the role has no Molecule scenario
  yet, so building one (Docker driver, systemd-enabled image) may be worth doing first and could be part of
  the post; Dovecot 2.4 and systemd inside Docker need care, Vagrant is the safer fallback. Keep real
  domains, hostnames and Vault-sourced routing out of the post. Could become a series with the deliverability
  posts (DMARC record for Hotmail/Outlook, SES custom MAIL FROM, forged own-domain spam with Rspamd).
- [ ] **Tool review: Warpgate** (https://github.com/warp-tech/warpgate) - a new post type for the site: a
  hands-on review of a tool/software after a sandbox test, not a how-to for something already in use. Warpgate
  is a self-hosted bastion/gateway (SSH, HTTPS, and database protocols as far as I know, with session
  logging and recording and per-user access, no client-side software). Verify the feature list against the
  README before writing. Plan: run it in a throwaway Docker container or Vagrant VM (same sandbox approach as
  the email server idea above), put one or two test target hosts behind it, then judge install effort,
  user/target/role model, auth options (SSO, 2FA), session recording and audit, resource use, how it fits a
  small homelab vs. alternatives (plain ssh jump host, Teleport, etc.), and what annoyed me. Settle the
  review format first (short verdict up front, what was tested and how, pros/cons, who it's for) and pick a
  category/tag for review posts (e.g. `review`) so later ones stay consistent. Nothing from the real
  infrastructure (hosts, users, keys) goes into the post, sandbox only.
- [ ] **MikroTik RouterOS tricks series** - continuing the existing DNS adlist post: static DNS entries via
  the API, NAT port-forward automation, router as an NTP server
