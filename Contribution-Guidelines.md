*Author: [ancient-sentinel](https://github.com/ancient-sentinel)* - *Last Updated 11/17/2020*

# Source Control
### Resources
* Download [GitHub Desktop](https://desktop.github.com)
* [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

## Contribution Standards

* One head branch per Issue
* Require 2 reviewers for successful Pull Request to `main` branch
* Require 1 reviewer for successful Pull Request to `develop` branch
* Prefixes on all branch and Pull Request title descriptions
* Summary of changes for larger commits that are not all covered by the selected prefix
* Requests for review completion on a Pull Request must be fulfilled within 48 hours of the request

### Protected Branches
* **`main`** : This branch cannot be directly pushed to. The protocol for updating this branch is to merge the branch with your changes into the `develop` branch and then create a Pull Request to merge `develop` into `main`. The Pull Request requires two other contributors to review and accept it before the merge will proceed.
* **`develop`** : This branch cannot be directly pushed to. The protocol for updating this branch is to create a Pull Request to merge the branch with your changes into `develop`. The Pull Request requires one other contributor to review and accept it before the merge will proceed.


### Commits
Commit names should be brief but descriptive and should be prefixed according to their purpose. The structure is: 

```<prefix>: <commit-name>```

For example, adding a Weekly Update report to the project documentation might look like this:

```doc: add Weekly Update report for the week of 10/30```

#### Standard Prefixes
* **bug** : pull requests or commits which fix a bug in source code
* **chore** : commits related to updating the repository structure or organization, maintenance, etc.
* **clean** : commits which remove content from the repository
* **code(*language-abbreviation*)** : commits which add source code to the repository 
    > Example: `code(py): adding MyScript.py`
* **data** : commits which add data to the repository
* **doc** : commits which add documentation to the repository
* **feat** : pull requests which add a new source code feature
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

&nbsp;

# Code

### Resources
* [PEP 8 - Python Style Guide](https://www.python.org/dev/peps/pep-0008/)

## Coding Standards

### Python

* In all cases not covered below, subscribe to [Python style standards](https://www.python.org/dev/peps/pep-0008/).
* Use 4 spaces instead of a tab. 
* Commenting:
    - One comment per-function call or block of code in doc-string format.
    - Descriptions for all functions and function parameters.
    - Provide references/links to documentation when available.
* Whenever possible, if a custom utility is built, a Command Line or GUI interface should be provided. 

&nbsp;

# Documentation

### Resources
* [Documentation Directory](https://github.com/ancient-sentinel/UCCS-Social-Robotics/tree/main/docs)

## Documentation Standards

### For Code:

* Must include a Wiki page or markdown file in the `UCCS-Social-Robtics/docs` directory for each module. 
* Include author(s) GitHub username(s) and the date at the top of documentation files and Wiki pages. 

### For Logistics and Procedural Documents:

* Maintain records and receipts for all budget items. 
* Provide documentation for every significant/meaningful project decision made. 
* All logistics documents (including redacted receipts) must have a copy in the repository. 
