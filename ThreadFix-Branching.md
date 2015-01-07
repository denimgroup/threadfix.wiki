# ThreadFix Branching

There are two main branches in the ThreadFix repository: stable and dev. Stable contains the code from the last major release, and dev contains code for the next major release. When we publish minor stable or dev releases, we push a tag to the commit used to generate the release. When we release major releases, stable will move to dev and dev will keep moving forward with the next set of updates.

Each feature should also have a corresponding branch, so there will be other branches in the repository. These other branches generally should not be checked out for outside development purposes unless you are working directly with a Denim Group employee.