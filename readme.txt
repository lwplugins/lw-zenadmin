=== LW ZenAdmin ===
Contributors: lwplugins
Tags: admin, notices, dashboard, widgets, cleanup
Requires at least: 6.6
Tested up to: 7.2
Stable tag: 1.4.3
Requires PHP: 8.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Clean up your WordPress admin — notices sidebar, dashboard widgets, admin menu, and admin bar manager.

== Description ==

LW ZenAdmin declutters your WordPress admin interface with four focused features:

= Notice Collector =

All admin notices are collected into a clean sidebar panel accessible from the admin bar. No more visual clutter breaking your admin layout.

* Notices badge in the admin bar with live count
* Slide-in sidebar panel with all collected notices
* Flash-free — notices are hidden before they render
* Supports dynamically added notices (plugin updates, etc.)

= Dashboard Widget Manager =

Control which widgets appear on your WordPress dashboard. Core and WooCommerce widgets are enabled by default, third-party widgets are hidden until you enable them.

* Auto-discovers all registered dashboard widgets
* Grouped by source: WordPress Core, WooCommerce, Third-party
* Searchable show/hide lists with per-group bulk actions
* Sensible defaults — no setup required

= Admin Bar Manager =

Control which items appear in the WordPress admin bar. Hide clutter from cache plugins, SEO tools, and other plugins that add unnecessary toolbar items.

* Auto-discovers all registered admin bar nodes
* Grouped by source: WordPress Core, WooCommerce, Third-party
* Protected items (My Account, Logout) cannot be hidden — prevents lockouts
* Works on both admin pages and frontend
* Disabled by default — opt-in via settings

== Installation ==

1. Upload the `lw-zenadmin` folder to `/wp-content/plugins/`
2. Activate the plugin through the 'Plugins' menu
3. Configure under LW Plugins > ZenAdmin

Or install via Composer:

`composer require lwplugins/lw-zenadmin`

= Admin Menu Manager =

Control which menu items appear in the admin sidebar. Hide unused menus to keep things clean while protected items (Dashboard, Settings, Plugins, LW Plugins) stay visible.

* Auto-discovers all registered admin menus and submenus
* Grouped by source: WordPress Core, WooCommerce, LW Plugins, Third-party
* Protected menus cannot be hidden — prevents lockouts
* Individual submenu control with parent grouping
* WP-CLI support: `wp lw-zenadmin menu list/show/hide/reset`

== Frequently Asked Questions ==

= Does this hide important notices? =

No. All notices are still accessible via the admin bar button. They are simply moved from the page into a sidebar panel.

= What happens to inline notices? =

Inline notices (`.inline`, `.below-h2`) are left in place as WordPress intended.

= Can I disable just one feature? =

Yes. You can independently enable or disable the Notice Collector and the Widget Manager from the settings page.

== Screenshots ==

1. Admin bar with Notices button and badge count
2. Sidebar panel showing collected notices
3. Dashboard Widget Manager settings

== Changelog ==

= 1.4.3 =
* Update: Tested up to WordPress 7.2.
* Update: Development dependencies updated for open security advisories (build tooling only; the plugin code is unchanged).

= 1.4.2 =
* Fix: The admin Docs link now opens the plugin's page on docs.lwplugins.com, in Hungarian for Hungarian admin users.

= 1.4.1 =
* Change: the LW Plugins overview page is now a searchable table showing each LW plugin's status and version, with one-click activation for installed plugins; it always uses the newest version shipped by any active LW plugin.
* Fix: LW Site Manager's MCP server now lists this plugin's abilities (they were only reachable through REST).

= 1.4.0 =
* New: redesigned settings screen - side navigation, Save / Discard in the top bar with Ctrl/Cmd+S, unsaved-change tracking and a leave-page warning, loading skeletons, mobile layout.
* New: search field on the widget, menu and admin bar lists (ignores case and accents) and per-group "show all / hide all" actions that skip protected items.
* New: REST API for the settings (lw-zenadmin/v1/admin/settings, administrators only) with validated, all-or-nothing saves.
* Fix: menu, admin bar and widget names no longer include count badges or hidden text (e.g. "Comments 0 comments awaiting moderation"); stored names clean themselves on the next admin page load.
* Fix: widgets with uppercase letters in their ID could never be shown again after saving; the exact ID is now stored.
* Fix: items you did not change keep their visibility on save in every list (previously only on the Admin Bar tab).
* Change: requires WordPress 6.6 (the new settings screen needs the react-jsx-runtime script core registers from 6.6).
* Change: the classic settings tabs are removed.

= 1.3.5 =
* Fix: notices from themes and other plugins (for example a theme's purchase-code or recommended-plugins notice) could show on the LW ZenAdmin screen. They are now kept off every LW Plugins screen, whatever their markup.
* Fix: the Notices sidebar no longer collects notices on LW Plugins screens (it would have shown the ones kept off the page); it works as before everywhere else.

= 1.3.4 =
* Fix: admin bar items nested two or more levels deep (e.g. the account menu's user info and Log Out) are now listed on the Admin Bar tab, indented by level. Previously they had no checkbox, and saving the tab hid the unprotected ones with no way to restore them
* Fix: saving the settings no longer hides an admin bar item that the submitted form did not show; it keeps its current visibility
* Fix: a numeric admin bar item ID no longer breaks the Admin Bar tab

= 1.3.3 =
* Fix: review-request banners that skip the standard notice classes (any div whose class contains "review-notice", e.g. Reno Product Gallery) are now collected into the Notices panel

= 1.3.2 =
* Fix: the release package and Composer dist no longer ship tests, docs or development configuration

= 1.3.1 =
* Fix: Added uninstall.php — deleting the plugin now removes all lw_zenadmin_* options (settings, discovered widgets/menus/admin-bar items).
* Update: Tested up to WordPress 7.1.

= 1.3.0 =
* Fix: Submenu items whose parent menu was missing from the discovered data no longer disappear from the settings screen — they are listed under Third-party
* Change: Minimum PHP requirement lowered from 8.1 to 8.0
* New: Test suite, PHPStan level 5 static analysis, and a CI workflow

= 1.2.3 =
* New: LW Site Manager integration - admin cleanup abilities for AI agents
* New: lw-zenadmin/get-options - get ZenAdmin settings
* New: lw-zenadmin/set-options - update settings
* New: lw-zenadmin/list-widgets - list dashboard widgets with visibility status

= 1.2.2 =
* Fix: Smarter autoloader fallback - supports root Composer dependency installs

= 1.2.1 =
* Fix: Graceful error when autoloader is missing (admin notice instead of fatal error)

= 1.2.0 =
* New: Admin Bar Manager — hide/show admin bar items (LiteSpeed, WP Rocket, etc.)
* Auto-discovery of all registered admin bar nodes
* Grouped UI: WordPress Core, WooCommerce, Third-party
* Protected items (My Account, Logout) cannot be hidden
* Works on both admin pages and frontend
* Feature is disabled by default — opt-in via settings

= 1.1.2 =
* Minor fix

= 1.1.1 =
* Hash-based tab navigation on settings page
* Updated ParentPage with SVG icon support from registry

= 1.1.0 =
* Add Admin Menu Manager — hide/show admin sidebar menu items
* Auto-discovery of all registered menus and submenus
* Grouped UI: WordPress Core, WooCommerce, LW Plugins, Third-party
* Protected menus (Dashboard, Settings, Plugins, LW Plugins) cannot be hidden
* WP-CLI commands: menu list, show, hide, show-all, hide-all, reset
* Feature is disabled by default — opt-in via settings

= 1.0.4 =
* Minor fix

= 1.0.3 =
* Minor fix

= 1.0.2 =
* Update Hungarian translation (hu_HU)
* Regenerate MO binary

= 1.0.1 =
* Add GitHub Actions release workflow
* Add Hungarian translation (hu_HU)
* Add POT template file for translations

= 1.0.0 =
* Initial release
* Notice Collector with sidebar panel
* Dashboard Widget Manager with auto-discovery

== Upgrade Notice ==

= 1.0.0 =
Initial release.
