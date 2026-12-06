# Upgrade guide

What to change in your project when you move to a version that breaks something. The full list of changes is in the [CHANGELOG](CHANGELOG.md).

## From 0.2 to 1.0

- Requires `masilia/ibexa-admin-kit` `^1.0` (it was `^0.2`) and PHP `^8.3`. Update the two together: `composer update masilia/ibexa-icons masilia/ibexa-admin-kit`. A project that requires the kit itself has to raise its constraint.
- Rebuild the admin after updating (`php bin/console ibexa:encore:compile`) and hard-reload the page.
- Nothing changes in the configuration, the commands, the routes or the capabilities. A project that built its own admin pages on the kit follows [the guide of the kit](https://github.com/MasiliaLabs/ibexa-admin-kit/blob/main/UPGRADE.md).

## From 0.1 to 0.2

- Requires `masilia/ibexa-admin-kit` `^0.2` (it was `^0.1`). Update the two together: `composer update masilia/ibexa-icons masilia/ibexa-admin-kit`. A project that requires the kit itself has to raise its constraint.
- Rebuild the admin after updating (`php bin/console ibexa:encore:compile`) and hard-reload the page: the admin scripts of the page changed.
- The entry of the **Admin** menu is **Content icons manager** (it was "Icons") and so is the title of the page. Nothing to change unless a document or a test of yours names the old label.
