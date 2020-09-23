# Using branches in nzbToMedia.

There are 3 active branches used in nzbToMedia:
  1. **master** branch is the stable branch that should be used for most systems.
  2. **nightly** branch includes new features that have been somewhat tested and need to be tested by a greater number of users before merging to master. Use this branch if directed to for your issue, or when it is indicated that this is required for CouchPotato/SickBeard compatability etc.
  3. All other feature branches are created for active development. Use these branches when a fix for your issue has been created for verification. As soon as tested these fixes will be merged into nightly for further testing.

**Please use nightly branch for submitting pull requests**

## Switching Branches in nzbToMedia

To switch to nightly, cd into the nzbToMedia directory and issue the following commands.

    git checkout nightly
    git pull

Then in autoProcessMedia.cfg change

    [General]
      git_branch = nightly




To switch back to master issue 

    git checkout master
    git pull

Then in autoProcessMedia.cfg change

    [General]
      git_branch = master