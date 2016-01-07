Thanks to **SimpleGitVersion.Cake**, **SimpleGitVersion** can be used easily in **CodeCake**! It supports both **MSBuild** and **DNX** projects.
For more informations on **CodeCake**, see: [wiki_url_code_cake ]

# Install SimpleGitVersion in CodeCakeBuilder

## MSBuild project
Simply add a reference to `SimpleGitVersion.Core` and `SimpleGitVersion.Cake`

## DNX project
In `project.json`, add a dependency to `SimpleGitVersion.Cake`
# Snippets
Here are some snippets to do classical tasks.

## Get informations on the repository

### MSBuild projects
```C#
var gitInfo = Cake.GetSimpleRepositoryInfo();
```

### DNX projects
```C#
var gitInfo = dnxSolution.RepositoryInfo;
```

## Check if the repository can be published

### MSBuild projects
```C#
string configuration = null;

Task( "Check-Repository" )
    .Does( () =>
    {
        var gitInfo = Cake.GetSimpleRepositoryInfo();
        if( !gitInfo.IsValid ) throw new Exception( "Repository is not ready to be published." );
        configuration = gitInfo.IsValidRelease && gitInfo.PreReleaseName.Length == 0 ? "Release" : "Debug";
    } );
```

### DNX projects
```C#
string configuration = null;

Task( "Check-Repository" )
    .Does( () =>
    {
        var gitInfo = dnxSolution.RepositoryInfo;
        if( !gitInfo.IsValid ) throw new Exception( "Repository is not ready to be published." );     
        configuration = gitInfo.IsValidRelease && gitInfo.PreReleaseName.Length == 0 ? "Release" : "Debug";
    } );
```

## Set the version of a DNX project
For example, it can be executed after the repository check.

```C#
Task( "Set-ProjectVersion" )
    .IsDependentOn( "Check-Repository" )
    .Does( () =>
    {
        if( dnxSolution.UpdateProjectFiles( true ) > 0 )
        {
            Cake.DNURestore( c =>
            {
                c.Quiet = true;
                c.ProjectPaths.UnionWith( dnxSolution.Projects.Select( p => p.ProjectFilePath ) );
            } );
        }
    } );
```

## Push your packages on different feeds according to the version
For example, if the version is a valid release, or a CI build.

```C#
Task( "Push-Packages" )
    .Does( () =>
    {
        if( gitInfo.IsValid )
        {
            if( gitInfo.IsValidRelease )
            {
				PushToReleaseFeed();
            }
            else
            {
                Debug.Assert( gitInfo.IsValidCIBuild );
				PushToCIFeed();
            }
        }
        else
        {
            Cake.Information( "Push-Packages step is skipped since Git repository info is not valid." );
        }
    } );
```