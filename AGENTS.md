# Discuz! 4.1.3 - Agent Guide

## Project Overview

Legacy Chinese BBS forum (Comsenz Inc., 2006). PHP 4/5 era code, now MIT-licensed.
No modern tooling: no composer, no npm, no CI/CD, no test suite, no linter, no .gitignore.
**PHP 8.4+ compatible** — upgraded from mysql_* to mysqli, removed magic_quotes, replaced all preg_replace /e with preg_replace_callback, fixed count() TypeError, disabled mysqli exception mode.

## Architecture

**Bootstrap chain**: Every page script sets `define('CURSCRIPT', '...')` then requires `include/common.inc.php`, which:
- Loads `config.inc.php` (DB credentials, table prefix `cdb_`)
- Connects to MySQL via `include/db_mysql.class.php` (mysqli extension)
- Extracts `$_GET`, `$_POST`, `$_COOKIE` into global scope via `extract(daddslashes(...))`
- Loads cached settings from `forumdata/cache/cache_settings.php`
- Restores user session from cookie `auth`
- Loads page-specific cache if CURSCRIPT is in `[index, forumdisplay, viewthread, post, blog]`
- Runs plugin hooks, cron tasks, then hands control back to the page script

**Key directories**:
- `include/` - core: functions, classes, cron jobs (`crons/`), charset tables (`tables/`)
- `admin/` - admin panel modules, each a `.inc.php` loaded by `admincp.php`
- `templates/default/` - `.htm` template files with custom Discuz syntax
- `forumdata/cache/` - generated PHP cache files (settings, styles, usergroups, etc.)
- `forumdata/templates/` - compiled template PHP files (generated, do not edit)
- `api/` - external integrations (passport, avatar, qihoo search, alipay)
- `plugins/` - plugin scripts (empty by default)
- `wap/` - mobile WAP interface
- `install/discuz.sql` - full database schema (1795 lines)

**Entry points** (root `.php` files):
`index.php`, `forumdisplay.php`, `viewthread.php`, `post.php`, `register.php`,
`logging.php`, `member.php`, `pm.php`, `search.php`, `admincp.php`, `plugin.php`,
`misc.php`, `blog.php`, `stats.php`, `attachment.php`, `archiver/`

## Code Patterns

- **Access guard**: Every PHP file starts with `if(!defined('IN_DISCUZ')) exit('Access Denied');` - never remove this
- **No autoloading**: All includes are manual `require_once` with `DISCUZ_ROOT` paths
- **Global variables everywhere**: `$db`, `$discuz_uid`, `$tablepre`, `$charset`, `$timestamp`, etc. are all globals
- **Template system**: `template('name')` returns compiled template path from `forumdata/templates/`; source is `templates/default/{name}.htm`
- **Language files**: `language('name')` loads from `templates/default/{name}.lang.php`
- **Cache regeneration**: If `forumdata/cache/` files are missing, `common.inc.php` auto-regenerates them via `include/cache.func.php` and exits with a "Caches successfully created" message

## Security Concerns (Legacy Code)

- `config.inc.php:17` contains plaintext database credentials - never commit real credentials
- Extensive use of `extract()` on raw user input (`common.inc.php`) - user input becomes global variables (mitigated with EXTR_SKIP)
- SQL queries built via string concatenation, not parameterized queries

## Development

**No build/test/lint commands exist.** Manual verification only.

To run locally:
1. Requires PHP + MySQL (or PostgreSQL)
2. Set `attachments/`, `customavatars/` and `forumdata/` writable
3. Open `install.php` and complete the installation wizard (it creates the database tables from `install/discuz.sql` and generates `config.inc.php` from `config.inc.php.dist`)
4. After installation, delete `install.php` and enter `admincp.php`

**Cache files** in `forumdata/cache/` are generated, not hand-edited. Editing them directly has no lasting effect - they get regenerated.

**Template workflow**: Edit `.htm` files in `templates/default/`, not the compiled `.tpl.php` files in `forumdata/templates/`. Set `$tplrefresh = 1` in `config.inc.php` to auto-recompile.

## Development Rules (Project-Specific)

- **Version numbers**: update `discuz_version.php` (`DISCUZ_VERSION`), `include/cache.func.php` (`DISCUZ_KERNEL_VERSION`), `README.md`, `README_zh.md`, `AGENTS.md` and `CLAUDE.md` whenever the release version changes. The two PHP constants must match the Git tag used by the release workflow.
- **UI version display**: templates use `$version`; `include/common.inc.php` refreshes it from `DISCUZ_VERSION` after loading settings cache. Never hardcode a release number in templates or edit cached values as the only fix.
- **Installer**: `install.php` is the supported installer; `config.inc.php.dist` is the template used to generate `config.inc.php`. Never commit a generated `config.inc.php` (it is ignored by Git).
- **Do not auto-delete the installer**: `admin/home.inc.php` must not unlink `install.php`; keep the admin-home reminder and the installation-success reminder until the user deletes it manually.
- **Release process**: releases are built by the GitHub Actions workflow on `4.*` tags, not by manually creating GitHub releases. Update `CHANGELOG.md` and `.github/release-notes.md` before tagging. The package excludes `config.inc.php`, `forumdata/cache/`, `forumdata/templates/` and runtime logs.
- **Verification**: use the `localhost/wenyinos-php:8.5-fpm` container for PHP checks and a MySQL 5.7 container for installer tests; run `php -l` over all PHP files and complete a fresh installation flow before release.

## Conventions

- File encoding: mixed (GBK source with UTF-8 output; `$charset = 'utf-8'` in config)
- PHP open tags: `<?php` (standard) but some files use short tags `<?` (e.g., `plugin.php`)
- No namespace usage; all functions are global
- Database queries use `$db->query()` / `$db->fetch_array()` / `$db->result()`
- Table names use `$tablepre` prefix (default `cdb_`)
- Error suppression with `@` operator is common throughout
