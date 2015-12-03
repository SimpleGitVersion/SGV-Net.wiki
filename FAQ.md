### Why does [CSemVer](https://csemver.org) define `ZeroBased` for CI-Builds and SimpleGitVersion uses `ZeroTimed` term?

Good catch! The ZeroBased simply specifies that the 0.0.0 version must be used (with the prerelease --ci-[CIBuildName] ) but does not state how the prerelease part should be computed.

For its **semantic version (NuGet V3)**, SimpleGitVersion uses the commit's time down to the hundredth of a second: 

> 0.0.0--ci-develop.2015-03-14T19-06-24-42+v4.3.0-beta

As you can see the base tag is added as the version build metadata.

**To support NuGet V2**, things get a little bit more complicated because of the 20 characters limit.
SimpleGitVersion uses the number of seconds between the commit's time and the 1<sup>st</sup> of january 2015,
and this number of seconds is expressed in base 62 padded on 7 chars: 1000 years fit into 7 chars (the code is [here](https://github.com/SimpleGitVersion/SGV-Net/blob/e04201298cca140946aa822e70222e2ab12e055c/SimpleGitVersion.Core/RepositoryInfo/CIReleaseInfo.cs#L63)).

The `--ci` trick is not possible with NuGet V2. The trick is to use an uppercase 'C' character ('C' < 'a' when compared lexically in ASCII sort order) and the base version is not appended as build metadata...

> 0.0.0-Cdevelop-yI6aT



