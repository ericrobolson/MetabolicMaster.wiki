### Branching
* All work should be done on the **development** branch, except for patches (breaking issues that must be released ASAP)
* Patches should be branched off of **master**
* For each issue, a branch should be made. E.g. for issue #3, the branch will look like: '**dev/3**'. A patch would look like '**patch/3**'.
* When a patch is finished, merge **master** back into **development**

### Pull Requests
* For normal development, pull requests should target **development**
* For patches, pull requests should target **master**

### Commits
* Each commit should start with the ticket #. E.g. for issue #3, the commit would be '#3: Commit 1.'. 

### Releases
* When the **development** branch has reached a stable point, merge back into **master** 

