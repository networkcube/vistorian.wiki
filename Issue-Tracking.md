This section explains how to create and manage bugs and issues, using the git issue tracking system. 

## Creating Issues


Bugs, issues, and features are tracked and managed through git-issues.

If you find a bug or wish a new feature:

1. Check if a similar issues already exist.
2. If it already exists, see if the comments are corresponding to your issue. Comment if necessary.
3. If no issue exists, create a new issue, as described below: 

### Issue naming conventions

Start your issue with in which conceptual part of networkcube it happens. 

* `[core]` for core functionality not related to any visualization
* `[nodelink]` for node-link visualization
* `[matrix]` for matrix visualization
* `[dynamicego]` for dynamic ego network visualization
* `[map]` for map visualization
* `[browser]` for the browser widget
* `[widget]` for issues related to widgets used across visualizations such as the time slider
* `[webgl]` for issues related to webgl
* `[security]` for issues related to web and data security


## Fixing Issues

If you have fixed an issue: 

1. create a pull request: [Coding for Networkcube](Coding for Networkcube)
2. Comment on the issue that is has been fixed with pull-request.
3. Wait for the pull request to be accepted
4. Verify the issue is properly fixed by testing
5. Close the issue.

## Labels

You an assign labels to issues. Please try to stick the following guidelines: 

* `bug`: a feature not working as expected.
* `broken`: a feature not working at all (anymore)
* `must-have feature`: a feature not yet implemented
* `nice-to-have feature`: a feature considered for future implementation (switch to `must-have` or `improvement` if accepted for implementation)
* `improvement`: an (minor) improvement of an implemented and working feature.
* `question`: related to general questions.
