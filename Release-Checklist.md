### Components

- [ ] Change the dependency on lightning_core to a tagged release (i.e. `drupal/lightning_core: 2.x-dev —> drupal/lightning_core: ^2.[LATEST_PATCH]`). For Lightning Core, change Drupal core constraint to a tagged release with tilde and three digits (i.e. `drupal/core: 8.5.x-dev —> drupal/core: ~8.5.[LATEST_PATCH]`)
- [ ] Run `composer update`
- [ ] Update CHANGELOG, even if it's "No changes since last release."
- [ ] Make a new fixture based on the previous fixture (`lightning make:fixture x.x.x --update-from=PREVIOUS`)
- [ ] Update .travis.yml to test the new fixture, removing the oldest one if there are more than five. Keep the actual fixture file, though.
- [ ] Commit and push "x.x.x Release".
- [ ] Once tests pass, tag and make release on drupal.org. Release notes should include the stuff added to CHANGELOG.
- [ ] Change dependency on lightning_core to HEAD (i.e. `drupal/lightning_core: ^2.0 —> drupal./lightning_core: 2.x-dev`). For Lightning Core, change Drupal core constraint to HEAD (i.e. `drupal/core: ~8.5.0 —> drupal/core: 8.5.x-dev`)
- [ ] Commit and push "Back to dev".

### Profile

- [ ] Update all version numbers in our components' info files (`composer release-version 8.x-3.[RELEASE#]`).
- [ ] Update version constraints for all components to point to latest tag with caret. E.g.: `drupal/lightning_media: 2.x-dev` --> `drupal/lightning_media: ^2.3`.
- [ ] Create a new database fixture for this version (`lightning make:fixture --update-from 3.[MINOR].[PREVIOUS_PATCH] 3.[MINOR].[PATCH]`).
- [ ] Update .travis.yml to test the new fixture, remove the oldest fixture.
- [ ] Ensure README, UPDATE, and CHANGELOG are current.
- [ ] Ensure there are no outdated dependencies in [dev release on D.O](https://www.drupal.org/project/lightning/releases/8.x-3.x-dev). (This step can be skipped for security releases.)
- [ ] After release:
  - [ ] Run `composer release-version 8.x-3.x-dev`
  - [ ] Update each of Lightning's components to HEAD. E.g.:
    
    ```
    composer require drupal/lightning_api:1.x-dev drupal/lightning_core:1.x-dev drupal/lightning_layout:1.x-dev drupal/lightning_media:1.x-dev drupal/lightning_workflow:1.x-dev
    ```   
 
  - [ ] Make a new commit ("Back to dev")
