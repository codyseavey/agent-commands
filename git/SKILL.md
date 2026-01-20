---
name: prepare-commit
description: Get the repository ready for a commit by staging changes, updating documentation, ensuring configuration files are correct, and running tests and linting tools.
---

We need to get the repo for a commit. Please go through these steps:
* Review all of the changes made since the last commit.
* Rebase or merge the latest changes from the main branch to ensure there are no conflicts.
* Stage all necessary changes. Do note stage any files that should not be committed. This includes but is not limited to:
  * Temporary files
  * Build artifacts
  * Sensitive information
  * Dependencies that can be restored via package managers.
  * One-off scripts or files that are not part of the main codebase.
  * Debugging or logging files.
* Make sure .gitignore is up to date
* Update the CLAUDE.md file.
* Update the README.md file
* Ensure that the tests all pass
* Run all the available lint tools
* Ensure CI/CD integration has all necessary changes.
  * Ensure that the pipeline includes setting up any dependencies
  * Adding any linting or testing steps
  * Updating deployment configurations if necessary
  * Ensure that any environment variables or secrets required for the CI/CD process are properly configured.

Summarize the changes made during this process and provide me with a concise commit message that accurately reflects the changes staged for commit.
