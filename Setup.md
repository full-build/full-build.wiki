In everything, there is a beginning. So here we start.

# Master repository
full-build works with a central repository containing the universe of all your projects. Configuring full-build means creating this "master repository". This repository is a regular repository (Git or Mercurial) where everything can be reviewed as usual. 
It's your responsibility to create a repository in Git, Gerrit or Mercurial to store this configuration. This configuration must not be opened to everyone - access should be limited to configuration manager and CI server.
The URL of the repository will be used in initial setup and when creating local workspace.

# Build artifacts
But full-build is useful when used in conjonction of CI server generating reference binaries. Binaries are stored in a public share and must be accessible to developers in order to focus them on projects.
It's also your responsibility to setup this share. Write access should be limited to CI server - developers have read access only. 
The UNC path of the share will be used in initial setup only.

# Setup
Enough words, time for initialisation. To do so, run this command:

    setup <git|gerrit|hg> <master-repository> <master-artifacts> <local-path>  
