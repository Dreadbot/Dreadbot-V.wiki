###Git Branch Model###

One of the neat things about Git is that it has incredibly fast, efficient, and easy to use branches. This makes it not only easy but encouraged to use them often, for everything from major features to tiny hotfixes. Here's a suggested model (or some variation of it) that is [really](http://nvie.com/posts/a-successful-git-branching-model/), [really](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) [popular](http://blog.endpoint.com/2014/05/git-workflows-that-work.html), and is extremely effective. Here's a slightly simplified version of it:

##Stable branches##
`master` - `master` is the "root" branch, and should be the first branch that you have on Git by default. No-one should ever commit directly to Master - only merges from any hotfix or release branch. Merge commits should be tagged by version or some other identifying feature, such as 'States-with-furby'.

##Unstable branches##
These are branches that are indev, testing, or otherwise not quite ready for release.

#develop#
`develop` is the branch where virtually all development should originate from. Direct commits to `develop` are OK. `develop` should branch off of the initial commit, same as `master`.

#hotfix#
Hotfix branches should branch off of `master`. They are short and simple branches for the exclusive purpose of fixing a bug/series of bugs that popped up in 'master'. A hotfix branch should be named after the bug(s) it aims to fix. Once it is absolutely confirmed that the bug is fixed, the branch is then merged into `develop` and 'master', then immediately deleted as it is no longer needed.

#release#
Release branches should be named after the name of the release, and should branch off of `develop`. They are branches where a feature-freeze is introduced prior to a release - no further features are added. Release branch commits should be entirely focused on bugfixes or last minute holy-crap-this-doesn't-work-without-this changed. Once fully completed, release branches should be merged to `master` and `develop`, then immediately deleted. Release branches can also be merged into develop at any time, if needed.

#feature#
Feature branches should be branches dedicated to implementing a relatively large feature - not something small like changing a control, which could go on `develop`, but something like writing a brand new subsystem. Feature branches should branch off of `develop`. They are not merged back into `develop` until their feature is complete. When they are complete, the branch is merged back into `develop` and immediately deleted as it is no longer needed.

##Do-s and Don't-s##

+ **DO** create branches for things that might disrupt others' work.
+ **DO** keep branches organized and label appropriately - if it isn't needed, delete it immediately!
+ **DO** tag releases
+ **DO** make quick commits whose message describes exactly what is in them.
+ **DON'T** implement new features in release branches
+ **DON'T** keep new feature code on private/local branches (not on GitHub) unless they are short branches that offer no real change (such as a reorganization branch)
+ **DON'T** make commits that introduce a large amount of changes. This makes it more difficult than necessary to go back to previous versions of code.