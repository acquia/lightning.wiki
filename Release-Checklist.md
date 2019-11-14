1. Check out a new release branch, like so: `git checkout -b release/x.y.z`
2. Modify composer.json and require at least the latest stable versions of all components (e.g. `"drupal/lightning_media": "^3.13"`).
3. Run `composer update` to update all dependencies.
4. Ensure you have a MySQL server running (and it **must** be MySQL). Then create a new database fixture for this version: `DB_URL=mysql://user:password@server/db ./make-fixture.sh`
5. Ensure README.md, UPDATE.md, and CHANGELOG.md are current.

- [ ] Create a new LG ticket as follows:
  - [ ] The ticket should contain a Changelog section which includes all changes from components which have been updated. "Lightning Workflow has been updated to x.x" is *not* sufficient. The details of each change need to be listed. See the [Changelog for 3.0.3](https://github.com/acquia/lightning/blob/8.x-3.x/CHANGELOG.md#303) for a good example.
  - [ ] The ticket should have the "User-facing changes" select list set to "Yes" and move the ticket to "In Progress" which will spawn a DOCs ticket.
- [ ] Ensure there are no outdated dependencies in [dev release on D.O](https://www.drupal.org/project/lightning/releases/8.x-3.x-dev). (This step can be skipped for security releases.)
- [ ] Roll the release. Use the "Release notes template" page of this wiki as the template for the release notes on d.o.
- [ ] Create a tarball to upload to a new release on GitHub (`./tarball.sh 3.104` will create lightning-8.x-3.104.tar.gz).
- [ ] After release:
  - [ ] Run `lightning use:dev && composer update` to return all dependencies to HEAD. 
  - [ ] Make a new commit ("Back to dev")
