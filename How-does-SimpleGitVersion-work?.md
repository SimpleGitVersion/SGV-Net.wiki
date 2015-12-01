##Git Basics
CSemVer (http://csemver.org) can be applied to Git repository: this is the goal of the SimpleGitVersion project.
To understand it, try to forget the Git branches and consider the basics of Git:
  - A commit point has a ‘content’: its ‘File tree’ is our ‘base of code’.
  - A commit can have tags: in our case, when a commit is tagged with ‘v4.5.0-rc.2’ this means that the ‘File tree’ of this commit contains and defines everything we need to build this exact version of our product/artefact.
  - Tags are unique across the repository: there can be only one commit tagged with ‘v4.5.0-rc.2’.
  - More than one commits can contain identical File trees and this is easy to detect: these File trees share the same SHA1 that we call ContentSHA.
  - A commit point is either:
    - An orphan (the initial commit in ‘master’ commit for instance)
    - Based on a commit: it carries the differences between itself and its Parent.
    - Based on 2 (or more) commits: it merges its 2 (or more) Parents’ File tree into one File tree.
  - There can not be cycles in the graph. This is a classic DAG.

This is our playground for Git, no more no less. You may wonder where the branches are in this picture. We don’t use branches. Of course, branches help, they are important to organize the repository (and the work), but we consider them to live at a higher level of organization. **We are claiming that proper versioning can, and should, be achieved by considering only the commits and the topology of the repository.**

##The algorithm
SimpleGitVersion can compute two sets of versions for any commit `C` in the repository.
The first step is to compute the Base Versions (`Bv`) of `C`:

  - Considering `P(C)`, all the parent commits of `C`.
  - Computes the Base Versions `Bv` of `C` based on:
    - `Tc` = The greatest Version Tag that appears in `P(C)`.
    - `Mc` = The greatest Version Tag or Content Tag that appears in `P(C)`.
    - `0v` = The special no-version Tag (its successors are the Very First Possible Versions).
    - Base Versions are: `Bv` = {`Tc`, `Mc`}, {`Tc`}, {`Mc`} or {`0v`} (when there is no `Tc` nor `Mc`).

Based on these (at most) two versions for `C`, the PossibleVersions and PossibleVersionsStrict are computed.  

### PossibleVersions (the `AllSuccessors` mode)

This set is the union of the direct successors of the commit point's Base Versions from which any version greater or equal to any existing version in the repository is excluded.

### PossibleVersionsStrict (the `Restricted` mode)

This set is a subset of the `PossibleVersion`: any version that has an existing successor in the repository and is not a patch is excluded.


