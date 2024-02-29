# Workflow

The Git branching-model chosen is [Trunk Base Development](https://trunkbaseddevelopment.com/). There is a `main` branch that will be the base of the development.

- When we want to make a fix or add a feature we will create a new branch (`feature/xxx`, `hotfix/xxx`...). Once this branch is ready we will create a Pull Request.
- The Pull request will run a linter, there is not more than one member in the team, so it is cannot possible request a review.
- This branch, `main`, will be continuosly deployed on the DEV environment.
- The portal will be automatically deployed to PROD every Saturday at 2PM (Spain Time Zone), with the last version on `main`.

# Commits and Pull Request (PR) format

For the commits and PR formating we are using [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/).
Format: `<type>(<scope>): <subject>`
`<scope>` is optional
Example:
`feat(banner): adding circles`
Common types for **conventional commits** are:
- **feat**: new feature for the user, not a new feature for build script.
- **fix**: bug fix for the user, not a fix to a build script.
- **docs**: changes to the documentation.
- **style**: formatting, missing semi colons, etc.
- **refactor**: refactoring production code.
- **test**: adding missing tests, refactoring tests.
- **build**: changes dependencies, tweaking build process.
- **ci**: changes github actions.

# Branches format:

For the branches formatting we are using `<type>/<JIRA-ID>-<subject>`
`<JIRA-ID>` can be removed in the cases where the branches do not match exactly a task.
Example:
`feature/OMEGA-create-home-page`
Common types for **branches** are: `feature`, `hotfix`, `refactor`, `splike`...