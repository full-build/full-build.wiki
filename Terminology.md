# Repository
full-build is able to manage different repositories. For a given configuration, full-build restricts the usage to a single VCS type (Git, Gerrit or Hg supported). This is why the VCS type is mandatory when setting up a configuration.

# Package
A package comes from NuGet. full-build is able to manage different sources to get packages from.
Please note that declaration order is important !
NuGet packages are supported thanks to Paket. This is why the hidden .full-build folder contains a packages.dependencies and packages.lock. They can be edited of course but it's advisable to let full-build manage this unless you know what you are doing.

# Anthology
The role of full-build is to manage projects and dependencies (projects or packages). Obviously an anthology contains all relationship (think graph here). But it contains a bit more information like repositories URLs, reference binaries share.
Same warning as Paket files, you can tweak a little bit the file if you really know what you really know what you are doing.

