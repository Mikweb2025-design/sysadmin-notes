# WordPress: “There has been a critical error on this website”

> A PHP fatal error stopped the page, usually caused by a plugin, a theme or an unsuitable PHP version. The exact cause is in the PHP error log or in `wp-content/debug.log`.

Example:

```
PHP Fatal error:  Uncaught Error: Call to undefined function mb_strlen() in /var/www/html/wp-content/plugins/beispiel-plugin/inc/helpers.php:42
```

## Common causes

- A plugin or theme contains a fatal error, or an update ran only half-way.
- The PHP version does not match the plugin, theme or WordPress, for example after a PHP upgrade at the host.
- The PHP memory limit is used up (`Allowed memory size exhausted`).
- A required PHP extension is missing, for example `mbstring` or `mysqli`.
- Damaged core files or faulty edits in `functions.php` or `wp-config.php`.

## How to check

Read the error text in the debug log:

```bash
tail -n 30 /var/www/html/wp-content/debug.log
```

Check the PHP version and loaded extensions:

```bash
php -v; php -m | grep -iE 'mbstring|mysqli|curl|xml'
```

List active plugins (WP-CLI):

```bash
wp plugin list --status=active --path=/var/www/html
```

Find PHP errors in the web server log:

```bash
grep -i 'fatal' /var/log/nginx/error.log | tail -n 10
```

## Fix

1. Enable logging: set `define('WP_DEBUG', true); define('WP_DEBUG_LOG', true); define('WP_DEBUG_DISPLAY', false);` in `wp-config.php`, reload the page and read `wp-content/debug.log`.
2. Use recovery mode: WordPress emails the administrator a link that lets you pause the faulty plugin or theme.
3. Without backend access, disable all plugins with `wp plugin deactivate --all` or rename the `wp-content/plugins` folder, then re-enable them one by one.
4. Solve a theme problem by activating a default theme: `wp theme list`, then `wp theme activate `.
5. Adjust the PHP version to the requirements and install missing extensions; raise the memory limit with `define('WP_MEMORY_LIMIT', '256M');`.
6. Turn debug output off afterwards, and for damaged core files reinstall WordPress (`wp core download --force`).

## FAQ

**The recovery email never arrives. What now?**

The link goes to the administrator address stored in WordPress and requires working mail delivery. If it is missing, use the debug log and WP-CLI, or rename the plugin folder.

**Should WP_DEBUG_DISPLAY stay enabled?**

No. On a live site nothing should be displayed, because paths and error details would become public. Write only to the log file and switch the option off after troubleshooting.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/wordpress-there-has-been-a-critical-error-on-this-website/](https://daniele-michelin.com/en/errors/wordpress-there-has-been-a-critical-error-on-this-website/)**
