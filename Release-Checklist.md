### Components

- [ ] Run `lightning use:stable` to change all dependencies to stable releases.
- [ ] Run `composer update`
- [ ] Update CHANGELOG, even if it's "No changes since last release."
- [ ] Make a new fixture based on the previous fixture:
  - [ ] Make sure the project is installed on MySQL.
  - [ ] Run `lightning update x.x.x`, where x.x.x is the previous release.
  - [ ] Switch in to docroot and run `php core/scripts/db-tools.php dump-database-d8-mysql --schema-only='' | gzip -9 > ../tests/fixtures/x.x.x.php.gz` where x.x.x is the new release.
- [ ] Update travis.yml to test the new fixture.
- [ ] Commit and push "x.x.x Release".
- [ ] Once tests pass, tag and make release on drupal.org. Generate release notes with `lightning make:change-log`.
- [ ] Run `lightning use:dev` to return all dependencies to HEAD.
- [ ] `git commit -a -m "Back to dev." && git push && git push drupal-org`

### Profile

- [ ] Update all version numbers in our components' info files (`composer release-version 8.x-3.[RELEASE#]`).
- [ ] Run `lightning use:stable` to change all dependencies to stable releases. 
- [ ] Create a new database fixture for this version (`lightning make:fixture x.x.x`).
- [ ] Create a new LG ticket as follows:
  - [ ] The ticket should contain a Changelog section which includes all changes from components which have been updated. "Lightning Workflow has been updated to x.x" is *not* sufficient. The details of each change need to be listed. See the [Changelog for 3.0.3](https://github.com/acquia/lightning/blob/8.x-3.x/CHANGELOG.md#303) for a good example.
  - [ ] The ticket should have the "User-facing changes" select list set to "Yes" and move the ticket to "In Progress" which will spawn a DOCs ticket.
- [ ] Ensure README, UPDATE, and CHANGELOG are current.
- [ ] Ensure there are no outdated dependencies in [dev release on D.O](https://www.drupal.org/project/lightning/releases/8.x-3.x-dev). (This step can be skipped for security releases.)
- [ ] Roll the release. Use the "Release notes template" page of this wiki as the template for the release notes on d.o.
- [ ] Create a tarball to upload to a new release on GitHub (`./tarball.sh 3.104` will create lightning-8.x-3.104.tar.gz).
- [ ] After release:
  - [ ] Run `composer release-version 8.x-3.x-dev`
  - [ ] Run `lightning use:dev` to return all dependencies to HEAD. 
  - [ ] Make a new commit ("Back to dev")
