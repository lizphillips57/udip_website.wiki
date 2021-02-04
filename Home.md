### Git Pull:

1. Before starting to work on the code, fetch origin from the master branch and pull on the GitHub desktop application.

    The command line code for doing the equivalent should look like this (linux)

    ``cd where_you_store_your_files``

    ``git pull origin master``

(Have not tested this) A good resource is [found here](https://www.atlassian.com/git/tutorials/syncing/git-pull).

Git pull fetches and merges with the origin branch, ``master``.

If you do not want to do this, use git fetch instead.


### Git Fetch

1. Work on your local branch, making all the changes you need.
2. Commit your changes by staging them on the github desktop application or the atom github panel. Create a detailed explanation of the changes so that issues can be tracked.
3. Push/publish your work to your branch.
4. Once you have pushed all the changes you want to make, create a pull request. Again, be very detailed with the changes you made.
5. The owner of the website repository will then review the changes you made before merging your branch into master. You can continue to work on your branch in the meantime, and repeat the process when changes are made.


### Publishing
Only applies to owner.

1.  Fetch origin before publishing on the server. This requires cyberduck or some other ssh client, and publishing to github does not automatically change that.
2. Connect to the VPN or eduroam if trying to access the server.
3. Fetching origin does seem to update the files on my computer, but the upload this time did not update the files on cyberduck. Second time worked.
