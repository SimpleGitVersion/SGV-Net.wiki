## SimpleGitVersion = CSemVer ♥ Git

CSemVer (http://csemver.org) is an operational subset of Semantic Versioning (http://semver.org) that provides stronger and explicit definition of a version number. 

SimpleGitVersion applies CSemVer to Git repositories for .Net projects. Both MSBuild/csproj and DNX/project.json are supported with a primary goal: **ensuring traceability and deployment reliability**. Each and every produced assembly is stamped with version information that describes the source code base.
 
SimpleGitVersion currently implements 3 tools:
  - **SimpleGitVersionTask** is a MSBuild Task that dynamically generates version attributes during compilation.
  - **SimpleGitVersion.DNXCommands** offers the same version attributes generation for DNX projects (project.json). 
  - **SimpleGitVersion.Cake** enables Cake build system (http://cakebuild.net/) to use CSemVer.

SimpleGitVersion supports a few configurations (like defining which branches will produce CI-Build) thanks to an optional [RepositoryInfo.xml](https://github.com/SimpleGitVersion/SGV-Net/wiki/Optional-RepositoryInfo.xml-file) file.

The 3 tools are thin adapters around SimpleGitVersion.Core that implement the actual code (and can be used as-is).
