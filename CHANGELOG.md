# 2.0.0 — Final

First stable 2.0 release. Everything from 2.0.0-beta.1 to beta.9 is included.

### Two editions: Core PHP and Laravel (Dual Engine)

- **One package, two editions.** The same website runs on Core PHP or on Laravel (PHP 8.3+). Both use the same database, settings, users and files, so changing the edition moves no data.
- **Choose or switch.** The installer asks which edition to use. An installed website switches under **Admin → Tools → CMS Edition** (super administrator and password) and can switch back.
- **Plugins and themes.** A plugin made for both editions (`engines.core` and `engines.laravel` in its manifest) keeps working after a switch. A plugin or theme made for one edition only is switched off, not deleted, and the card lists it before you confirm. The default theme is shown when the selected theme has no version for the edition.
- **Favorite Server websites** can use either edition and keep serving their connected websites. New license purchases pause on Laravel until Favorite Pay has a Laravel version.
- **Protected modules** of the Laravel edition (`lv-core-site`, `lv-core-content`, `lv-core-admin`) are delivered by the Favorite Server like the Core PHP ones.

- **SEO (automatic).** New **Admin → SEO → Automation** tab with a switch for each item; owner-written metadata always wins and existing sites only gain additive tags.
  - Structured data: richer Article/Organization graph (dates with time zone, author, publisher logo, images with sizes, section, keywords, word count, language, `sameAs`), CollectionPage + ItemList + BreadcrumbList for archives, FAQPage from question headings and VideoObject for YouTube/Vimeo embeds.
  - Meta tags: `article:*`, `og:locale`, `og:image:width/height/alt`, `twitter:site/creator`, `summary` card without an image, large-preview robots directives, default robots meta field, hreflang + x-default, automatic titles within 70 characters, *Page N* in descriptions of later list pages, `<html lang>` follows the site language in the built-in fallback templates.
  - Sitemap: `lastmod` for home and categories, tags with published posts, `image:image` entries. robots.txt: improved default that never overwrites edited text, optional AI-crawler blocks.
  - Content output filter for public pages: alt fallback, lazy loading, image width/height, safe external-link `rel`.
  - IndexNow pings on publish/update/unpublish/delete (after the response, private hosts skipped, 10-minute per-URL limit) with status and test button; new `content.published`, `content.updated`, `content.unpublished` and `content.deleted` actions.
  - SEO health checks for long titles, short/long descriptions, missing social image and remaining missing alt text.
- **Automatic registration and free license.** A new installation registers itself, receives the Favorite CMS Free License and shows a congratulations message; no key, code or API address is entered. A site that cannot prove its domain at once runs for 3 days as "unverified" while the owner verifies it. A registered site keeps its last authenticated owner decision during an outage.
- **Plugins and themes with a free trial and a price.** The Plugins / Themes pages and Site & add-ons show the trial days left, the price and a Buy button; buying opens a purchase page inside the active theme and pays through Favorite Pay; the license activates by itself after approval. The owner's own site never needs a license.
- **Site time zone everywhere.** Dates and times in the admin and on the site follow the site time zone.
- **Backups.** Backups survive the connection state changing while they are built; the newest 3 are always kept and older ones are removed after 30 days; several backups can be deleted at once.
- **Update path.** Official 1.x releases and every 2.0.0 beta update to 2.0.0 and keep content, settings, extensions and registration. Same-version repair works.
- **Polish.** Cleaner Site & add-ons page, dates in the Posts / Pages / Comments lists no longer wrap, and the installer package now contains exactly one document (README.md); the full developer documentation stays in the source repository.
- **Signed-in devices and sign-in history.** The Security page lists every signed-in browser (plain device name, address, signed in, last active), signs one device or all other devices out (or every device), and keeps a sign-in history with failed attempts. Migration `023` adds `login_sessions` and `login_history`; sessions that were already open are adopted on their next click; any failure pauses the feature and never blocks sign-in.
- **Extension contract.** Plugins and themes can declare `requires_api` / `requires_core`; incompatible ones are shown with a reason and are not loaded or activated, the update check warns about extensions a new release would stop, and renamed hooks keep working through `Hook::alias()`. Extensions that declare nothing are unaffected.
- **Registries (extension API 1.1).** A generic `Registry` plus ready-made ones: shortcodes (with `[year]`, `[site_name]`, `[site_url]`), plugin permissions in the role editor, e-mail topics (the core topics now use the same registry; background cron still knows plugin topics) and plugin cards on the Profile and Security pages. Existing behaviour is unchanged.
- **Scheduled tasks (extension API 1.2).** One cron line (`app/Console/cron.php`) runs every background task of the core and of plugins; **Admin → Tools → Scheduled Tasks** shows the exact line for the site, whether the cron works, each task's last result and next run, and has Run now / Switch off. A visitor-triggered fallback keeps light tasks running on sites without cron. Tasks never overlap and a failing task does not stop the others. New table `scheduler_jobs` (migration 025).
- **Custom content types (extension API 1.3).** **Admin → Tools → Content Types** creates your own kinds of content (Events, Products, Team ...) with extra fields (text, number, date, choice list, colour, image ...) and groupings (like categories or tags). Each gets a sidebar menu, list, editor, trash and public pages (`/events`, `/events/<title>`) in the active theme; plugins and themes declare the same with `ContentTypes::register()`. Entries live in `posts` with their own `type` (never in the blog), fields in the new `post_meta` table (migration `026`); `/sitemap-content.xml` lists them. Not included yet: comments on entries and fields on normal posts/pages.
- **Settings pages and editable e-mails (extension API 1.4).** Plugins and themes declare their options with `SettingsSchema::register()` and get a ready, safe settings page (typed fields, validation, private password fields, conditional fields, Restore defaults) under **Admin → Settings**. **Admin → Settings → Email Templates** lets the site owner reword the e-mails of the core (sign-in code, password reset, e-mail confirmation) and of plugins that use `MailTemplates::register()`; links and codes cannot be removed, a test mail can be sent, the original wording can be restored. Default wording is unchanged; the e-mail confirmation greeting no longer shows HTML entities in names such as O'Brien. The media picker of the entry editor is now a shared component.
- **One logo, one favicon.** Settings → General and the theme Customizer now read and write the same value (done in `Setting`, so every theme follows without changes); migration `024` moves a logo that only lived in a theme into Settings. A "New device signed in" alert and clearer menu names (**Security & devices**) were added.
- **Faster pages.** Per-request cache for a user's roles and permissions, the signed-in user and missing optional settings (admin dashboard ~100 -> ~20 queries, profile ~60 -> 8). `.htaccess` adds compression and browser caching for static files.
- **Packaging fix.** The release file list (`scripts/runtime-files.json`) now includes every runtime file; the previous list was missing several, so a package built from it would have been incomplete.

### Protected core modules

- **The important core code no longer ships in the ZIP.** About half of the PHP code (public rendering, content models and services, the content and settings admin screens, the request guard, rule packs and SEO automation) is delivered by the Favorite Server as signed *protected modules* whose files are encrypted for the installation and its domain: `core-site`, `core-content`, `core-admin` and the optional `premium-protection` and `premium-seo`. The list the CMS accepts is `scripts/protected-modules.json` (runtime copy `app/Central/protected-modules.json`, which every updater copies); the loader is `app/Central/Modules.php` with `app/Central/InstallationKeys.php`.
- **Verified before use.** Publisher key chain (existing delegated-key code), installation and domain binding, format, CMS range, the CMS's own allow-list and strict path rules, and the SHA-256 of every decrypted file; any failure rejects the whole bundle. Older builds cannot be replayed. Activation is atomic (`storage/modules/<module>/<build>/`, private folder, `.htaccess` deny), the previous build is kept until the new one is verified, and a build that fails to load is rolled back. A modified file or cache is detected and repaired from the signed cache.
- **No visitor waits for the network.** The first fetch may block for up to 5 seconds; later refreshes run every 6 hours after the response was sent (or from an admin page load).
- **3-day offline grace** measured with the same clock as the Central policy (the last verified Server contact). After that, or with no modules, visitors get the standard 503 *Favorite Server connection required* page while installer, sign-in, password recovery, Connection recovery, Software updates, backups/restore, maintenance mode, emergency modes, break-glass and the integrity check keep working without any module.
- **Optional modules fail soft.** Without `premium-protection` or `premium-seo` the site keeps running; Protection and SEO admin pages show *Available with a connected Favorite Server*. The always-shipped emergency and break-glass logic does not depend on them.
- **Update path.** Releases that carried the protected files are updated as before (1.1.x, 1.2.x and every 2.0.0 beta); the updater and the first request after an update remove the stale protected files, and the first request fetches the modules. Development trees (marker `.cms-dev-source`, never shipped) load protected files from disk and are never purged.
- **Status.** Site & add-ons and Connection recovery show loaded versions, last refresh and the grace left, with a Refresh button. Honest scope: this is licensing and anti-copy, not secrecy; a licensed, connected installation holds the decrypted code.
- **Tooling (developer).** `scripts/analyze-modules.php` (dependency analysis and the proof that the always-shipped code never needs a protected class), `scripts/build-modules.php` (`--check`, package files for the Server import), the release builder refuses a ZIP that contains protected files or a manifest that lists them, and `tests/modules.php` / `tests/modules-kernel.php`.
- **Transport.** `Transport::request()` and `Client::request()` accept an optional response cap and timeout (default unchanged: 256 KB, 6 s); module bundles use up to 12 MB.

### Protection

- **Bot protection (server side).** Per-address rate limits for pages, form posts, search and comments; temporary bans after repeated violations; scanner traps (`/wp-login.php`, `/.env`, `/xmlrpc.php`, ...); blocked HTTP methods; User-Agent presets (HTTP libraries, scrapers, scanners, AI crawlers, SEO tools) plus custom allow/block rules; Googlebot, Bingbot, Applebot, DuckDuckBot, YandexBot, Baiduspider and Slurp are verified by reverse + forward DNS (cached) so fake crawlers are blocked and real ones are never limited; blocked/allowed IPs and CIDR ranges, and country rules behind Cloudflare. Admin, installer, Central, webhook/cron/IPN/callback and static paths are never blocked or challenged. A "log only" switch records what would happen without blocking. Off by default; a disabled module costs one `file_exists()` per request.
- **Browser check.** An optional lightweight proof-of-work interstitial ("Checking your browser...") with a signed cookie, for suspicious or all visitors; search engines and exempt paths are never challenged.
- **Form protection.** Honeypot field, signed time trap, Cloudflare Turnstile / hCaptcha / reCAPTCHA v2 (fails open by default; the secret is stored encrypted and never shown again), disposable e-mail blocking on registration and a comment length cap.
- **Security headers.** X-Frame-Options, nosniff, Referrer-Policy, Permissions-Policy, HSTS (HTTPS only) and a Content-Security-Policy (report-only or enforced), never duplicating headers that are already set.
- **Client IP.** `Request::ip()` now resolves the real visitor address behind Cloudflare (built-in ranges) or a configured proxy list, and ignores spoofed headers; rate limits, bans and stored comment IPs use it. With the module off it is `REMOTE_ADDR`, exactly as before.
- **Emergency modes.** `storage/emergency.lock` (also creatable by FTP: the single word `lockdown`, `shield`, `readonly` or `safe`) switches the site to read-only, shield (read-only + browser check + tight limits), lockdown (503 for everyone except administrators, allowed IPs and bypass links) or safe mode (plugins and theme code are not loaded; default theme). Optional automatic expiry and an automatic shield when traffic exceeds a requests-per-minute threshold. Works with the database or admin area down; owners can be e-mailed when the mode changes.
- **Break-glass.** A secret one-time link (`/emergency-access/<secret>`, only its hash is stored, rate limited) opens a minimal page to change the emergency mode without signing in, and `php bin/emergency.php status | on [mode] | off` does the same from the command line.
- **Safe mode plugin allow-list.** Safe mode can keep chosen plugins running (`em_safe_plugins`, a checkbox list of the active plugins in Settings → Protection; the lock file's `plugins` / `keep_theme` or `bin/emergency.php on safe --plugins=a,b --keep-theme` override it for one activation) and optionally the real theme (`em_safe_keep_theme`). Plugins that are not listed load nothing: no routes, hooks, menu entries or widgets. Kept plugins are read-only: Safe mode, like every emergency mode, refuses all public writes. `PluginManager::bootActivePlugins(?array $only = null)` boots only the listed active plugins. With an empty list Safe mode behaves exactly as before.
- **Read-only plugins (hardening).** New settings `plugins_readonly` (list of plugin ids), `plugins_readonly_admins` and `plugins_readonly_webhooks`: for the selected plugins only GET / HEAD / OPTIONS are served; a write request (including a `_method` override) routed to their routes, `/admin/api/*` routes or admin pages gets 405 (JSON for JSON clients). Administrators and webhook / callback / cron / IPN / notify addresses are exempt unless the switches say otherwise. The plugin loader records which plugin registered each route and admin page (routes added later by a hook are attributed through the file that defines their handler). Works with the Protection module off and in every emergency mode; free while the list is empty (the existing `enabled.flag` doubles as the switch). It blocks write requests only; it cannot stop a plugin from writing while it answers a read request or from running scheduled code.
- **Rule packs.** Bot / spam lists (User-Agent presets, scanner trap pages, disposable e-mail domains, Cloudflare ranges, search-crawler verification map, robots.txt AI crawlers, extra exempt paths) can be refreshed without a CMS update through a JSON pack signed with the owner's publisher key (Ed25519, verified once per file and cached by mtime; data only, never executed). Invalid, unsigned, tampered, older, oversized or oddly-formed packs are rejected whole and recorded; the built-in lists are always the fallback and the owner's custom lists still apply. New **Rules** tab (status, counts, upload / paste, remove, check now) and optional automatic checks (`rules_url`, `rules_auto`, `rules_check_hours`; off by default, https and public hosts only, 5 s, 256 KB, 2 redirects, after the response is sent). Owner tool `scripts/sign-rules.php` (development only).
- **Emergency modes are strictly read-only.** The bot guard's general exempt list (including `/api/`) is no longer applied by the emergency gate: in readonly, shield, safe and lockdown every write, also to `/api/...`, is refused with the same 503, and `GET /api/...` follows the mode like any public page (lockdown: 503 for visitors, administrators unaffected). Only the installer, Central endpoints, `/.well-known/`, the break-glass page and webhook / callback / cron / IPN / notify addresses stay open. The guard's own exemption of `/api/` for rate limits and challenges is unchanged.
- **Event log.** Blocked and logged events are recorded in `storage/protection/events.log` (rotated) with daily counters.
- **Admin page (Settings → Protection).** Tabs for Overview & Emergency, Content protection, Bot protection, Forms & CAPTCHA, Headers and Lists & log. One-click emergency mode buttons with confirmation, duration and visitor message; break-glass link creation (shown once) and revocation; auto-shield settings; test mode ("log only"); temporary bans, filterable event log and "Allow this IP"; warnings for settings that could lock the owner out (own address blocked, admin sign-in limited to an allow list without it, HSTS, enforced CSP). The CAPTCHA secret is write-only. Every action is POST + CSRF + the "manage settings" permission. An admin-wide banner shows an active emergency mode (with a one-click "Turn off") or test mode, at no cost while the module is off.
- **Content protection (browser side).** Optional deterrents for public pages: no right-click, no selection, no copy/cut, a "Source:" link on copied text, no image dragging, no printing, blocked DevTools/view-source/save/print shortcuts, and DevTools detection (warn, blank, redirect or count; low/normal/high sensitivity, desktop only, optional timing test limited to three attempts, redirect-loop protection, silent while the tab is hidden). A small inline script with the CSP nonce, added for guests / everyone except administrators / everyone and never for search-engine, social or other crawlers. These options only discourage casual copying.
- **IndexNow key file.** `/<32 hex>.txt` is exempt from every Protection rule so search engines can always fetch the key.

# 2.0.0-beta.9 — Cleaner Site & add-ons

- Site & add-ons redesigned without removing anything: one card per extension (identity, one badge such as "Free trial · 7 days left", then the note and the price with a Buy button, properly aligned); the stat tiles that only repeated the tab counts are gone; the Connection tab shows one status line and one fact list (website, access, CMS version, installation ID, last verified) with Manage actions (users, updates, signed update) beside it; the leftover checkout card is removed.
- License badges no longer repeat the same words twice.
- Connection tab: the header "Connected" pill shows only on the Plugins/Themes tabs (the card already states it), one "Software updates" entry plus a quick install instead of two, and "Last verified" uses the site time zone.

# 2.0.0-beta.8 — Buy is one click: price + Buy, payment on a page that looks like your website

- Site & add-ons shows, per extension, only its license state, its price and a **Buy** button (no key entry, no "trusted update" forms, no password step). Buy opens the purchase page directly.
- New core helper `render_in_theme()`: customer-facing pages added by the Server/plugins are rendered inside the ACTIVE theme's header and footer (with a safe standalone fallback).

# 2.0.0-beta.7 — Fix: "Buy a license" led to a 404

- Fix: a website that the Owner (or a domain proof) had verified kept saying "not verified yet" in its admin. The notice now follows the publisher-signed verification state from the control server; a one-time "Verified" confirmation replaces it.
- The Site & add-ons page (license state, Buy with Favorite Pay, license key activation, connection, updates) was unreachable since 1.2.1: its menu entry was removed together with its route, so every link to it gave "Page Not Found". It is registered again as a hidden admin page (opened from the Plugins/Themes pages and notices, not listed in the sidebar). Admin menu entries can now be registered as hidden.

# 2.0.0-beta.6 — Trial and license state is visible, and unlicensed plugins are not "Active"

- Plugins and Themes pages show each repository-managed extension's license state: free trial (days left and end date), "Free trial available", licensed until (or lifetime), "License needed" and expired, with a **Buy a license** link that opens Site & add-ons on that extension.
- Activating a plugin whose trial has ended is refused with a clear message instead of showing "Active" while it silently does nothing; activating one with a trial available says that the free trial started and for how long.
- An admin-wide notice lists extensions whose trial ends within 2 days or that need a license (from cached state, no network request).
- Plugin boot messages are readable ("License needed. The free trial has ended...").

# 2.0.0-beta.5 — The control site is exempt from licensing

- The CMS that hosts the Server package (the control site) never needs a license: every plugin and theme is allowed with "Owner access", with no trial, no end date and no network request, and the site is never paused for connection or verification reasons. This holds only when the Server's private vault is bound to this very installation, so a copied Server folder or another site on the same hosting gets nothing.
- A control site whose Server setup is not finished yet no longer runs out of the 3-day grace period.

# 2.0.0-beta.4 — Welcome dialog polish, faster license activation after payment

- The "Congratulations" dialog is now centred and follows the admin light/dark theme (it was pinned to the top-left and unreadable in dark mode).
- After pressing "Buy" the site forgets its cached license state for that plugin/theme, so the paid license shows up on the next page view instead of up to 5 minutes later.

# 2.0.0-beta.3 — Backups no longer fill the hosting

- Automatic retention: the newest 3 backups are always kept; the others are deleted once they are older than 30 days. It runs after every new backup and when Tools is opened (at most every 12 hours), and removes abandoned temporary files from interrupted backups. Tunable in Settings group "backup" (keep_latest, max_age_days, auto_cleanup).
- Tools & Backup Manager: tick several backups (or all) and delete them in one step; "Clean up now" button; total count and size shown.
- Safe by design: never deletes the newest 3, never touches files outside the backup directory or unrelated files, and the new backup is published before anything old is removed.

# 2.0.0-beta.2 — One time zone everywhere

- Stored times are always UTC (the PHP default time zone is forced to UTC, independent of the hosting php.ini); every displayed time follows Settings -> Site Time Zone: backups (list and new file names), dashboard, updates, import previews, email delivery log, draft/revision labels, front-end post dates and copyright year, editor autosave clock.
- New sites start in the installing administrator's own time zone (detected in the installer); the Settings page shows the current time in the selected zone.
- No database migration; stored values are unchanged. If a host previously used a non-UTC php.ini time zone, values written by older versions on that host were stored in that zone.

# 2.0.0-beta.1 — Always-available sites, automatic connection, 3-day verification

- A website that has not yet completed its Central registration keeps serving visitors for a bounded 3-day grace period (hosting or network trouble); the clock is stored in both the connection file and the database, so deleting the file does not restart it. After 3 days without a verified connection the public site is restricted until it connects (administrator sign-in, backups and updates stay available). A site that holds a publisher-signed Owner decision (Suspend/Ban) is always restricted accordingly.
- Automatic connection even when the hosting blocks server-to-server domain proof (browser challenges, read-only public directory): the site registers over an outbound, key-authenticated request as "domain unverified", stays fully controllable by the Owner (warn/suspend/ban), is shown to the Owner as unverified for 3 days and becomes permanently verified when the Owner verifies it (otherwise it is paused after 3 days and its administrator is told to install the official update and contact the Owner) and upgrades itself to a verified domain automatically when the proof starts working. No license key, code or manual step. Requires Server build 2026112701 or newer on the control server; without it the site simply stays on the 3-day grace clock.
- Administrators see a clear notice with the exact reason while registration is pending, plus Connection recovery and Software updates links. Registration keeps retrying automatically.
- One-time "Congratulations - Free License activated" dialog on the first administrator page after a successful registration.
- Version is now increased for every release so Admin -> Updates can always offer the official fix. Official protected files remain publisher-signed; if protected files are modified the site asks the administrator to restore the official release through Updates.
- Sites on any 1.0.x, 1.1.x (which report themselves as 1.1.0), 1.2.0 or 1.2.1 can now update to this release from Admin -> Updates (minimum core lowered to 1.0.0; each path is tested in CI with the installed release's own updater).
- Fixed: "Core update failed: Backup file changed or was truncated: files/storage/favorite-central-client/client.json". The update backup now archives exactly the bytes it hashed for small, frequently rewritten connection-state files and ignores their transient .tmp files, so normal visitor requests during an update can no longer break the backup (tested with a writer rewriting the file every 0.3 ms: 6/6 backups, previously 0/6). Sites that are still on an older release run the older backup code for their first update to 1.2.2; see the update note.
- No database migration. Existing connection identity, content, users, themes, plugins and settings are preserved.

# 1.2.0 — Central control and plugin/theme catalog

Free CMS/default theme; central policy client, signed updates, private SMTP/OAuth server integration and Owner-managed repository catalog. Legacy extensions remain Free until explicitly managed. Theme expiry preserves selection/settings and falls back to default. Existing migrations, content, orders, plugin state and historical releases are preserved.

# Favorite CMS Universal v1.1.0

**Release Date:** October 7, 2026  
**License:** MIT  
**Compatibility:** PHP 8.1.0 or higher, MySQL 5.7+ / MariaDB 10.3+

Favorite CMS Universal 1.1.0 delivers automatic search and social SEO metadata, comprehensive dark/light appearance across all screens, editor layout improvements, private autosaves, revision history, and package validation hardening.

## Highlights & Capabilities

### Appearance & Dark/Light System
- **Unified Theme Controller:** Shared appearance manager controlling installer, authentication, admin dashboard, customizer, default theme, and fallback templates.
- **Persistence & Synchronization:** Mode preferences persist across sessions via localStorage and fallback cookies, synchronizing across browser tabs and preview frames.
- **Semantic Color Architecture:** Semantic CSS tokens replace fixed color rules across cards, forms, badges, modals, editors, and widgets, passing WCAG 2.1 AA 4.5:1 contrast standards.
- **Responsive Stacking:** Mobile layout fixes for widget management columns, media attachment details, and editor viewports.

### Post & Page Editor Improvements
- **Sidebar & Header Layout:** Editor right sidebar correctly positions below header actions and adheres cleanly below the admin bar on desktop scroll, with a thin scrollbar for lower controls.
- **Header Actions Wrapping:** Add New, View, and Preview actions wrap gracefully on narrow viewports without clipping.

### Customizer Undo/Redo & Live Preview
- **History Integration:** Undo/Redo tracking for color inputs, typography, and section reordering.
- **Unsaved Preview Mode:** View modifications in a read-only preview frame without persisting to the database until explicit save.
- **Feedback & Navigation Guard:** AJAX save provides explicit success/error feedback, preserving edits in-flight; page exit guards prevent accidental loss.

### Private Workspace & Revision History
- **Server Autosave:** Private draft saved after an 8-second typing pause without altering published records.
- **Stale Write Protection:** Client baselines prevent overwriting concurrent updates.
- **Revision History:** Up to 30 revisions and 10 private drafts per content item with recovery into code mode.

### Media & Thumbnails
- **Original-Preserving Thumbnails:** Eligible JPEG, PNG, and WebP uploads generate 320/640/960/1280 responsive srcset variants while preserving untouched originals.
- **Safety Fallbacks:** Animated GIFs, SVGs, EXIF-oriented images, and memory-constrained files safely fall back to original assets.

### Hardened Theme & Plugin Uploads
- **Pre-Extraction Inspection:** Archive structure and manifest validation before writing to disk.
- **Type Segregation:** Automatic rejection of plugins uploaded under Themes or themes uploaded under Plugins with clear remediation messages.
- **Archive Hardening:** Blocks path traversal, symlinks, duplicate entries, and malformed manifest structures with atomic rollback on failure.

### Automatic SEO, Sitemaps & Redirects
- **Automatic Fallback:** Search title and description compute dynamically from content, excerpt, and site settings without overwriting custom inputs.
- **Social & Schema:** Open Graph, Twitter cards, and Schema.org JSON-LD (Article, WebPage, Breadcrumb, Organization) with social image fallback.
- **Slug Redirects (`019_create_seo_automation.php`):** Old post/page slugs automatically generate direct 301 redirects to current live destinations.
- **Chunked Sitemaps:** `/sitemap.xml` supports unlimited posts with 1,000-URL chunked indexes (`/sitemap-1.xml`, etc.), omitting drafts, noindex, and non-self canonicals.
- **SEO Audit & Batch Transfer:** Admin SEO audit panel, paginated CSV/JSON metadata export/import with formula neutralization and reviewed preview commit.
- **Migration Adapters:** WordPress WXR and JSON adapters import Yoast/Rank Math metadata into native SEO fields.

---

# Favorite CMS Universal v1.0.0

**Release Date:** September 25, 2026  
**License:** MIT  
**Compatibility:** PHP 8.1.0 or higher, MySQL 5.7+ / MariaDB 10.3+

Initial official public release of **Favorite CMS Universal**, a lightweight, modular, standalone PHP Content Management System engineered for high speed, dependable reliability, and straightforward deployment on shared hosting and local development environments.

## Highlights & Capabilities

### Core Architecture & Runtime
- **Standalone Zero-Dependency Runtime:** Requires only PHP and MySQL/MariaDB. No Node.js daemons, Python scripts, or terminal Composer execution needed on production hosting.
- **Fast Request Dispatch:** PSR-4 autoloading engine, singleton service container (`Container`), and clean front controller request pipeline.
- **Automatic Path Normalization:** Automatic URL detection across root domains, subdomains (`blog.example.com`), and subdirectories (`example.com/site/`) via `UrlResolver`.
- **Pre-bundled Production Vendor:** Includes HTMLPurifier 4.19.0 and PSR-4 loader pre-packaged for zero-build deployments.

### Installation & System Setup
- **5-Step Web Setup Wizard:** Guided web-based setup with automatic environment diagnostics for PHP extensions (`pdo`, `pdo_mysql`, `mbstring`, `json`, `session`, `fileinfo`, `gd`) and folder permissions.
- **Dual Database Provisioning:** "Recommended" mode with automatic `localhost:3306` defaults and custom table prefixes (`fc_`), alongside advanced custom configuration.
- **1-Click Site Migration/Restore:** Direct restoration from backup archives directly on the installer welcome screen.
- **Installation Locking:** Cryptographic `installed.lock` barrier preventing unauthorized re-installation.

### Content & Publishing
- **Posts & Pages Engine:** Hierarchical pages and categorized/tagged blog posts with customizable URL slugs, drafts, pending reviews, scheduled publishing, and published states.
- **Dual-Mode Editor:** WYSIWYG visual content editor and monospace raw HTML code editor with bidirectional synchronisation, live draft recovery, and real-time previews.
- **Sanitization & Code Protection:** Integrated HTMLPurifier filtering for untrusted submissions while preserving trusted custom code blocks and administrator raw scripts.
- **Categorization & Taxonomies:** Multi-level categories and keyword tags with post relationship tracking.

### Media Management
- **Role-Aware Storage Limits:** Tiered upload limits (Admin up to 7 GB, Moderator up to 500 MB, standard user up to 200 MB), bounded by server runtime capacities (`upload_max_filesize`, `post_max_size`).
- **File Validation & Hardening:** Multi-extension shielding, MIME validation, and executable blocking against script uploads.
- **Media Library:** Image, video, audio, and document browsing with thumbnail previews and post insertion.

### User Management & Access Control
- **6 Core Role System:** Super Admin, Admin, Editor, Moderator, Author, and Subscriber.
- **Granular Role Matrix:** Dedicated permission controls covering content publishing, editing, media management, user management, and appearance customisation.
- **Account Security:** Native `password_hash()` (bcrypt/argon2), user suspension and banning with instant active-session termination, and email verification workflows.

### Themes & Customization
- **Theme Engine:** Clean template hierarchy (`index.php`, `header.php`, `footer.php`, `sidebar.php`, `single.php`, `page.php`, `archive.php`, `search.php`, `404.php`, `functions.php`).
- **Visual Customizer:** Live appearance controls, layout orientation (Right Sidebar, Left Sidebar, Full Width), brand colors, and homepage section toggles.
- **Widget Subsystem:** 10 core widgets (Search, Recent Posts, Categories, Tags, Navigation Menu, Pages, Custom HTML, Image, Featured Post, Recent Comments) with multi-instance support across theme regions.
- **Bundled Default Theme:** Responsive, fast "Favorite Default" presentation theme.

### Generic Plugin Architecture
- **Ecosystem Decoupling:** Standalone plugin system driven by `plugin.json` manifests, isolated class bootstrapping, and lifecycle hooks (`plugin.activated`, `plugin.deactivated`).
- **Plugin Capabilities:** Dynamic URL routing (`Router`), custom admin menus and submenus (`AdminMenu`), automated database migrations (`Migrator`), and table prefix registration.
- **Fault-Tolerant Execution:** Exception isolation preventing faulty plugins from terminating core CMS execution.

### Security Defenses
- **Prepared Statements:** 100% PDO parameterized query execution protecting against SQL injection.
- **CSRF Token Protection:** Timing-safe `hash_equals()` validation on all mutating POST requests.
- **Session Protections:** Strict cookie flags (`HttpOnly`, `SameSite=Lax`, configurable `Secure`), session regeneration on privilege escalation, and versioned session invalidation.

### Operations & Maintenance
- **Native Backup & Restore:** Complete site backup creation (SQL database dump + media uploads + themes + plugins) into structured ZIP archives with SHA-256 verification and restore checkpoints.
- **Format-Aware Domain Migration:** Format-safe string replacement during restore without breaking serialized data or JSON structures.
- **Core Update Engine:** In-app update verification, maintenance mode activation, checksum validation, and atomic snapshot rollbacks.
