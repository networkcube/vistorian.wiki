This page is a documentation of strategies for developers contributing to networkcube.

## Branches

This repo contains three types of branches: 

* `master`-branch: this is the public version running fine. Don't push changes to this branch ever. 
* `dev`-branch: this branch contains the current working state for the next version. All changes must be integrate here. We push them to `master`, once they are fully tested and verified.
* all other branches are considered feature-branches. If you want to do changes to the code, create your own feature branches and follow the instructions below.

## Feature branches

In your own feature-branches

* you are free to do what ever you want, (almost) no-one will care.
* you **do not have** to push them to this repo
* you can create a single branch `your-name` if you prefer this.
* but please delete them whenever you don't need them anymore, i.e. when your changes are successfully merged into `dev`.

## Making Changes

For every change that you do:

### 1. Create new branch
Be sure you are in `dev` and branch the `dev` branch, e.g. my-new-feature. 
    
    $ git checkout dev
    $ git -b checkout my-new-feature`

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
