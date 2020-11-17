**THIS IS A WORK IN PROGRESS.** The instructions may not work as intended, and might leave your site in an unrecoverable state.

This page explains how to migrate your site off of the Lightning profile. Once you finish this process, you will no longer be running the Lightning distribution, but you will still be using the individual Lightning components (API, Layout, Media, and Workflow).

## Prerequisites
* A site running an up-to-date Lightning 3.4.x, 4.1.x, or 5.0 or higher.
* Your site must use Composer to manage its code base and dependencies. Most Lightning sites will natively support Composer (including sites created with [Lightning Project](https://github.com/acquia/lightning-project) or [BLT Project](https://github.com/acquia/blt-project); if your site is Composer-ready, you should be able to add modules to your site with: `composer require drupal/MODULENAME`. If your site is NOT Composer-ready, you will need to convert it, using [Composerize Drupal](https://github.com/grasmash/composerize-drupal).
* [Drush](https://github.com/drush-ops/drush).

## Uninstall Lightning
* Ensure that the `lightning_install` utility module is not installed: `drush pm-uninstall lightning_install`.
* Ensure that your site's root `composer.json` has [cweagans/composer-patches](https://github.com/cweagans/composer-patches) and [composer/installers](https://github.com/composer/installers) in its requirements. If not, add them with `composer require cweagans/composer-patches composer/installers`.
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