This page serves as a guide for some aspects of code management, in this way, our repository will be cohesive and homogeneous.

## Commits
We will follow the standard [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). It allows a clear and quick way of writing a commit message. The structure is the following:

```
<type>: <description>

[optional body]

[optional footer(s)]
```
The _type_ keyword can be:
* fix: a commit to patch a bug in the code. 
* feat: a commit that introduces a new feature to the code. 
* test: if we add or fix tests.
* ci: the change affects configuration files and scripts related to continuous integration.
* chore: routine tasks that are not specific to a feature or bug such as adding content to the .gitignore file or installing a dependency.
* docs: when only documentation is modified.

## Branches
Any type of branch must always be linked with an existing issue.
### Feature branch
Any new feature-inducing branches must always be created from _develop_. The naming convention will be the following:
```
feature/<task-issue-number>-<task-name>
```
For example, let's say there needs to be a new branch from issue #9 called "Crud usuarios", then the name should be something like `feature/9-users`.

### Hotfix branch
The other type of branch would be a _hotfix_ branch, created when a bug needs to be fixed. The naming convention will be the following:
```
hotfix/<bug-issue-number>-<bug-name>
```

## Code formatting
To make our code more homogeneous, the VSCode extension Black Formatter comes in handy.

1. Go to VSCode -> Extensions -> Search "Black Formatter"

![image](https://github.com/ISPP-G5/NexONG_Backend/assets/73229219/9e290098-f218-46c8-8713-99f5615f88cf)

2. Go to Settings -> Search "Format"
3. Enable the following options:

![image](https://github.com/ISPP-G5/NexONG_Backend/assets/73229219/36fbe208-2418-4c45-bcb2-70387817d50b)
