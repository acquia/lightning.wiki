**THIS IS A WORK IN PROGRESS.** The instructions may not work as intended, and might leave your site in an unrecoverable state.

This page explains how to migrate your site off of the Lightning profile. Once you finish this process, you will no longer be running the Lightning distribution, but you will still be using the individual Lightning components (API, Layout, Media, and Workflow).

## Prerequisites
* Your site must use Composer to manage its code base and dependencies. Most Lightning sites will natively support Composer (including sites created with [Lightning Project](https://github.com/acquia/lightning-project) or [BLT Project](https://github.com/acquia/blt-project); if your site is Composer-ready, you should be able to add modules to your site with: `composer require drupal/MODULENAME`. If your site is NOT Composer-ready, you will need to convert it, using [Composerize Drupal](https://github.com/grasmash/composerize-drupal).
* [Drush](https://github.com/drush-ops/drush) 9.7 or later.

## Uninstall Lightning
1. Update to the latest version of Lightning for your major version line, the way you normally would, following any config export and deployment procedures. Specifically:
  * If you're using Lightning 3, use the latest 3.4.x version.
  * If you're using Lightning 4, use the latest 4.1.x version.
  * If you're using Lightning 5, use the latest 5.1.x version.
2. Decouple any custom sub-profiles from Lightning. This involves modifying the sub-profiles' info files in-place, and copying default config from Lightning into the sub-profile. You only need to do this for sub-profiles whose immediate parent is Lightning. Sub-sub-profiles do not need to be changed. You can do this automatically for all children of Lightning using `drush lightning:decouple-profiles`. To decouple a single profile, use `drush lightning:decouple-profile NAME_OF_PROFILE`. To preview the changes that will be made, add the `--dry-run` option. 
3. Commit the modified sub-profiles and deploy them. Note that, if you use sub-profiles stored in separate repositories, you will need to decouple them from Lightning separately, then make sure your project is using the updated, decoupled sub-profiles. (TODO: Explain how to manually decouple a profile.)
4. Run `drush status --fields=install-profile` to find out what profile your site is using. If it's `lightning` run `drush switch:profile standard` to switch to the Standard profile.
5. Run `drush pm-uninstall lightning profile_switcher` to uninstall the Lightning profile from the database, then export config and deploy.
6. At this point, Lightning has been uninstalled from the database, but it is still present in your code base. When you are ready to remove Lightning from the code base, locate your site's root `composer.json`. It's normally found in the parent directory above the Drupal root (which is where `index.php` is stored), but it could be also located alongside `index.php` in certain cases, such as if you installed Lightning via Acquia's hosting or via one of our pre-packaged tarballs. Your root `composer.json` will normally contain `acquia/lightning` in its `require` section. Note its path.
7. Modify the root `composer.json` so that it is ready to remove Lightning. You can do this automatically with `composer run uninstall $PWD/composer.json -d path/to/lightning/profile`. (TODO: List the needed configuration that gets merged in.) Review the modified `composer.json` and ensure that everything looks right.
8. Remove Lightning from the code base:
```
composer remove acquia/lightning drupal/profile_switcher --no-update
composer update --with-all-dependencies
```
9. If Lightning is still present in the code base after this, you likely have a dependency that is requiring it. Run `composer why acquia/lightning` to find the culprit.
10. Commit changes and deploy.