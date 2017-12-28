Our release checklist:

- [ ] Update all version numbers in our components' info files (`composer release-version 8.x-3.[RELEASE#]`).
- [ ] Create a new database fixture for this version (`phing memorize -Dversion=2.[MINOR].[PATCH]`).
- [ ] Delete the oldest database fixture.
- [ ] Update .travis.yml to test the new fixture, remove the oldest fixture.
- [ ] Ensure README, UPDATE, and CHANGELOG are current.
- [ ] Ensure there are no outdated dependencies in [dev release on D.O](https://www.drupal.org/project/lightning/releases/8.x-3.x-dev).
- [ ] After release:
  - [ ] Run `composer release-version 8.x-3.x-dev`
  - [ ] Update each of Lightning's components to HEAD (`composer require drupal/lightning_[COMPONENT]:1.x-dev`)
    
    ```
    composer require drupal/lightning_api:1.x-dev drupal/lightning_core:1.x-dev drupal/lightning_layout:1.x-dev drupal/lightning_media:1.x-dev drupal/lightning_workflow:1.x-dev
   ```   
 
  - [ ] Make a new commit ("Back to dev")
