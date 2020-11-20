**THIS IS A WORK IN PROGRESS.** The instructions may not work as intended, and might leave your site in an unrecoverable state.

This page explains how to migrate your site off of the Lightning profile. Once you finish this process, you will no longer be running the Lightning distribution, but you will still be using the individual Lightning components (API, Layout, Media, and Workflow).

## Prerequisites
* A site running an up-to-date Lightning. You only need to be running the latest version in the line you are already on. For example, if you are using Lightning 3.4.x, be sure to update to the latest Lightning 3.4.x. You do not need to update to Lightning 4.x or 5.x.
* Your site must use Composer to manage its code base and dependencies. Most Lightning sites will natively support Composer (including sites created with [Lightning Project](https://github.com/acquia/lightning-project) or [BLT Project](https://github.com/acquia/blt-project); if your site is Composer-ready, you should be able to add modules to your site with: `composer require drupal/MODULENAME`. If your site is NOT Composer-ready, you will need to convert it, using [Composerize Drupal](https://github.com/grasmash/composerize-drupal).
* [Drush](https://github.com/drush-ops/drush).

## Uninstall Lightning
* Ensure that the `lightning_install` utility module is not installed: `drush pm-uninstall lightning_install`.
* Locate your site's root `composer.json`. It's normally found in the parent directory above the Drupal root (which is where `index.php` is stored), but it could be also located alongside `index.php` in certain cases, such as if you installed Lightning via Acquia's hosting or via one of our pre-packaged tarballs. Your root `composer.json` will normally contain `acquia/lightning` in its `require` section.
* Merge the following configuration into your root `composer.json`:
```json
TODO
```
There are two things to note here:
1. If your Drupal installation is not located in `docroot`, change `docroot` to the actual name of the directory containing Drupal. If Drupal is located in the same directory as the root `composer.json`, you can replace `docroot` with `./`.
2. If the root `composer.json` already contains some of the requirements listed above, it's okay to keep the existing requirements.
* Locate the Lightning profile's `composer.json`. It will be in the directory that contains the Lightning profile which, from the Drupal root, is usually `profiles/contrib/lightning` or `profiles/lightning`. Copy everything from its `require` section into your root `composer.json`'s `require` section. As before, it's okay to keep any existing requirements if there are collisions.
* Switch back to the project root directory (where the root `composer.json` is) and run `composer update`.
* If you installed the Lightning profile (you can check this with `drush config:get core.extension profile`):
  * Install the Profile Switcher module: `composer require drupal/profile_switcher`.
You do NOT need to do this if you installed a sub-profile of Lightning.
* If you installed a sub-profile of Lightning in your site, you will need to "flatten" the sub-profile to remove its dependency on Lightning. To do this, copy everything from the Lightning profile's `install` and `themes` lists (found in the info file) into the sub-profile's info file, merging the lists as needed and removing anything that you do NOT want to inherit from Lightning. Finally, delete the `base profile: lightning` line.
* If you installed a sub-profile of a sub-profile (or even further), you will need to patch Drupal core to add sub-profile support to the installer, *in addition* to the previous step. To do that, examine the Lightning profile's `composer.json` and copy any patch whose name is prefixed with `[subprofile support]` from its `extra.patches` section into your root `composer.json`. It will look something like this (example taken from Lightning 5.0.x):
```
TODO
```
Additionally, if you installed a sub-profile of a sub-profile of Lightning, you will need to edit the info file of the profile that immediately descends from Lightning (i.e., the profile whose `base profile` is `lightning`), as previously described.
* In the project root, run `composer remove acquia/lightning`.