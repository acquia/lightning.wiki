**THIS IS A WORK IN PROGRESS.** The instructions may not work as intended, and might leave your site in an unrecoverable state.

This page explains how to migrate your site off of the Lightning profile. Once you finish this process, you will no longer be running the Lightning distribution, but you will still be using the individual Lightning components (API, Layout, Media, and Workflow).

## Prerequisites
* A site running an up-to-date Lightning 3.4.x, 4.1.x, or 5.0 or higher.
* Your site must use Composer to manage its code base and dependencies. Most Lightning sites will natively support Composer (including sites created with [Lightning Project](https://github.com/acquia/lightning-project) or [BLT Project](https://github.com/acquia/blt-project); if your site is Composer-ready, you should be able to add modules to your site with: `composer require drupal/MODULENAME`. If your site is NOT Composer-ready, you will need to convert it, using [Composerize Drupal](https://github.com/grasmash/composerize-drupal).
* [Drush](https://github.com/drush-ops/drush).

## Uninstall Lightning
* Ensure that the `lightning_install` utility module is not installed: `drush pm-uninstall lightning_install`.
* Ensure that your site's root `composer.json` has [composer/installers](https://github.com/composer/installers) in its requirements. If not, add it with `composer require composer/installers`.
* Ensure that the `repositories` section of `composer.json` contains the following two repositories (the repository keys don't matter, but the `type` and `url` values do):
```json
{
  "repositories": {
    "drupal": {
      "type": "composer",
      "url": "https://packages.drupal.org/8"
    },
    "assets": {
      "type": "composer",
      "url": "https://asset-packagist.org"
    }
  }
}
```
If you used Lightning Project, BLT Project, or Composerize Drupal, these repositories should already be present. But check anyway!
* Add the Lightning components to your `composer.json`. To do this, look at the `composer.json` that **comes with Lightning itself** -- for example, `docroot/profiles/contrib/lightning/composer.json` (replace `docroot/profiles/contrib/lightning` with the actual path to the Lightning profile in your site). Copy everything in its `require` section to your root `composer.json`. If your root `composer.json` already requires any of these dependencies, it's okay to keep the existing ones.
* Examine Lightning's `composer.json` (as described above) and copy anything in the `extra.patches` section into your root `composer.json` file. (You may need to merge Lightning's patch set with other patches you've already applied to your site.) The patches' names do not matter; only their URLs do. You can safely ignore patches that are prefixed with `[dev]`, as these are only used for internal development purposes by the Lightning team.
* Add the following configuration to your root `composer.json` file, if it's not already present:
```json
{
  "extra": {
    "enable-patching": true,
    "installer-types": [
      "npm-asset",
      "bower-asset"
    ],
    "installer-paths": {
      "docroot/core": ["type:drupal-core"],
      "docroot/libraries/{$name}": ["type:drupal-library", "type:bower-asset", "type:npm-asset"],
      "docroot/modules/contrib/{$name}": ["type:drupal-module"],
      "docroot/profiles/contrib/{$name}": ["type:drupal-profile"],
      "docroot/themes/contrib/{$name}": ["type:drupal-theme"],
    }
  }
}
```
You should customize the paths in `installer-paths` to fit your site's actual layout. For example, if your document root directory is called `www`, not `docroot`, then replace `docroot` with `www` in the `installer-paths` section. For more information on how this works, see [this documentation](https://github.com/composer/installers#custom-install-paths).