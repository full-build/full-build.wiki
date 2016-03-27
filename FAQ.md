## "fb view all *" does not work
Are you on Unix ? * is a wildcard used by shell. Quote * and this should work.

## Can I use Paket with full-build ?
Something has to be used to get packages as NuGet can't work without projects. So Paket was chosen but it is used in a very constrained way to avoid messing all projects around. So please, do not use Paket to manage NuGet, just use full-build for that. Paket is used only to get coherent packages set and groups are not supported at all.
Anyway, do not edit paket.dependencies without knowing how this will deal with full-build.

## I would like to add a package to paket.dependencies
That's not the correct way.
Just add the NuGet reference in your project (using NuGet UI for e.g.), then index and convert. New package will land in paket.dependencies.

## NCrunch does not work anymore
full-build only use legal msbuild to get things done. NCrunch is trying to be smart but is taking too many shortcuts with msbuild - leading to failure to compile solution. No solution yet.