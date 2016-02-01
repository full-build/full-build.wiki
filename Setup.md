In everything, there is a beginning. So here we go.

# Master repository
full-build works with a central repository containing the universe of all your projects. Don't be scared.

Configuring full-build means creating this "master repository". This repository is a regular repository (Git or Mercurial) where everything can be reviewed as usual.

It's your responsibility to create a repository in Git, Gerrit or Mercurial to store this configuration. This configuration must not be opened to everyone - access should be limited to configuration manager and CI server.

The URL of the repository and type will be used in initial setup and when creating local workspace.

# Build artifacts
But full-build is useful when used in conjonction of CI server generating reference binaries. Binaries are stored in a public share and must be accessible to developers in order to focus them on projects.
It's also your responsibility to setup this share. Write access should be limited to CI server - developers have read access only. 
The UNC path of the share will be used in initial setup only.

# Setup
Enough words, time for initialisation. To do so, run this command with correct parameters. local-path is a local folder where you want to create your initial workspace. 

    setup <git|gerrit|hg> <master-repository> <master-artifacts> <local-path>  

full-build has initialized for you:
* a workspace under local-path
* cloned the master-repository to a folder named .full-build under local-path

Rules of thumb : 
* local-path could eventually contains files but you will never be able to commit them because they are facilities inside local workspaces - nothing more.
* .full-build is really important. It's the master repository and is there to maintain overall consistency. Any change should be committed and pushed.

# Done
So go ahead, commit and .full-build folder.
See you in [repository management](Repository).