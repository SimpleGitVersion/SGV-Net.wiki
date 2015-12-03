This xml file may appear at the root level in the repository.

This file can define options like CI builds or StartingVersionForCSemVer that drives the behavior of *SimpleGitVersion.Core*. Its schema can be found [here](https://github.com/SimpleGitVersion/SGV-Net/blob/master/SimpleGitVersionTask/NuGetAssets/RepositoryInfo.xsd).

##StartingVersionForCSemVer

This defines the first version that should be considered in the repository:

    <?xml version="1.0" encoding="utf-8"?>
    <RepositoryInfo xmlns="http://csemver.org/schemas/2015">
      <StartingVersionForCSemVer>v0.6.0-rc</StartingVersionForCSemVer>
    </RepositoryInfo>

When this version is specified, any existing commit tag with a version lower than it is simply ignored. This is typically used to start using CSemVer on a repository that did not use it before and therefore has incoherent or invalid tags.

Another common use is when for any reason one need to boost the actual version: jumping from any current version (lower than a target) to the target.

This typically occurs when a new major version is started (let's say that work begins on v10.0.0 with a v10.0.0-alpha version): in the 'vNext' branch, simply set the `StartingVersionForCSemVer` to v10.0.0-alpha and any existing v9.X.Y current versions will be ignored.  
You may also, in this case, set the `PossibleVersionsMode` to `AllSuccessors` on the v9.X.Y branches that are still under development: the v9 of your product happily enters its "[Long Term Support](https://en.wikipedia.org/wiki/Long-term_support)" life cycle. 

##PossibleVersionsMode

This defines which set of possible versions must be used to consider a version tag as a valid one.
Default is 'Restricted': Restricted mode prevents a non-patch version to be produced whenever
a greater version exists in the repository. 'AllSuccessors' mode considers all valid successors: this can be used
on "Long Term Support" branches since this allows a 4.3.0 (and 4.4.0...etc.) to be released even if a 5.0.0 version exists. 

    <?xml version="1.0" encoding="utf-8"?>
    <RepositoryInfo xmlns="http://csemver.org/schemas/2015">
      <PossibleVersionsMode>AllSuccessors</PossibleVersionsMode>
    </RepositoryInfo>

This PossibleVersionsMode and StartingVersionForCSemVer are enough to fully drive the behavior of SimpleGitVersion. 

##Branches that support CI-Builds

Specifying which branches should generate CI-Builds assemblies and/or packages is easy:

    <?xml version="1.0" encoding="utf-8"?>
    <RepositoryInfo xmlns="http://csemver.org/schemas/2015">
      <Branches>
        <Branch Name="develop" />
        <Branch Name="master" VersionName="explore" CIVersionMode="LastReleaseBased" />
      </Branches>
    </RepositoryInfo>

The `VersionName` and `CIVersionMode` are optional.

  - When specified `VersionName` overrides the branch `Name` as the CI-Build identifier. To be able to generate CI-Build versions that fit into NuGet V2 package name, the `VersionName` (or the branch `Name`) must not exceed 8 characters.
  - `CIVersionMode` can be:
    - `None`: This suppress any CI builds as if the ```<Branch>``` element was not specified.
    - `LastReleaseBased`: This is the default. Semantic versions computed in this mode are greater than the base release but lower than any subsequent release.
    - `ZeroTimed`: The computed semantic version is a 0.0.0 version with a suffix that makes it lower than any actual package (ie. lower than v0.0.0-alpha that is the very first possible CSemVer version).

##Ignoring local modifications to specific files
    
    <?xml version=""1.0"" encoding=""utf-8""?>
    <RepositoryInfo xmlns=""http://csemver.org/schemas/2015"">
      <IgnoreModifiedFiles>
        <Add>SharedKey.snk</Add>
        <Add>src/Project/ReleaseNotes.txt</Add>
      </IgnoreModifiedFiles>
    </RepositoryInfo>

This can be used if for any reason some files should (or can safely) be ignored in terms of local changes: uncommitted changes for these files will be ignored. 

##Debugging

This is a dangerous option since it ignores any locally modified files.

    <?xml version="1.0" encoding="utf-8"?>
    <RepositoryInfo xmlns="http://csemver.org/schemas/2015">
      <Debug IgnoreDirtyWorkingFolder="true"/>
    </RepositoryInfo>


