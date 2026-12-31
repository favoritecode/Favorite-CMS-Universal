# Extension contract (API 1.x)

Current: **API 1.5.0** (1.1 added the registries, 1.2 added the scheduler, 1.3 added custom content types, 1.4 added settings pages and editable e-mails, 1.5 added signed-in routes, admin pages and account cards for extensions that run on both editions; everything from 1.0 still works).

`FavoriteCMS\Core\ExtensionApi::VERSION` is the version of the contract between the core and plugins/themes. It is **not** the CMS version.

| Change | Version | Meaning |
|---|---|---|
| Something is added (hook, registry, manifest key) | MINOR | Old extensions keep working untouched |
| Something is removed or changes meaning | MAJOR | Announced one major release earlier; hooks are renamed with `Hook::alias()` first |
| Wording only | PATCH | |

## Manifest keys

```json
{ "requires_api": "^1.0", "requires_core": ">=2.0.0" }
```

Both are optional. Without them the extension is treated as a legacy extension and still loads. Ranges: `1`, `1.x`, `^1.2.3`, `~1.2.3`, `>=1.0 <2.0`, `^1.0 || ^2.0`, `*`.
A pre-release core (2.0.0-beta.9) counts as lower than 2.0.0.

## What the core does with it

- `PluginManager::getInstalledPlugins()` adds `api_declared` and, when the contract is not met, `compatible=false` plus an `errors` line shown on the Plugins page. `loadPlugin()` refuses to load it (reason kept in `getBootErrors()`).
- `ThemeManager::getInstalledThemes()` adds `compatible`, `errors`, `api_declared`; `activateTheme()` refuses an incompatible theme and the Themes page disables Activate.
- `release.json` carries `"extension_api"`. `UpdatePackageValidator` warns which active plugins/theme the new release would stop.
- `Hook::alias($old, $new, $since)` makes a callback added to the old tag run on the new tag (logged once per request).

## Rules for core developers

1. Never rename or remove a hook, filter, manifest key or registry method inside a major version. Add the new one and `Hook::alias()` the old.
2. Adding to the contract: bump MINOR in `ExtensionApi::VERSION` and `release.json` `extension_api`.
3. A breaking change: bump MAJOR, keep the old behaviour for one more major release when possible, document it in CHANGELOG.

## Registries (API 1.1)

Plugins and themes publish things through registries instead of editing core files. Register while your plugin starts (`plugin.php`).

| Registry | Call | What it does |
|---|---|---|
| Generic | `Registry::add($collection, $id, $definition)` / `get` / `all` / `remove` | One place for named, ordered, owner-tagged entries. Filter `registry.<collection>` can change a collection. Core entries marked `locked` cannot be replaced by a plugin. |
| Shortcodes | `Shortcodes::add('gallery', fn(array $attrs, string $content, string $tag): string => ...)` | Editors type `[gallery id="3"]` or `[box]text[/box]`. `[[x]]` shows it literally; `<pre>`, `<code>`, `<script>`, `<textarea>` and HTML attributes are never touched; a handler that throws is skipped. Built in: `[year]`, `[site_name]`, `[site_url]`. |
| Permissions | `Capabilities::register('manage_orders', 'Manage orders', 'shop', 'Description', ['admin', 'editor'])` | Appears in the role editor. Default roles get it once; the owner's later changes are never overwritten. Only written when the set changes. |
| E-mail topics | `NotificationService::registerCategory('webinars', 'Webinars', 'New webinars.', 'my-plugin', false)` | Appears on Security, devices & email with its default; the cron worker still knows it (saved copy), so no event is lost. |
| Account cards | `AccountSections::add('profile' or 'security', 'my-card', 'Title', fn(User $u): string => '<p>...</p>')` | A card on the signed-in user's own page. Empty or throwing callbacks are skipped; optional `['capability' => 'x']`. |

Already existing registries: admin menus (`AdminMenu`), account menu (`account_menu_items`), dashboard sources (`dashboard_sources`), widgets (`widgets_init`), page-builder elements (`BuilderElementRegistry`), notification sources (`cms_notification_sources`).

## Scheduler (API 1.2)

```php
\FavoriteCMS\Services\Scheduler::register('my-plugin.cleanup', function (): string {
    // do the work; return a short text (or an array) shown as the result in Tools -> Scheduled Tasks
    return 'removed 12 files';
}, 'hourly', ['label' => 'Clean old files', 'web' => false, 'timeout' => 120]);
```

- `every`: seconds, or `minute`, `5 minutes`, `15 minutes`, `30 minutes`, `hourly`, `6 hours`, `daily`, `weekly`.
- `web: true` lets the task also run after visitors' page views when the site has no cron entry. Use it only for light work.
- Register in `plugin.php` (it is executed by `app/Console/cron.php` too). A task that throws is recorded as failed; the others still run. A database lock prevents overlapping runs.
- The site owner needs exactly one cron entry: `php /path/to/site/app/Console/cron.php` every minute. Plugins must NOT ask for their own cron entry any more.
- `php app/Console/cron.php --only=<task id>` runs one task immediately.

## Content types, groupings and fields (API 1.3)

Declare your own kind of content (Events, Products, Team members ...) while your plugin or theme starts. It gets its own admin menu, list, editor, trash and public pages - no admin or routing code of your own.

```php
use FavoriteCMS\Services\ContentTypes;

ContentTypes::registerTaxonomy('event_kind', ['label' => 'Kind', 'plural' => 'Kinds', 'hierarchical' => false, 'url_base' => 'event-kind']);
ContentTypes::register('event', [
    'label' => 'Event', 'plural' => 'Events', 'icon' => '📅',
    'url_base' => 'events',            // /events (list) and /events/launch-party (one entry)
    'has_archive' => true, 'public' => true,
    'supports' => ['editor', 'excerpt', 'image'],
    'taxonomies' => ['event_kind', 'category', 'tag'],
    'capability' => null,              // or a permission from Capabilities::register() that is required instead of the normal post permissions
    'fields' => [
        ['key' => 'starts', 'label' => 'Starts', 'type' => 'date', 'required' => true],
        ['key' => 'venue',  'label' => 'Venue',  'type' => 'text'],
        ['key' => 'level',  'label' => 'Level',  'type' => 'select', 'options' => ['beginner' => 'Beginner', 'pro' => 'Pro']],
    ],
]);
```

- **Fields:** `text`, `textarea`, `number`, `email`, `url`, `date`, `select`, `checkbox`, `color`, `image`. Values are checked on save; one row per entry and field in `post_meta`. `ContentTypes::registerFields($type, [...])` adds fields to a type declared elsewhere.
- **Where entries live:** the normal `posts` table with `type = 'event'`. They never appear in the blog, its feeds, search or sitemap. Slugs are unique across all posts (a clash becomes `-2`).
- **Extra fields on the page:** with the theme's normal `single.php` the filled fields are listed under the text automatically (`'show_fields' => false` turns that off). A theme that ships `single-event.php` draws them itself.
- **In a theme:** entries are `FavoriteCMS\Models\Entry` objects (a `Post`), so every theme's `single.php` / `archive.php` already works. Read a value with `$post->field('venue')`, an image with `$post->fieldImage('cover')`, the groups with `$post->terms('event_kind')`. A theme may ship `single-event.php` / `archive-event.php` for a special design.
- **Site owners without code:** Admin -> Tools -> Content Types creates the same things. A definition from a plugin or theme always wins over a site definition with the same name.
- **Reserved names:** `post`, `page`, `category`, `tag`, `media`, `user` ... for the type name; `admin`, `api`, `blog`, `search`, `sitemap` ... for web addresses. Registering a reserved or invalid name is refused (returns `false`).
- **Theme cards:** bundled and most third-party themes link cards to `/post/<slug>`; for an entry that address answers with a 301 to the entry's own address, so every theme works unchanged.
- **Actions for plugins:** `content_entry.saved` (entry, type, isNew) and `content_entry.deleted` (id, type).
- **Sitemap:** every public entry is listed in `/sitemap-content.xml`.
- **Not included yet:** comments on entries, custom fields on normal posts/pages, per-type search and the blog sitemap/feed (they need the protected core modules to change).

## Settings pages and editable e-mails (API 1.4)

### SettingsSchema - a settings page described as data

Declare the fields; the core draws the page (Admin -> Settings -> <your title>), checks and saves the values, keeps secrets private and offers "Restore defaults". No controller, route, view or CSRF code of your own.

```php
use FavoriteCMS\Services\SettingsSchema;

SettingsSchema::register('acme-shop', [
    'title' => 'Acme Shop', 'description' => 'Everything for the Acme shop.', 'icon' => '🛒',
    'capability' => null,                           // or a permission from Capabilities::register(), required on top of "manage settings"
    'sections' => [
        ['title' => 'Store', 'fields' => [
            ['key' => 'store_name', 'label' => 'Store name', 'type' => 'text', 'required' => true, 'default' => 'My store', 'maxlength' => 40],
            ['key' => 'per_page',   'label' => 'Products per page', 'type' => 'number', 'default' => '12', 'min' => 1, 'max' => 48],
            ['key' => 'mode',       'label' => 'Mode', 'type' => 'select', 'options' => ['test' => 'Test', 'live' => 'Live'], 'default' => 'test'],
        ]],
        ['title' => 'Payments', 'fields' => [
            ['key' => 'api_key',  'label' => 'API key', 'type' => 'password'],
            ['key' => 'live_key', 'label' => 'Live key', 'type' => 'text', 'required' => true, 'depends' => ['key' => 'mode', 'value' => 'live']],
            ['key' => 'webhook',  'label' => 'Webhook URL', 'type' => 'url', 'validate' => fn($v, $all) => str_contains($v, 'localhost') ? 'Use a public address.' : null],
        ]],
    ],
]);

$perPage = SettingsSchema::get('acme-shop', 'per_page');    // int 12 until the owner changes it
```

- **Fields:** `text`, `textarea`, `number` (`min`, `max`, `step`), `email`, `url`, `date`, `select`, `checkbox`, `color`, `image` and `password`. Also `placeholder`, `maxlength`, `help`, `default`, `required`.
- **Typed reads:** `SettingsSchema::get($page, $key, $fallback)` returns a bool for checkboxes, int/float for numbers, the media id for images and the declared default until something is saved. `SettingsSchema::all($page)` returns every value. Values are normal rows of the `settings` table (group = the page id with `-` as `_`, or your `'group'`), so `Setting::get()` reads them too.
- **All or nothing:** one invalid field means nothing is saved and every problem is listed. `validate` is a callable `fn(string $clean, array $allValues): ?string` returning an error message.
- **Secrets:** a `password` field is never put into the page. A blank box keeps the saved value; "Remove the saved value" deletes it. Read it in code with `get()`.
- **Conditional fields:** `'depends' => ['key' => 'mode', 'value' => 'live']` shows the field only for that value; a hidden field is not required and its saved value is kept.
- **Actions:** `settings_schema.saved` (page id, new values, old values) and `settings_schema.reset` (page id).
- **Reserved ids:** `x`, `email-templates`, `seo`, `redirects`, `protection` and anything that is not `a-z`, `0-9`, `-`. Registering a bad definition returns `false`.

### MailTemplates - e-mails the site owner can reword

```php
use FavoriteCMS\Services\MailTemplates;

MailTemplates::register('acme.order-paid', [
    'label' => 'Order paid', 'group' => 'Acme Shop', 'description' => 'Sent when payment arrives.',
    'subject' => 'Order {order_number} is paid',
    'body' => "Hello {customer},\n\nWe received payment for {order_number}.\nTrack it: {track_url}\n\n{site_name}",
    'placeholders' => ['order_number' => ['label' => 'Order number', 'sample' => '#1042'], 'customer' => 'Customer name', 'track_url' => 'Tracking link'],
    'required' => ['track_url'],       // the owner cannot remove these from the message
]);

MailTemplates::send('acme.order-paid', $email, ['order_number' => '#1042', 'customer' => 'Rina', 'track_url' => $url]);
```

- **Admin -> Settings -> Email Templates** lists every template (the four core account e-mails first), edits subject and message with clickable placeholders, can "Save & send me a test" with sample values and "Restore original".
- **Safe by design:** `{site_name}` and `{site_url}` always work; values are inserted as plain text exactly once (a value that looks like `{url}` is not expanded again); a subject can never contain a line break; the owner's text is validated (unknown placeholders and removed required ones are refused with a clear message).
- **Storage:** the owner's wording is the setting `mail_templates` / `<template id>`; restoring removes it, so the wording shipped with your plugin returns.
- **Filter:** `mail_template.render` (mail array `subject`/`body`, template id, values) can adjust the final e-mail. All mail still goes through `MailService`, including its `pre_send_mail` filter.
- **Core e-mails:** `core.two-step-code`, `core.password-reset`, `core.email-verification`, `core.email-change` use this mechanism with their previous wording as the default. The older filters `pre_send_password_reset_email` and `pre_send_verification_email` still receive the final subject and message.

## Two editions: one extension for Core PHP and Laravel (API 1.5)

A site runs one of two editions, Core PHP or Laravel. A classic plugin (only `plugin.php`) or theme (only PHP templates) runs on Core PHP. When the owner switches, what has no version for the edition is switched off, not deleted, and works again after switching back. A plugin that depends on a switched-off plugin is switched off too.

### Plugins

Name an entry file and class for each edition in `plugin.json`:

```json
{
  "id": "acme-notes",
  "name": "Acme Notes",
  "version": "1.0.0",
  "requires_api": "^1.5",
  "tables": ["acme_notes"],
  "routes": [{ "id": "list", "method": "GET", "path": "/notes", "auth": "public", "csrf": "none" }],
  "engines": {
    "core":    { "entry": "core/NotesPlugin.php",    "class": "Acme\\NotesCore\\NotesPlugin" },
    "laravel": { "entry": "laravel/NotesPlugin.php", "class": "Acme\\Notes\\NotesPlugin" }
  }
}
```

- The Core PHP class implements `FavoriteCMS\Plugins\Contract\ContractPlugin` and receives `FavoriteCMS\Plugins\Contract\Host`.
- The Laravel class implements `Favorite\Engine\Extensions\Plugin` and receives `Favorite\Engine\Extensions\HostApi`.
- Both have one method, `public static function register($host): void`. Through the host a plugin adds filters and actions, routes, widgets, shortcodes, services, scheduled jobs, admin pages and account cards, and reads its settings and tables.
- Everything registered must be declared in `plugin.json`: `routes`, `widgets`, `shortcodes`, `scheduler`, `services`, `tables`, `admin_pages` (`id`, `title`, `capability`, `position`, `icon`) and `account_sections` (`id`, `page` = `profile` or `security`, `title`, `priority`).

| Route `auth` | Method and `csrf` |
|---|---|
| `public` | GET, `none` |
| `webhook` | POST, `hmac` |
| `signed` | GET, `none`, `{token}` in the path and `token.ttl` |
| `user`, `admin` | GET with `none`, or POST with `session` |

- **Database:** plain SQL files `database/migrations/NNN_<plugin_id>_<what>.sql`, shared by both editions. Additive only (`CREATE TABLE IF NOT EXISTS`, `ALTER TABLE ... ADD`) on declared tables written as `{{table_name}}`. Each file runs once, whichever edition is active.

### Themes

A theme works on Core PHP with `index.php` and its PHP templates. For Laravel it also needs `theme.json` and these templates in `blade/`: `layout`, `home`, `archive`, `search`, `single`, `page`, `notfound` (each `<name>.blade.php`). The default theme works on both.
