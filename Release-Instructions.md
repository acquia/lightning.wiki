1. Ensure that README.md and UPDATE.md are current.
2. Run the automated script to create a release branch: `./release-branch.sh x.y.z`

- [ ] Create a new LG ticket as follows:
  - [ ] The ticket should contain a Changelog section which includes all changes from components which have been updated. "Lightning Workflow has been updated to x.x" is *not* sufficient. The details of each change need to be listed. See the [Changelog for 3.0.3](https://github.com/acquia/lightning/blob/8.x-3.x/CHANGELOG.md#303) for a good example.
  - [ ] The ticket should have the "User-facing changes" select list set to "Yes" and move the ticket to "In Progress" which will spawn a DOCs ticket.
- [ ] Ensure there are no outdated dependencies in [dev release on D.O](https://www.drupal.org/project/lightning/releases/8.x-3.x-dev). (This step can be skipped for security releases.)
- [ ] Roll the release. Generate the release notes with this command: `./release-notes.html.sh | pbcopy`. On macOS, this will automatically them to the clipboard.
- [ ] Create a tarball to upload to a new release on GitHub (`./tarball.sh 3.104` will create lightning-8.x-3.104.tar.gz). Use `./release-notes.md.sh | pbcopy` to generate the release notes in Markdown format (and copy them automatically to the clipboard in macOS).
