1. Ensure that README.md, UPDATE.md, and releases.yml are current. Note that UPDATE.md and releases.yml require an update for every release.

2. Run the automated script to create a release branch: `./release-branch.sh 4.1.0-beta1`

Once Travis CI passes the build:

3. Merge the release branch. (TODO: Expand on this, or automate it.)
4. In JIRA, create a new LG ticket as follows:
  * The ticket should contain the changelog for this release. It must include all changes from components which 
    have been updated. "Lightning Workflow has been updated to x.x" is *NOT* sufficient. The details of each change need to be listed -- copy and paste the changelogs from the relevant component releases.
  * The ticket should have the "User-facing changes" select list set to "Yes".
  * Once created, move the ticket to "In Progress", which will spawn a DOC ticket.
5. Generate the drupal.org release notes with this command: `./release-notes.html.sh | pbcopy`. On macOS, this will automatically them to the clipboard. Roll the release on drupal.org.
6. Create a tarball to upload to the tagged release GitHub (`./tarball.sh 3.104` will create lightning-8.x-3.104.tar.gz). Use `./release-notes.md.sh | pbcopy` to generate the release notes in Markdown format (and copy them automatically to the clipboard in macOS).
