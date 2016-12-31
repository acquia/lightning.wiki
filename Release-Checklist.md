Our release checklist:

- [ ] Update all version numbers in our components' info files, and the main Lightning info file.
- [ ] Create a new database fixture for this version, replacing the oldest fixture.
- [ ] Update .travis.yml to test the new fixture, replacing the oldest fixture.
- [ ] Ensure README, UPDATE, and CHANGELOG are current.
- [ ] Update version number in build-lightning.make (ensure Git branch etc. are correct)
- [ ] Run Phing package target.