Our release checklist:

1. [ ] Update all version numbers in our components' info files, and the main Lightning info file.
2. [ ] Create a new database fixture for this version, replacing the oldest fixture.
3. [ ] Update .travis.yml to test the new fixture, replacing the oldest fixture.
4. [ ] Ensure README, UPDATE, and CHANGELOG are current.
5. [ ] Update version number in build-lightning.make (ensure Git branch etc. are correct)
6. [ ] Run Phing package target.