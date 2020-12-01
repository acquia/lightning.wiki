**THIS IS A WORK IN PROGRESS.** The instructions may not work as intended, and might leave your site in an unrecoverable state.

This page explains how to migrate your site off of the Lightning profile. Once you finish this process, you will no longer be running the Lightning distribution, but you will still be using the individual Lightning components (API, Layout, Media, and Workflow).

## Prerequisites
* A site running an up-to-date Lightning. You only need to be running the latest version in the line you are already on. For example, if you are using Lightning 3.4.x, be sure to update to the latest Lightning 3.4.x; you do not need to update to Lightning 4.x or 5.x.
* Your site must use Composer to manage its code base and dependencies. Most Lightning sites will natively support Composer (including sites created with [Lightning Project](https://github.com/acquia/lightning-project) or [BLT Project](https://github.com/acquia/blt-project); if your site is Composer-ready, you should be able to add modules to your site with: `composer require drupal/MODULENAME`. If your site is NOT Composer-ready, you will need to convert it, using [Composerize Drupal](https://github.com/grasmash/composerize-drupal).
* [Drush](https://github.com/drush-ops/drush).

## Uninstall Lightning
1. Run `drush status --fields install-profile` to determine which installation profile you're using. If it's `lightning`, run `drush switch:profile standard` to switch to the Standard profile.
2. Run `drush pm:uninstall profile_switcher`.
3. If and only if you are using a sub-profile of Lightning, run `drush lightning:decouple-profile NAME_OF_SUBPROFILE`, which will rebuild the sub-profile to uncouple it from Lightning. This process will modify its info file and copy several new files from Lightning into its `config` directory. To automatically do this for all Lightning sub-profiles, run `drush lightning:decouple-profiles`.
4. Locate your site's root `composer.json`. It's normally found in the parent directory above the Drupal root (which is where `index.php` is stored), but it could be also located alongside `index.php` in certain cases, such as if you installed Lightning via Acquia's hosting or via one of our pre-packaged tarballs. Your root `composer.json` will normally contain `acquia/lightning` in its `require` section. Note down its path.
5. Run the following commands:
```
cd path/to/lightning/profile
composer run uninstall /path/to/root/composer.json
cd /path/to/project/root
composer remove acquia/lightning
```