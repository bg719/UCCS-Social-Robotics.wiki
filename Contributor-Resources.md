# Source Control
### Resources
* Download [GitHub Desktop](https://desktop.github.com)
* [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

## Contribution Standards
### Branches
* **`main`** : This branch cannot be directly pushed to. The protocol for updating this branch is to merge the branch with your changes into the `develop` branch and then create a Pull Request to merge `develop` into `main`. The Pull Request requires two other contributors to review and accept it before the merge will proceed.
* **`develop`** : This branch cannot be directly pushed to. The protocol for updating this branch is to create a Pull Request to merge the branch with your changes into `develop`. The Pull Request requires one other contributor to review and accept it before the merge will proceed.

### Commits
Commit names should be brief but descriptive and should be prefixed according to their purpose. The structure is: 

```<prefix>: <commit-name>```

For example, adding a Weekly Update report to the project documentation might look like this:

```doc: add Weekly Update report for the week of 10/30```

#### Standard Prefixes
* **chore** : commits related to updating the repository structure or organization, maintenance, etc.
* **clean** : commits which remove content from the repository
* **code(*language*)** : commits which add source code to the repository [Example: `code(python): adding MyScript.py` ]
* **data** : commits which add data to the repository
* **doc** : commits which add documentation to the repository
* **fix** : commits which fix issues in source code
* **revise** : commits which fix or modify existing documentation, data, etc.

*Prefixing makes it much easier to search and filter commits if you need to go back and find one in the future.*

### Best Practices
**Keep it small!**

*Keep your commits and your Pull Requests small and focused. When making changes on your branch, do closely related things together and commit them at the same time. Similarly, keep your Pull Requests as focused as possible. If you want to work on something unrelated, start a new branch for it.*

**Commit/Merge often!**

*In keeping with the above, commit what you're working on to your branch as soon as you are finished making your changes. Once you have met the goal for which you created that branch, create a Pull Request and merge it. Large, eclectic, and cluttered Pull Requests are much more difficult to review and much more difficult to solve merge conflicts for.*

**Pull before you Push!**

*Before you try to merge your branch with another (particularly the `develop` branch) you should merge that branch into yours and resolve any merge conflicts. Once that's done, go ahead and merge your branch into the other.*


# Code