You have source code to manage, right ? Let see how to make it available in full-build.

# Add repository
Before adding a repository, it's wise to remind you can't mix different VCS type for repositories. If you use Git, you will have to use it everywhere.

Adding a repository is a matter to name it and specify its URI. Run following command to get this done:

`fullbuild add repo [--branch <branchId>] [--sticky] <repo-name> <msbuild|fake> <repo-uri>`
* `--branch` is optional. If you want to use a specific branch of your repository, go ahead. Otherwise, default branch will be selected
* `msbuild|fake|sticky` : choose how you want to build your repository (`msbuild` or `fake` are obvious). 
* `sticky` means you always want this repository in every workspaces enabling a large panel of shameless hacks.

Of course you can add more than one repository. Amazing.

# Drop repository
Sometimes, it's a pleasure to eradicate source code. Running this command will help you feel the joy:

`fullbuild drop repo <repo-name>`

Please note that depending on projects (more on this later), you might not be able to drop a repository if a project has a dependency on it. Nothing comes for free.

# List repositories
Viewing repositories is performed via:

`fullbuild list <repo-name>`

# Done
Remember rules of thumb ? Commit and push `.full-build` folder and let's [convert](Conversion) !