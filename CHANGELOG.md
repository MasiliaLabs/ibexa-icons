# Changelog

All notable changes to `masilia/ibexa-icons` are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/) (before 1.0, a minor version may contain breaking changes).

## [Unreleased]

## [1.0.0] - 2026-12-06

First stable version. What a project can rely on, and what the next 1.x keep: the contracts (`src/contracts`), the configuration, the console commands (`masilia:icons:*`), the routes, the policies and the assistant capabilities (`icons.list`, `icons.search`, `icons.set`). The classes of `src/lib` and `src/bundle` are `@internal`. See [UPGRADE.md](UPGRADE.md) to move from 0.2.

### Changed
- Requires `masilia/ibexa-admin-kit` `^1.0` (it was `^0.2`) and PHP `^8.3` (it was `>=8.3`, which also allowed PHP 9). Update the kit together with this package: `composer update masilia/ibexa-icons masilia/ibexa-admin-kit`, then rebuild the admin (`php bin/console ibexa:encore:compile`) and hard-reload the page. The admin scripts import the kit from its entry points; nothing changes on the page.
- The classes of the library (`src/lib`) and of the bundle (`src/bundle`) are marked `@internal`, with the exception of the bundle class: what a project can rely on is the contracts, the configuration, the console commands, the routes and the Twig functions, as it always was. Nothing changes at run time.
- The code is formatted by PHP CS Fixer and refactored by Rector with the presets of `masilia/ibexa-dev-tools` 1.0 (`@Symfony`, PHP 8.3, typed constants, attributes of Symfony), PHPStan runs at level 8 with the strict rules (console flags are compared with `=== true`, three short ternaries are written out) and refuses an import of a class of another Masilia package (a package uses another through its contracts). The tools come from Packagist (no `repositories` entry is left), the shared workflows are pinned to a tag, the tests of the admin scripts run against the kit that Composer resolves (not a clone of it), the imports of the kit are checked, and the comparison with the previous version (`roave/backward-compatibility-check`) now stops a release that breaks the API without saying so.
- The development dependency on `masilia/ibexa-ai` stays `^3.0`; the package still only suggests it.

## [0.2.0] - 2026-11-26

### Changed
- **Breaking:** requires `masilia/ibexa-admin-kit` `^0.2` (it was `^0.1`); update the two together, see [UPGRADE.md](UPGRADE.md).
- The development dependency on `masilia/ibexa-ai` is `^3.0` (it was `^2.4`), because `ibexa-ai` 3 is the one that works with the kit 0.2; the package still only suggests it.
- The entry of the **Admin** menu is **Content icons manager** (was "Icons"); in French, "Gestionnaire d'icônes de contenu". The title of the page (heading, breadcrumb and browser tab) is the same.
- Admin: the page is built on the components and the page template of `masilia/ibexa-admin-kit` (alerts, the error row, the providers, the grey text, the page skeleton): no `ibexa-*` class is written here any more. The grey text is a little smaller, as the kit draws it, and the first breadcrumb is the admin's own "Admin" (it was "Administration" in French). It needs `masilia/ibexa-admin-kit` `^0.2`.

## [0.1.2] - 2026-11-22

### Added
- Labels (English and French, domain `forms`) for the policies of the module `masilia_icon` in Admin > Roles: `role.policy.masilia_icon` and its functions. Before, the role editor showed the raw keys.

## [0.1.1] - 2026-11-20

### Added
- Docs: a Stay informed section in the README.

## [0.1.0] - 2026-11-20

### Added
- A registry of the icons of the content types and groups (table `masilia_icon`), read by Ibexa through a configuration resolver ahead of its YAML, so an icon changes without a deploy or a cache clear.
- `masilia:icons:list`, `masilia:icons:set`, `masilia:icons:import` (the thumbnails of an Ibexa YAML file) and `masilia:icons:defaults` (the icons of the socle of `masilia/ibexa-blocks`).
- The names of icons are checked against the sprite of Ibexa; a wrong name is refused with the closest ones.
- The page Admin > Icons: the content types and groups with their icon and its origin, filters, and a panel to choose an icon among those of Ibexa. Policies `masilia_icon/view` and `masilia_icon/manage`, JSON API under `/api/masilia/icons`, texts in English and French.
- Assistant capabilities `icons.list`, `icons.search` and `icons.set` when `masilia/ibexa-ai` is installed. A choice made in the admin is never replaced by the assistant, an import or the defaults.

[Unreleased]: https://github.com/MasiliaLabs/ibexa-icons/compare/1.0.0...HEAD
[1.0.0]: https://github.com/MasiliaLabs/ibexa-icons/compare/0.2.0...1.0.0
[0.2.0]: https://github.com/MasiliaLabs/ibexa-icons/compare/0.1.2...0.2.0
[0.1.2]: https://github.com/MasiliaLabs/ibexa-icons/compare/0.1.1...0.1.2
[0.1.1]: https://github.com/MasiliaLabs/ibexa-icons/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/MasiliaLabs/ibexa-icons/releases/tag/0.1.0
