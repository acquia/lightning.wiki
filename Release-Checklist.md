Our release checklist:

- [ ] Update all version numbers in our components' info files (`composer release-version 8.x-2.[RELEASE#]`).
- [ ] Create a new database fixture for this version (`phing memorize -Dversion=2.[MINOR].[PATCH]`).
- [ ] Delete the oldest database fixture.
- [ ] Update .travis.yml to test the new fixture, remove the oldest fixture.
- [ ] Ensure README, UPDATE, and CHANGELOG are current.
- [ ] Ensure there are no outdated dependencies in [dev release on D.O](https://www.drupal.org/project/lightning/releases/8.x-2.x-dev).
- [ ] After release, run `composer release-version 8.x-2.[NEXT_RELEASE#]-dev` and make a new commit ("Back to dev")
