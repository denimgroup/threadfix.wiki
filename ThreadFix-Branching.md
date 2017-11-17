[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

# ThreadFix Branching

There are two main branches in the ThreadFix repository: stable and dev. Stable contains the code from the last major release, and dev contains code for the next major release. When we publish minor stable or dev releases, we push a tag to the commit used to generate the release. When we release major releases, stable will move to dev and dev will keep moving forward with the next set of updates. 

During development, we use two-week sprints. Each interim release will receive an additional week of QA and bugfixes after the two weeks of development. During this time, the code for that release will be in the stabilization branch. Utilizing a separate branch allows us to develop code for the next iteration (in dev) concurrently with bugfixes for the previous iteration (in stabilization.)

Each feature should also have a corresponding branch, so there will be other branches in the repository. These other branches generally should not be checked out for outside development purposes unless you are working directly with a Denim Group employee.