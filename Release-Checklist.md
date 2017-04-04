Our release checklist:

- [ ] Update all version numbers in our components' info files (`composer release-version 8.x-2.[RELEASE#]`).
- [ ] Create a new database fixture for this version (`phing memorize -Dversion=2.[MINOR].[PATCH]`).
- [ ] Delete the oldest database fixture.
- [ ] Update .travis.yml to test the new fixture, remove the oldest fixture.
- [ ] Ensure README, UPDATE, and CHANGELOG are current.
