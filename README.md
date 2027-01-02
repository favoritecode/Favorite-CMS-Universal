# Favorite CMS Universal 2.0.0

**Official package:** `Favorite-CMS-Universal-v2.0.0.zip`. Use this named release asset for installation and updates; GitHub's automatically generated "Source code" archive is developer source, not the installer.

This is the one and only document shipped inside the package. Customers need only this CMS ZIP; plugins and themes are installed separately. No Owner server source, production credentials, customer database or publisher private key is included.

**বাংলা ব্যবহার নির্দেশিকা (সব ফিচার, সুবিধা ও সীমাবদ্ধতা):** https://github.com/favoritecode/Favorite-CMS-Universal/blob/main/docs/USER-MANUAL-BN.md

## Two editions: Core PHP and Laravel
The package holds both editions. They use the same database, settings, users and files, so changing the edition moves nothing.
- **New website:** the installer asks *Core PHP or Laravel*.
- **Existing website:** **Admin → Tools → CMS Edition** (super administrator and password). The card shows what keeps working and what is switched off before anything changes, and you can switch back the same way.
- **Laravel needs PHP 8.3 or newer.** The other requirements below apply to both.
- Plugins and themes made for both editions keep working after a switch. The others are switched off, not deleted, until you switch back or install their version for that edition; a theme without a version for the edition is replaced by the default theme.

## Requirements
HTTPS, PHP 8.1 or newer with PDO MySQL, mbstring, sodium, curl and ZipArchive, and a MySQL/MariaDB database. Google mail additionally needs the configured official OAuth gateway; the Owner gateway requires PDO SQLite and OpenSSL. No Node.js, production Composer installation or separate terminal service is required.

## Install a new website
1. Create an empty MySQL/MariaDB database and database user on your hosting.
2. Upload the CMS ZIP to the website root, extract it, and visit the domain. Complete the normal installer and create your administrator account.
3. The site registers itself automatically with the official service and receives the **Favorite CMS Free License**. A congratulations message confirms it. There is no key, code or API address to enter.
4. Begin managing content. Install plugins and themes from **Plugins** and **Themes**.

## Update an existing website
Keep a hosting files/database backup. In **Admin → Updates**, upload the complete official ZIP, validate it and apply the update. Same-version repair is supported. The updater preserves `.env`, per-site `config/`, content, uploads, installed extensions, settings and registration credentials. Do not extract a full installer over a live site's configuration. A site on 2.0.0-beta.N updates to 2.0.0 the same way.

## Registration and licensing
- **Drag-and-drop Widgets.** Admin → Appearance → Widgets: drag a widget from the list into any region, drag widgets up or down or into another region, or click Add for the highlighted region. The old "choose a region and press Add" controls are gone; keyboard users can use Alt + the arrow keys.
- **Default colour mode.** Settings → General → Default colour mode (Light, Dark or Follow the visitor's device) sets what people see the first time they open the site; after they switch, their own last choice is remembered and used.
- **Free site license.** Registration and the free license activate automatically on first run. Site access stays free.
- **Unverified sites.** If the site cannot prove its domain at once (for example a local or temporary address), it still works and appears at the platform owner as *unverified*. It keeps running for **3 days** while the owner verifies it or automatic verification succeeds; afterwards public access pauses. Install the latest official update and contact the platform owner to restore it.
- **Outages.** A registered site keeps its last authenticated owner decision during a temporary server outage: active stays active, suspended or banned stays restricted. A new installation runs pending during a temporary network outage and retries on later requests. Verification or authentication failures do not receive that fallback.
- **Plugins and themes with a license.** The **Plugins** and **Themes** pages show, for each paid extension, its state (*Free trial · N days left*, *License needed*, *Licensed until …*) and a **Buy** link to the **Site & add-ons** page, which lists its price and a **Buy** button. Buying opens a purchase page in your site's theme and pays through Favorite Pay; the license activates by itself once the payment is approved. Trial length, price and term are set by the platform owner.
- **The owner's own site** never needs a license.
- **Protected core modules** are delivered by the Favorite Server and need a verified connection: see *Protected core modules* below.

## Protected core modules
The important core code of Favorite CMS is **not in this ZIP**. The Favorite Server delivers it as *protected modules*: signed by the publisher, with every file encrypted for this installation and this domain. A copy of the ZIP, or of a site, is therefore incomplete and does nothing useful without a licensed, recently verified connection.
- **Modules.** `core-site` (public rendering, SEO head and sitemap), `core-content` (posts, pages, taxonomy, comments, media and their services), `core-admin` (the content and settings screens), plus two optional ones: `premium-protection` (request guard, rule packs, browser challenge and the Protection page) and `premium-seo` (SEO automation and IndexNow). The list the CMS accepts is `scripts/protected-modules.json`; a module may only ever write the files listed there.
- **First run.** The very first request fetches the modules (a few seconds, once). Afterwards a verified copy is kept in `storage/modules/` (not web-accessible) and refreshed in the background about every 6 hours after the page was sent, or when an administrator opens an admin page. A visitor never waits for the network while a valid copy exists. Every module is checked before use: publisher key chain, installation and domain, CMS version range, the allow-list, and the SHA-256 of every file; a bundle that fails any check is rejected as a whole and the previous build keeps running. A modified file in `storage/modules/` is detected when it is loaded and is repaired from the verified copy.
- **Offline grace: 3 days.** The modules keep running for 3 days after the last verified contact with the Favorite Server (the same clock as the connection status, not a second one). After that, or when no modules are available, visitors see the standard *Favorite Server connection required* page (HTTP 503, `Retry-After: 300`, not indexed) and the content tools are off.
- **Recovery always works.** The installer, sign-in, two-step and password recovery, the connection recovery page, Software updates, backups and restore, maintenance mode, emergency modes (`storage/emergency.lock`, `bin/emergency.php`), the break-glass link and the official-file integrity check are part of the ZIP and never depend on a module.
- **Optional modules fail softly.** If `premium-protection` or `premium-seo` is not available, the site keeps running with those features off and their admin pages say *Available with a connected Favorite Server*.
- **Where to look.** **Site & add-ons → Site & connection** and **Connection recovery** list every module (loaded version and build, reason if not loaded), the last verified contact, the last module refresh and the offline grace left, with a **Refresh** button.
- **Be clear about what this is.** It is licensing and anti-copy protection, not secrecy: an installation that is licensed and connected holds the decrypted code on its own server, exactly like any other PHP application. The modules only run for installations in good standing.

## If the Favorite Server is unreachable
1. **Do nothing for 3 days.** The site keeps running from its verified copy and reconnects by itself. Your content, database, users, themes and plugins are never touched.
2. **After 3 days** visitors see *Favorite Server connection required*. Sign in at `/admin/login` (it always works), open **Connection recovery** (`/admin/connection-status`) and press **Check automatic connection**, or press **Refresh** on **Site & add-ons**. When the Server answers, the site is back at once.
3. **Check your hosting.** PHP *sodium* and *curl* must be enabled, the server clock must be right, and outbound HTTPS to `favoriteweb.net` must not be blocked (a firewall, a browser/JavaScript challenge in front of the site, or a blocked DNS lookup are the usual causes). Public ownership verification also needs server-to-server HTTPS.
4. **Meanwhile** you can still create and download backups, restore a backup and install the official update from **Software updates**.
5. **Never copy core files** from another site or an old release to "fix" it: the CMS removes protected files it did not install, and only signed modules from the Favorite Server run.
6. If the page names a licence state (*License suspended*, *Site verification required*), follow its instructions or contact the Favorite CMS owner at favoriteweb.net.

## Times and dates
Every date and time shown in the admin and on the site uses the **site time zone** (Settings → General). Backup file names and listings and scheduled publishing follow the same setting.

## SEO
**Admin → SEO → Automation** switches the automatic SEO features. Titles, descriptions, canonical links and robots values you write yourself always win; everything below only adds missing information and each feature can be turned off.
- **Structured data (JSON-LD):** Article with dates, author, publisher logo, image sizes, section, keywords, word count and language; Organization `sameAs` from your social profile list; CollectionPage with an item list for categories, tags and the blog home; optional FAQPage (question headings) and VideoObject (YouTube/Vimeo embeds).
- **Meta tags:** `article:*` details, `og:locale`, `og:image` size and alt text, `twitter:site` / `twitter:creator`, `summary` card without an image, large-preview robots directives, a default robots meta field, hreflang self-reference with x-default, automatic titles kept within 70 characters and a *Page N* description on later list pages.
- **Sitemap:** `lastmod` for the home page and categories, tags that have posts, and image entries (featured and content images). **robots.txt:** an improved default (admin excluded, assets allowed, sitemap announced) that never replaces text you edited, plus an optional *Block AI crawlers* switch.
- **Content output:** on public pages only, images get a missing alt text from the media library or file name, lazy loading, width/height and external links get `rel="noopener noreferrer"`. Stored content is never changed.
- **IndexNow:** published, changed and removed pages are announced to participating search engines after the page has been sent (not from local/private addresses; at most once per address every 10 minutes). The key file `/<key>.txt` is created automatically; the Automation tab shows the last ping and has a test button.
- **SEO health:** the content audit also reports long titles, short/long descriptions and missing social images. Plugins can listen to `content.published`, `content.updated`, `content.unpublished` and `content.deleted` (arguments: type, id, URL; register with 3 accepted arguments).

## Signed-in devices and sign-in history
**Admin → Profile → Security & email preferences** now shows, for your own account:
- **Signed-in devices.** Every browser that is signed in, named in plain words (for example *Chrome on Windows*), with its network address, when it signed in and when it was last active. This device is marked.
- **Sign out one device.** The *Sign out* button ends that device's session; it is logged out within about 30 seconds and its saved "remember me" sign-in is removed too.
- **Sign out all other devices** keeps this device signed in and ends every other session on their next click. **Sign out everywhere** also ends this one.
- **Sign-in history.** Your newest 100 sign-ins, failed passwords, wrong two-step codes, sign-outs and device sign-outs (kept for 6 months), with device and address, so you can see if someone tried your account. A failed attempt for an unknown name is kept only if it looks like a name or e-mail.
- **New device alert.** The first sign-in from a device name and address this account has not used before sends the security e-mail "New device signed in" with a link to this page.
- Where to find it: **Profile → Devices & sign-in history**, the sidebar entry **Security & Devices**, and the account menu on the site (**Security & devices**).
- A password change or a two-step change still ends all other sessions, as before. Sessions that were already open when you update appear in the list on their next click.
- Nothing here can lock you out: if the tables are unavailable the feature pauses itself and sign-in works as usual. Only a hash of each session token is stored. No location lookup is made and the raw browser string is never shown.

## Extension contract (plugins and themes)
The CMS now has a versioned contract with plugins and themes (`FavoriteCMS\Core\ExtensionApi`, currently **API 1.5.0**). It changes only by adding things (minor) and breaks nothing inside a major version, so extensions keep working as the core grows.
- A plugin (`plugin.json`) or theme (`theme.json`) may add `"requires_api": "^1.0"` and `"requires_core": ">=2.0.0"`. Written with simple ranges (`^1.0`, `~1.2`, `>=1.0 <2.0`, `1.x`, `^1.0 || ^2.0`).
- Extensions that say nothing keep working exactly as before. Extensions that name a version this site cannot provide are shown as not compatible with a plain reason, are not loaded (plugins) or cannot be activated (themes), instead of breaking the site.
- Before a core update, the update check lists active plugins and the active theme that the new release would stop (a warning), when the release declares its `extension_api`.
- **Registries (API 1.1).** Plugins and themes can add shortcodes (`[year]`, `[site_name]`, `[site_url]` are built in), permissions that show up in the role editor, e-mail topics on the Security page and cards on the Profile and Security pages, without touching core files. See `docs/EXTENSION-API.md` in the repository.
- When the core renames a hook it declares an alias (`Hook::alias($old, $new, $since)`), so extensions written for the old name still run.

## Scheduled tasks (one cron for everything)
**Admin → Tools → Scheduled Tasks** lists every background task of the site and its plugins (sending queued e-mails, publishing scheduled posts, plugin jobs) with its last run, result and next run, plus **Run now** and **Switch off** buttons.
- **One cron line.** Add this once in your hosting panel (it is shown with the real path on that page), every minute (every 5 minutes also works): `php /path/to/your/site/app/Console/cron.php`. It runs whatever is due, plugins included, so no plugin needs its own cron entry. The page tells you whether the cron is working.
- **No cron? Still works.** Light tasks also run after visitors' page views (after the page was already sent, at most once a minute) until a cron entry is delivering; this can be switched off on the same page.
- **Safe.** A task never runs twice at the same time, a failing task does not stop the others, and `cron.php --only=<task id>` runs a single task. The older `app/Console/notifications.php` and `publish-scheduled.php` still work.
- **For developers:** `Scheduler::register('my-plugin.job', fn() => 'result text', 'hourly', ['label' => 'My job', 'web' => false])`.
## Your own kinds of content (custom content types)
**Admin → Tools → Content Types** lets you add kinds of content besides Posts and Pages - for example Events, Products, Team members or Recipes - without any code.
- **Content type.** Give it a name and a web address (`/events`). It gets its own sidebar menu, list (search, drafts, trash), editor and public pages (`/events` and `/events/launch-party`), drawn with your active theme.
- **Extra fields.** Add a price, a date, a venue, a colour, a choice list, a picture ... to every entry of that type. They are checked when saving and listed under the text on the website (switchable).
- **Groupings.** Make sets such as Genres or Brands (with parents like categories, or free words like tags), attach them to one or more types and manage them from the type's menu.
- Entries never appear in your blog, its search or its feed. `/sitemap-content.xml` lists them for search engines.
- **For developers:** `ContentTypes::register('event', [...])`, `ContentTypes::registerTaxonomy(...)` (extension API 1.3). Not included yet: comments on entries and custom fields on normal posts and pages.

## Settings pages and e-mail wording
- **Plugin and theme settings in one place.** A plugin or theme that declares its options gets a page under **Admin → Settings** automatically, with the same look, safe saving, private password-style fields and a **Restore defaults** button.
- **Email Templates.** **Admin → Settings → Email Templates** changes the words of the e-mails your site sends: the sign-in code, password reset and e-mail confirmation, and the e-mails of plugins that offer it. Click a placeholder like `{site_name}` to insert it. A message that carries a link or a code must keep it, so nobody can lock people out by accident. **Save & send me a test** mails the result to you; **Restore original** brings the original wording back.
- **For developers:** `SettingsSchema::register()` and `MailTemplates::register()` / `send()` (extension API 1.4).

## One logo, one favicon
The site logo and favicon live in **Settings → General**. The theme **Customizer** shows and edits the very same values, so you set them once, in either place, and every theme (installed or installed later) uses them. Remove the logo in one place and it is gone in both. Updating from an older version keeps what visitors see today: a logo that only existed inside a theme becomes the site logo (migration `024`). The live preview still shows an unsaved logo without saving it.

## Speed
- Permission checks, the signed-in user and missing optional settings are answered once per page instead of once per check: the admin dashboard went from about 100 database queries to about 20, the profile page from about 60 to 8.
- The bundled `.htaccess` now compresses text (HTML, CSS, JS, JSON, XML, SVG) and lets browsers keep images and fonts for 30 days and CSS/JS for 1 day. Theme and plugin files already carry `?v=<version>`, so updates still show at once. If your host does not load `mod_deflate` / `mod_headers` the rules are skipped silently.

## Backups, retention and restore
**Admin → Tools → Backups & System Health**
- **Download database (.sql)** downloads a real MySQL/MariaDB script. Select the destination database in phpMyAdmin and import it, or run `mysql database_name < backup.sql`.
- **Generate complete backup (.zip)** creates a checked archive. Keep all three include options checked for the complete site.
- **Automatic cleanup:** the newest **3** backups are always kept; older ones are deleted after **30 days**. You can also select several backups and delete them manually.

Archive structure: `files/` (website files, configuration and dotfiles, application, dependencies, uploads, all themes and plugins, installation identity), `database.sql` (structure and data of this installation's tables) and `manifest.json` (selections, counts, sizes and SHA-256 checksums). Backup archives, temporary files, caches, sessions, logs and update staging are excluded. Unreadable files or symbolic links stop a backup with an error instead of being silently skipped, and size/hash are verified before the ZIP becomes available. Pause publishing and uploads while a backup runs.

Restore: (1) keep a separate copy of the current files and database; (2) for complete hosting recovery copy the **contents** of `files/` into the website root, including hidden dotfiles, then import `database.sql` into the selected database; never serve the backup archive itself; (3) the admin ZIP restore restores data, uploads, themes and plugins and intentionally keeps the running core, configuration and connection files; use the signed official updater to repair core. Raw SQL uses the original table prefix; the admin restore can migrate the prefix. Routine, trigger and event imports need matching MySQL privileges.

## Recovery and safe repair
- Protected executable files carry a publisher-signed integrity inventory. Mutable per-site configuration is kept and is not treated as an immutable template.
- `/admin/login?safe_repair=1` and `/admin/connection-status` keep authenticated recovery access. Restore the signed official ZIP for a damaged core; re-verify a damaged connection with the current administrator password. Owner restrictions are preserved. When the status is *Active / Verified*, use **Open dashboard** to leave safe repair mode.
- Public ownership verification needs server-to-server HTTPS access; a browser-only challenge can prevent it. Local installations register with outbound installation-key proof and are listed separately; an offline machine cannot be discovered before it contacts the official service.
- A self-hosted PHP installation is not absolutely tamper-proof. The central directory holds installation and account metadata disclosed in the installer and recovery screen; passwords, tokens and private content are not synchronized.

- Owner decisions reach administrators: a **warning** keeps the site running and shows a dismissible notice (with the owner's reason) on every admin page; an owner **retirement** pauses the public site like a suspension while administrators can sign in and use **Download backup** on the recovery page; restoring resumes the site by itself. Status is rechecked when an administrator opens a page (about 60 s) and at most every 2 minutes for visitors; a signed "policy changed" ping at `/favorite-central-ping` only triggers an immediate recheck.

## Protection
Core bot protection, emergency modes and real-client-IP detection (off by default; configuration lives in the `protection` settings and `storage/protection/`).
- **Switch it off from FTP:** delete `storage/protection/enabled.flag`. **Emergency lock from FTP:** create `storage/emergency.lock` containing one word (`lockdown`, `shield`, `readonly` or `safe`) and delete it to return to normal; or run `php bin/emergency.php status|on [mode]|off`.
- **Modes:** *readonly* (visitors can read, nothing can be changed), *shield* (read-only + browser check + tight limits), *lockdown* (HTTP 503 for the public; administrators, allowed IPs and bypass links get in), *safe* (no plugins or theme code, default theme). Administrators are never blocked; only the installer, Central endpoints, `/.well-known/`, the break-glass page and webhook / callback / cron / IPN / notify addresses stay open in emergency modes. The bot guard's exempt list (`/api/`, uploads, ...) does not apply to emergency modes, so writes to plugin APIs such as `POST /api/...` are refused like every other write, and `GET /api/...` follows the mode like any public page.
- **Safe mode can keep chosen plugins running.** In **Settings → Protection** tick the (active) plugins that must stay on in Safe mode, for example a shop or payment plugin; everything else stays off and registers nothing. Selected plugins stay online for **reading only**: Safe mode (like every emergency mode) refuses every public write, so nothing can be saved or submitted while it is on. Optional: keep your own theme and its `functions.php` (default: the default theme is forced). The lock file may carry `"plugins": [...]` and `"keep_theme": true|false` for one activation; command line: `php bin/emergency.php on safe --plugins=a,b --keep-theme`. An empty list behaves exactly like before.
- **Read-only plugins (extra security, no emergency needed).** In the Overview tab pick plugins that must always be read-only: visitors can view them, but any write request (POST, PUT, PATCH, DELETE or a `_method` override) sent to one of their routes, their `/admin/api/*` routes or their admin pages is refused with 405 (JSON for clients that want JSON). Signed-in administrators stay exempt so you can still configure the plugin (switch: block them too), and webhook / callback / cron / IPN / notify addresses stay exempt so payment and cron callbacks keep working (switch: block those too). The CMS records which plugin registered each route and admin page. It works whenever the list is not empty, even with the Protection module switched off and in every emergency mode, and costs nothing while the list is empty. Limits: it blocks write *requests* to the plugin's addresses; it cannot stop a plugin's own code from writing to the database while it answers an ordinary read request, or from running scheduled or hook code.
- **Rule packs (update the bot and spam lists without a CMS update).** The built-in lists (bot names, scanner pages, AI crawlers, disposable e-mail domains, Cloudflare ranges, verified search crawlers, AI crawlers in robots.txt) can be replaced by a small signed JSON data file. The pack must be signed by the owner's publisher key (the same key that signs the release manifest), is verified before use and is never executed; a bad, unsigned, older or oversized pack is rejected as a whole and the built-in rules keep working. Your own custom lists always still apply on top. Upload a pack in the **Rules** tab (works offline), or set an https address and optionally turn on automatic checks (off by default; at most once per interval, after the visitor's page was sent, public hosts only). Owner tool: `php scripts/sign-rules.php rules-input.json <publisher-key.secretbox> <publisher-recovery.key> <output.json>` (a development tool, not part of the installer package).
- **Break-glass:** a private link `/emergency-access/<secret>` (only its hash is stored) lets the owner change the mode without signing in.
- **Behind Cloudflare or a proxy** set the trusted proxy mode so rate limits and bans see the real visitor address; forged `CF-Connecting-IP` / `X-Forwarded-For` headers from other addresses are ignored.
- **Admin page:** **Settings → Protection** has seven tabs: *Overview & Emergency* (status card, one-click mode buttons with a duration and visitor message, auto-shield, the break-glass link shown once after you create it, FTP / SSH / locked-out instructions, today's counters and recent events, and the master and log-only switches), *Content protection*, *Bot protection*, *Forms & CAPTCHA*, *Headers*, *Rules* (rule packs) and *Lists & log* (temporary bans, filterable event log, one-click "Allow this IP"). Start with **log only (test mode)**: every rule records what it would do and nobody is blocked. A red or amber banner on every admin page shows an active emergency mode (with a one-click **Turn off**) and a small amber banner shows test mode; neither costs anything while the module is off.
- **Content protection** (optional, off by default) discourages casual copying: right-click, text selection, copy/cut, a "Source:" link on copied text, image dragging, printing, common shortcuts (F12, Ctrl/Cmd+Shift+I/J/C/K, Ctrl/Cmd+U/S/P) and DevTools detection (warn, blank page, redirect to the home page or a chosen address, or just count) with sensitivity, desktop-only and loop-protected redirects. It is a small, dependency-free inline script (CSP nonce) added only to public pages for the chosen audience (guests, everyone except administrators, or everyone); search-engine, social and other crawlers always receive the clean page. **It cannot stop a determined visitor** - anything shown in a browser can be saved; real protection comes from bot protection and emergency modes.
## Email
Configure mail in **Settings → SMTP**: Continue with Google, manual SMTP, or PHP Mail where the host supports it.
