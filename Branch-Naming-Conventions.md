# Branch Naming Conventions
## Basic Rules

1. Lowercase and Hyphen-separated\
Stick to lowercase for branch names and use hyphens to separate words. For instance, `feature/new-login` or `bugfix/header-styling`.
2. Alphanumeric Characters\
Use only alphanumeric characters (a-z, 0–9) and hyphens. Avoid punctuation, spaces, underscores, or any non-alphanumeric character.
3. No Continuous Hyphens\
Do not use continuous hyphens. `feature--new-login` can be confusing and hard to read.
4. No Trailing Hyphens\
Do not end your branch name with a hyphen. For example, `feature-new-login-` is not a good practice.
5. Descriptive\
The name should be descriptive and concise, ideally reflecting the work done on the branch.

## Branch Prefixes
Using prefixes in branch names helps to quickly identify the purpose of the branches. Here are some common types of branches with their corresponding prefixes:
- **Feature Branches:** These branches are used for developing new features. Use the prefix `feature/`. For instance, `feature/login-system`.
- **Fix Branches:** These branches are used to fix bugs in the code. Use the prefix `fix/`. For example, `fix/header-styling`.
- **Chore Branches:** These branches are used for maintenance tasks that are not features or bug fixes.  
  Examples include updating dependencies, refactoring code, improving build scripts, or updating documentation (e.g., the `README.md` file).  
  Use the prefix `chore/`.  
  For instance, `chore/update-dependencies` or `chore/readme-fixes`.


## Further Reading
- [Naming conventions for Git Branches — a Cheatsheet](https://medium.com/@abhay.pixolo/naming-conventions-for-git-branches-a-cheatsheet-8549feca2534)