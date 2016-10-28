Conversion is the art of making things work with full-build, FTW.

Once you have configured [NuGet](NuGet) and [repositories](Repository) (hey, you did it right ?), you can move on to conversion.

Conversion works only with cloned repositories. You can quickly clone all your [repositories](Repository) using:
`fullbuild clone *`

A word of caution first : conversion is not an easy process. It has been designed to work not that bad(TM) but things can go wild sometimes. You might learn patience in this chapter (and how to do a rollback maybe).

Conversion is done in two steps : indexation and conversion. Order is important.

# Index
Indexation process scans all local `msbuild` repositories for projects (support for csproj, vbproj and fsproj). It will try to learn a lot of them:
* NuGet package dependencies
* Project dependencies
* Assembly dependencies (System for example)

Indexation process also downloads all used NuGet packages - it's important to bootstrap reference optimisation.

Once done, everything is written back in the `anthology` (stored inside `.full-build` folder) and NuGet packages are available (stored inside `.fullbuild\packages` folder and packages.dependencies). You can review them before proceeding.

To get all of this done, just run: 

`fullbuild index <repository-wildcard>`

# Conversion
Conversion is just using the anthology and apply changes to source code:

`fullbuild convert <repository-wildcard>`

The process consists of:
* Changing `ProjectReference` to full-build project references (using some carefully crafted targets)
* Changing NuGet `Reference`to full-build package references (again using some kick-ass crafted targets)
* Getting rid of Paket stuff (same as NuGet)
* Getting rid of NuGet stuff
* Getting rid of solution files - they are useless now

Please note that full-build does not remove spurious targets inclusion. You will have to do the cleanup all by yourself.

# Done
Being done on this is just a matter of building. You are strongly urged to perform a [local build](View) before committing anything.

Rules of thumb still apply, this time with converted repositories.