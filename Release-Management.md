# Release Management
This page describes the learnings from releasing new versions.

## 0.2.0
* create a Release branch and strictly follow [git-flow](http://nvie.com/posts/a-successful-git-branching-model/)
* use the checklist that was created (hopefully)
* be careful with running `make dist` since it creates a new commit and new tag
* the last thing to do is push the tag to github, since you need to update the shasum in the production dockerfile