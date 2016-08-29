This page is a documentation of strategies for developers contributing to networkcube.

## Branches

This repo contains three types of branches: 

* `master`-branch: this is the public version running fine. Don't push changes to this branch ever. 
* `dev`-branch: this branch contains the current working state for the next version. All changes must be integrate here. We push them to `master`, once they are fully tested and verified.
* all other branches are considered feature-branches. If you want to do changes to the code, create your own feature branches and follow the instructions below.


## Making Changes

For every change that you do:
### 1. Create new branch
Branch the `dev` branch, e.g. my-new-feature. 

`$ git -b checkout my-new-feature`

### 2. Make changes
Work your changes while in `my-new-feature`.

### 3. Test
When you're done, please verify that your feature is working correctly. 

### 4. Commit changes
Commit and push (if you want)  your changes to the `my-new-feature` branch.

`$ git commit -m 'my-feature working' -a`

### 5. Merge branch
Merge `my-new-feature` into the `dev` (not the `master` branch).

     $ git checkout dev // switch back to dev;
     $ git merge my-new-feature

### 6. Commit and push
Commit changes and push to the repo.

     $ git commit -m 'new-feature integrated' -a
     $ git push
