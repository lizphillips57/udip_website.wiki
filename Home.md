1. Before starting to work on the code, fetch origin from the master branch and pull on the GitHub desktop application
The command line code for doing the equivalent should look like this (linux)
+cd where_you_store_your_files+
+git pull origin master+

(Have not tested this) A good resources is [found here](https://www.atlassian.com/git/tutorials/syncing/git-pull)

Git pull fetches and merges with the origin branch, which has been specified as master in this case. If you do not want to do this, use git fetch instead.
You may need to 

2. Work on your local branch, making all the changes you need.
3. Commit your changes by staging them on the github desktop application, or the atom github panel. Create a detailed explanation of the changes you made so that it is easy to trace back issues.
4. Push/publish your work to your branch.
5. Once you have pushed all the changes you want to make, create a pull request. Again, be very detailed with the changes you made.
6. The owner of the webstie repository will then review the changes you made before merging your branches. You can still work on your branch and repeat the process every time you work on the website.

PUBLISHING (Will only apply to owner)

1.  Have to fetch origin before publishing on the server. This requires cyberduck or some other ssh client, and publishing to github does not automatically change that.
2. Connect to the VPN or eduroam if trying to access the server
3. Fetching origin does seem to update the files on my computer, but the upload this time did not update the files on cyberduck. Second time worked.
