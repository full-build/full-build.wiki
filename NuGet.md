OK, you did manage to survive workspace creation. Good !

Time is gone where everything was develop in-house. Now, we take components on shelves, and plug them together.
NuGet can be a great tool if you do not abuse it. full-build tries to do its best to avoid relying on this. If possible, NuGet packages are converted back to projects if sources are available in one of a repository.

In this chapter, we will declare NuGet sources from which projects will be able to take dependency on.

# Add NuGet source
After setup, anthology is pretty much empty. To add a NuGet source, use following command:

`add nuget <nuget-url>`
* `nuget-url` : url of NuGet source
`nuget-uri` could be for example https://www.nuget.org/api/v2/

# List NuGet sources
Viewing NuGet sources is simple as running this command:

`list nuget`

# Drop NuGet source
Well, this is not supported. Come back later !

# Done
Anthology is starting to take shape. We now have a source for NuGet packages. 
I'm sure you have forgotten about rules of thumb : commit and push `.full-build` folder.

Now, let's start adding [repositories](Repository).