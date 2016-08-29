This page is a documentation of strategies and techniques for developers who want to contribute to networkcube. Please read this page carefully before starting to make any changes. In doubt, contact benj.bach@gmail.com

## Issues

If you fix a bug or implement a feature, please close the corresponding issue in the issue tracker. For how to create and mange issues, please see here: [Issue tracking](Issue Tracking)

## Branches

This repo contains three types of branches: 

* `master`-branch: this is the public version running fine. Don't push changes to this branch ever. 
* `dev`-branch: this branch contains the current working state for the next version. All changes must be integrate here. We push them to `master`, once they are fully tested and verified.
* all other branches are considered feature-branches. If you want to do changes to the code, create your own feature branches and follow the instructions below.

## Feature branches

In your own feature-branches

* you are free to do what ever you want, (almost) no-one will care.
* you **do not have** to push them to this repo, unless you prepare the final pull requests.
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
Commit and push your changes to the `my-new-feature` branch.

`$ git commit -m 'my-feature working' -a`

### 5. Create pull request

We advise you not to merge your changed explicitly into the `dev`, unless you really know what you do (i.e. fixing very small issues). 
In all other cases, please create **pull requests**:

1. Push your local branch into the repo: `$ git pull`.
2. On GitHub, navigate to the main page of the repository.
3. In the "Branch" menu, choose the branch that contains your commits.
4. To the right of the Branch menu, click New pull request.
5. Use the base-branch dropdown menu to select the `dev` branch, 
6. Use the compare branch drop-down menu to choose the topic branch you made your changes in.
7. Type a title and description for your pull request.
8. Click Create pull request.

We will see your changes and will be able to authorize the changes, or request changes/tests as we see that your changes may conflict with other parts of the code.

More on pull requests: [https://help.github.com/articles/creating-a-pull-request`](https://help.github.com/articles/creating-a-pull-request/)

### 6. Once your pull-request has been accepted, please update this wiki with the new features.

