# Branch name
To allow CircleCI to run particular CI workflows use the following branch naming convention

```[component name]/issue-[issue number]/[number incremented for each branch for the same issue]```

**Example:**

```organization-ui/issue-7/1```

# Commit message
Refer to the issue number as "#issue number", e.g. #7, in the commit message to allow GitHub to link the branch to the issue. You can also use keywords in the commit message to automatically close the issue as described [here](https://help.github.com/en/articles/closing-issues-using-keywords).