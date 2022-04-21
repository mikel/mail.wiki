Each time we release a new version of mail, we follow this release process to ensure that developers can track the changes in the change log and we can support branches into the future.

The process runs like this for releasing the next version of the gem, in this example we will release 2.8.0 gem.

1. Create a new branch (2-8-stable) off of the current master indended to be the next gem release
2. Update the `CHANGELOG.rdoc` file to add the date replacing `(unreleased)` with the date released 
3. Modify https://github.com/mikel/mail/blob/master/lib/mail/version.rb and replace `edge` with `rc1` or as appropriate
4. Commit 2 and 3 to the 2-8-stable branch
5. Build the 2.8.0.rc1 gem and push to rubygems.org
6. Switch back to the master branch
7. Clear out the entries under each subheading in the CHANGELOG and change the version to `2.9.0 (unreleased)`
8. Modify Mail::Version to `2.9.0-edge`
9. Commit 7 and 8 to the master branch

