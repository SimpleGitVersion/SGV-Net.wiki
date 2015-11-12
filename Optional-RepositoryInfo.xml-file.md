This xml ([schema](https://github.com/SimpleGitVersion/SGV-Net/blob/master/SimpleGitVersionTask/NuGetAssets/RepositoryInfo.xsd)) file may appear at the root level in the repository.

This file can define options like CI builds or StartingVersionForCSemVer that drives the behavior of *SimpleGitVersion.Core*.

#StartingVersionForCSemVer

This defines the first version that should be considered in the repository:

    <?xml version="1.0" encoding="utf-8"?>
    <RepositoryInfo xmlns="http://csemver.org/schemas/2015">
      <StartingVersionForCSemVer>v0.6.0-rc</StartingVersionForCSemVer>
    </RepositoryInfo>

When this version is specified, any existing commit tag with a version lower than it is simply ignored. This is typically used to start using CSemVer on a repository that did not use it before and therefore has incoherent or invalid tags.

Another possible use is when for any reason one need to boost the actual version: jumping from any current version (lower than a target) to the target, skipping any intermediate version can be done by setting the StartingVersionForCSemVer to the wanted target.  
 
#Branches that support CI-Builds

Specifying which branches should generate CI-Builds assemlies and/or packages is easy:

    <?xml version="1.0" encoding="utf-8"?>
    <RepositoryInfo xmlns="http://csemver.org/schemas/2015">
      <Branches>
        <Branch Name="master" VersionName="explore" CIVersionMode="LastReleaseBased" />
      </Branches>
    </RepositoryInfo>

#Debugging

This is a dangerous option since it ignores any locally modified files.

    <?xml version="1.0" encoding="utf-8"?>
    <RepositoryInfo xmlns="http://csemver.org/schemas/2015">
      <Debug IgnoreDirtyWorkingFolder="true"/>
    </RepositoryInfo>


