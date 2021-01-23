1. Before starting to work on the code, fetch origin from the master branch and pull on the GitHub desktop application
The command line code for doing the equivalent should look like this (linux)
+cd where_you_store_your_files+
+git pull origin master+

(Have not tested this) A good resources is [found here](https://www.atlassian.com/git/tutorials/syncing/git-pull)

Git pull fetches and merges with the origin branch, which has been specified as master in this case. If you do not want to do this, use git fetch instead.
You may need to 
1.  Have to fetch origin before publishing on the server. This requires cyberduck or some other ssh client, and publishing to github does not automatically change that.
