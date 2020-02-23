Projects are directories that contain the source files for a package.

The `ProjectExplorer` provides a C# API for interacting with the project files.

The `ProjectExplorer` exposes the same API that the `PackageExplorer` provides (via the `IExplorer` interface) to allow the package source files to be used in-place of a compile package for faster iteration.

![Project Explorer](img/packages-project.png)
