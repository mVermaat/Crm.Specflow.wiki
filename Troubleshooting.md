# Debugging the framework
When you get error messages you sometimes want to debug inside this framework. The NuGet package also has a symbol package. You do need the source code however. To get that, just clone the repository. The latest version of the master branch is the same as the latest non-prerelease version. 

To make this work, you need to enable the NuGet Symbol Server. In visual studio go to Tools -> Options -> Debugging -> Symbols (This is the way in VS2019). Enable to checkbox for the Nuget.org symbol server and press OK.

Now just start debugging. When you try to step-in, you will need to browse to the source code. To do that browse to the cloned repository. 