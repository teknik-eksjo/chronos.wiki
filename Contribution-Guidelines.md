## Project setup
1. **Fork** the repository
2. **Clone** the repository to your local environment

For full reference, view `DEVELOPMENT.rst` instructions in project root

---

## Before you start coding
1. **Find an issue** you want to work on (or create a new one if it doesn't yet exist) and **assign yourself** to it to tell the rest of the team what your next goal and allow others to pick their own issues easier. [This guide describes how to assign users to issues](https://guides.github.com/features/issues/#filtering)
2. **Create a new branch** where you **only work on the specific issue.** A good name describes **what the branch will improve**, has a narrow, specific name to not **"lock"** a too large chunk of the app and uses **the prefixes** `fix/xx-xx` for *bugfixes/enhancements* and `feature/yy-yy` for *new features.* For example `fix/email-login-tokens` would be a branch to fix something with the login-tokens

#### Example Branch Names:
|        Bad         |                    Good                   |
|:------------------:|:-----------------------------------------:|
| `admin-feature`    | `feature/admin-dashboard-chart-component` |
| `remove-UI-bugzzz` |         `fix/users-list-col-width`        |


---

## When you've made progress on your solution
1. Write & run tests
2. Run the linter

---
## When you are working on a solution
If you are working on a feature or fix, and want to get latest changes from the develop branch:

1. `git checkout develop`
2. `git pull upstream develop`
3. `git checkout x/y`(eg. feature/xx-xx)
4. `git rebase develop`

[To use rebase is an recommended practice, instead of merging from develop to your current branch.](https://www.atlassian.com/git/tutorials/merging-vs-rebasing/the-golden-rule-of-rebasing)

**Notice**: To use rebase if same files are changed on your current branch and the develop branch is not recommended. This may break things. 

---

## When you're done
1. **Push** your branch **to origin** (your fork on GitHub)
2. **Open a pull-request** where you set `your-github-fork/fix/xx-yy-zz` as base **(to merge from)** and `teknik-eksjo/chronos/develop` as target **(to merge into)**
3. Before your changes can be merged, someone else will review them and automatic tests will run
4. If required, **discuss** the PR, **re-iterate** and **improve** your changes until they get merged