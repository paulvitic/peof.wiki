# Branching and commit messages

## Branch name
To allow CircleCI to run particular CI workflows name your branch in the following convention

[component name]/[issue number]/[number incremented for each branch for the issue]

e.g. organization-ui/issue-7/1  

## Commit message
Refer to the issue number as "#issue number", e.g. #7, in the commit message to allow GitHub to link the branch to the issue. You can also use keywords in the commit message to automatically close the issue as described [here](https://help.github.com/en/articles/closing-issues-using-keywords).