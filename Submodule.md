## General overview

## Submodule git commands

| Command                                       | Description                                                                                                                       | Example                                                                   |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `git submodule add [repository] [path]`       | Add a new submodule to the current repository.                                                                                    | `git submodule add https://github.com/user/repo.git libs/repo`            |
| `git submodule init`                          | Initialize the submodules recorded in the index.                                                                                  | `git submodule init`                                                      |
| `git submodule update`                        | Fetch the submodule and check out the commit recorded in the superproject.                                                        | `git submodule update`                                                    |
| `git submodule update --init`                 | Initialize and update the submodule in one command.                                                                               | `git submodule update --init`                                             |
| `git submodule update --recursive`            | Update the submodule and any nested submodules it contains.                                                                       | `git submodule update --recursive`                                        |
| `git submodule foreach [command]`             | Execute a shell command in each checked-out submodule.                                                                            | `git submodule foreach git pull`                                          |
| `git submodule status`                        | Show the status of the submodule (commit it points to).                                                                           | `git submodule status`                                                    |
| `git submodule deinit [path]`                 | Unregister the given submodule.                                                                                                   | `git submodule deinit libs/repo`                                          |
| `git submodule sync`                          | Synchronize submodule's remote URL configuration based on the superproject's configuration.                                       | `git submodule sync`                                                      |
| `git submodule absorbgitdirs`                 | If a submodule has a `.git` directory, move the `.git` directory from a submodule to the superproject's `.git/modules` directory. | `git submodule absorbgitdirs`                                             |
| `git clone --recurse-submodules [repository]` | Clone a repository and all its submodules.                                                                                        | `git clone --recurse-submodules https://github.com/user/superproject.git` |
| `git pull --recurse-submodules`               | Pull from the superproject and all its submodules.                                                                                | `git pull --recurse-submodules`                                           |
| `git push --recurse-submodules=check`         | Check if all submodule commits used by the superproject have been pushed.                                                         | `git push --recurse-submodules=check`                                     |
| `git push --recurse-submodules=on-demand`     | Push all changed submodules (that have been pushed).                                                                              | `git push --recurse-submodules=on-demand`                                 |

### Add a submodule

```
git submodule add https://github.com/<user or organization>/<repository>.git
                  - ex. https://github.com/JonahsOrg/submodule-b.git

git add .gitmodules <repository>
                    - ex. submodule-b

git commit -m "added <repository> to core"
              - ex. "added submodule-b to core"

git push
```

### Branch Overview

In the submodule repository, a structured branching model ensures organized development, testing, and deployment of
code. Here's a breakdown of the core branches and their roles:

<!-- prettier-ignore-start -->
| Branch Name | Purpose | Description |
|--------------|---------------|--------------|
| `main`| Production| This branch represents the production-ready state of the submodule. It mirrors what's currently deployed or ready for deployment. All code in this branch should be stable, tested, and reliable. Changes are introduced to this branch through merges from the `staging` branch. Whenever such merges occur, it might trigger rebuilds to ensure the master repository incorporates the latest stable changes.|
| `staging`| Integration| Serving as the primary integration branch, this is where features and fixes from the `development` branch are combined and tested cohesively. Before merging into `staging`, a code review ensures that the integrated features and fixes meet the required standards. The `staging` branch acts as a buffer before changes are moved to the `main` branch, ensuring that only well-tested and integrated code reaches production. If any bugs are discovered, they are addressed in the `bugFix` branch.|
| `development`| Development Integration  | This branch is where all the development efforts converge. Features, represented by branches like `feature1`, `feature2`, and `feature3`, are developed independently. Once a feature is complete, a pull request is marked, signaling that it's ready for code review. After the review, and once any feedback is addressed, the feature is merged into the `development` branch. This ensures that features and fixes are integrated and initial tests are passed before moving to `staging`.|
| Feature Branches (`feature1`, etc.)  | Feature Development & Issue Resolution | Once an issue is opened, a corresponding feature branch is created for isolated development. Immediately after the branch creation, a pull request (PR) is initiated to track the progress and changes. Developers work on the tasks outlined in the issue, and any updates to the branch are reflected in the PR. This allows for continuous feedback, early reviews, and a clear record of changes. Once the feature is fully developed, tested, and reviewed within the submodule, it's marked as ready for review and, upon approval, is merged into the `development` branch.|
| `bugFix`| Bug Fixes| In the event of a bug or issue, this branch is created to address and resolve it. This ensures that bug fixes are handled separately from feature development. After resolving the bug, a code review ensures the quality of the fix. Once reviewed, changes from this branch are merged back into the `development` branch.|
<!-- prettier-ignore-end -->

### Branch graph

```mermaid

gitGraph
  commit
  branch staging
  branch development
  branch bugFix
  branch feature1

  checkout feature1
  commit
  commit
  commit

  checkout development
  merge feature1

  checkout staging
  merge development

  checkout main
  merge staging tag: "trigger a rebuild in the development branch of core"

  branch feature2
  checkout feature2
  commit tag: "introduced bug"
  commit

  checkout development
  merge feature2

  checkout staging
  merge development tag: "found a bug"

  checkout main
  branch feature3
  checkout feature3
  commit
  commit

  checkout bugFix
  merge staging
  commit tag: "fixed the bug"

  checkout development
  merge bugFix tag: "merge bug fix"

  checkout feature3
  commit

  checkout development
  merge feature3

  checkout staging
  merge development

  checkout main
  merge staging tag: "trigger a rebuild in core"

```

## Creating a new feature

### Submodule Branching Workflow

```mermaid
graph TD
A["Idea Generation & Validation"] --> B["Issue Creation"]
B --> C["Dependency Check"]
C --> D["Feature Branch Creation & Open Pull Request for `development`"]
D --> E["Automated Labeling & Feature Development"]
E --> F["Code Review"]
F --> G["Merge to `development` & Integration Testing"]
G --> H["Open Pull Request for `staging` & Code Review"]
H --> I["Merge to `staging` & UAT"]
I --> J["Open Pull Request for `main` & Final Review"]
J --> K["Merge to `main` & Trigger Master Rebuild"]

```

### New feature overview

#### **Idea Generation & Validation**:

- **What**:
  - Ideas for new features, enhancements, or fixes are initially drafted on a project board. These ideas then undergo
    validation involving feasibility checks, market analysis, or user feedback.
- **Why**:
  - **Visualization**: Provides a visual representation of the development pipeline.
  - **Collaboration**: Enables team discussion, prioritization, and refinement.
  - **Feasibility**: Ensures technical implementability.
  - **Value Proposition**: Validates alignment with product and company goals.

---

#### **Issue Creation**:

- **What**:
  - Once the idea is fully fleshed out, including design and other necessary details, it's converted into an issue.
- **Why**:
  - **Documentation**: Issues provide a detailed description of the task, ensuring everyone understands the
    requirements.
  - **Tracking**: Issues can be assigned, labeled, and tracked, ensuring accountability and progress monitoring.

---

#### **Dependency Check**:

- **What**:
  - Before starting development, check if the feature or fix has any dependencies, like third-party libraries or other
    features that need to be developed first.
- **Why**:
  - **Smooth Development**: Ensures that all required tools and features are available before starting the development.
  - **Efficiency**: Reduces the chances of development halts due to missing dependencies.

---

#### **Feature Branch Creation & Pull Request Initiation**:

- **What**:
  - A new branch is created for each issue, ensuring isolated development. Each feature or fix has its own branch. A
    pull request (PR) is opened once a branch is created. Tests run automatically when a PR is made or updated.
- **Why**:
  - **Isolation**: Allows focused development.
  - **Traceability**: Links code changes to tasks.
  - **Stability**: Keeps the main branch deployable.
  - **Parallel Development**: Enables simultaneous feature development.
  - **Early Feedback**: Provides continuous feedback.
  - **Integration**: Ensures smooth code integration.
  - **Quality Assurance**: Verifies no new bugs are introduced.
  - **Immediate Feedback**: Notifies developers of test results.

---

#### **Automated Labeling & Feature Development**:

- **What**:
  - An automated label "ready to code" is added to the issue. Developers then begin coding, periodically reviewing and
    refactoring the codebase. Regular commits are made, ideally every 5-10 minutes or after small logical changes. Code
    is documented and commented, including inline comments and README updates.
- **Why**:
  - **Status Indication**: Provides a visual status update.
  - **Automation**: Streamlines the process.
  - **Implementation**: Transforms ideas into functional software.
  - **Progress**: Advances the development process.
  - **Clarity**: Assists other developers.
  - **Maintainability**: Facilitates future changes and ensures easy future updates.
  - **Code Quality**: Enhances code efficiency.

---

#### **Branch Monitoring & Labeling**:

- **What**:
  - An automated process, such as a GitHub Action or bot, periodically checks the state of all feature branches. If a
    branch is found to be 30 commits (or any other defined threshold) behind its target branch (e.g., main), it's
    automatically labeled as "Stale" or "Needs Rebase".
- **Why**:
  - **Automation**: Streamlines the process of branch management.
  - **Up-to-date Codebase**: Ensures branches are kept current and reduces merge conflicts.
  - **Developer Notification**: Keeps developers informed about the state of their branches, prompting them to take
    necessary actions.

---

#### **Pull Request Updates & Changelog Generation**:

- **What**:
  - Periodically, an automated process compiles all the commits into a summary message and comments on the PR with this
    summary. Tools or scripts, such as standard-version or auto-changelog, automatically update the changelog based on
    commit messages or PR titles. Once the feature or fix is ready for review, the draft status of the PR is removed.
- **Why**:
  - **Automated Summaries**: Provides a concise overview of changes in the PR for reviewers.
  - **Changelog Maintenance**: Ensures that the changelog is consistently updated, providing a clear history of changes.
  - **Clear Communication**: Removing the draft status clearly signals to the team that the PR is ready for review.

---

#### **Merge Conflict Resolution**:

- **What**:
  - If conflicts arise between the PR and the main branch, they are addressed by the developer. This typically entails
    rebasing the feature branch against the main branch and manually resolving any conflicts.
- **Why**:
  - **Code Integrity**: Ensures that the merged code is consistent and free of conflicts.
  - **Maintainability**: By addressing conflicts promptly, the codebase remains clean and easier to manage.

---

#### **Developer Tagging & Code Review**:

- **What**:
  - Developers tag PRs for review when they're ready. PRs are then reviewed by one or more team members before merging.
- **Why**:
  - **Communication**: Notifies code reviewers.
  - **Efficiency**: Streamlines the review process.
  - **Knowledge Sharing**: Familiarizes the team with changes.
  - **Mentoring**: Helps junior developers learn.
  - **Error Detection**: Increases the chance of spotting mistakes.

---

#### **Code Review Feedback & Iteration**:

- **What**:
  - After the PR is reviewed, feedback is provided. Developers then iterate on the code, making necessary changes based
    on the feedback.
- **Why**:
  - **Quality Assurance**: Ensures that the code meets the team's standards.
  - **Collaboration**: Allows for collective ownership and improvement of the code.
  - **Learning**: Provides opportunities for developers to learn from feedback.

---

#### **Testing & Quality Assurance**:

- **What**:
  - Once the PR has been reviewed and is deemed ready, it undergoes a testing phase. This includes unit tests,
    integration tests, and possibly user acceptance testing (UAT).
- **Why**:
  - **Reliability**: Ensures that the code functions as expected.
  - **Bug Detection**: Identifies and rectifies any issues before they reach production.
  - **Stability**: Confirms that the new changes don't adversely affect existing functionality.

---

#### **Merging to Development and Staging**:

- **What**:
  - After successful testing, the feature branch is first merged into the `development` branch. Once all features
    planned for a release cycle are in `development` and tested together, they are merged into the `staging` branch for
    another round of testing.
- **Why**:
  - **Integration**: Allows for features to be tested together, ensuring compatibility.
  - **Staging**: Provides a near-production environment for final testing before release.

---

#### **Final Testing in Staging**:

- **What**:
  - Changes in the `staging` branch undergo a final round of testing to ensure everything is ready for production.
- **Why**:
  - **Prevention**: Reduces the chances of bugs making it to the production environment.
  - **Validation**: Confirms that the application behaves as expected in a production-like environment.

---

#### **Merging to Main & Triggering Master Rebuild**:

- **What**:
  - Once everything is tested and approved in `staging`, changes are merged into the `main` branch. Merging into `main`
    triggers a rebuild in the master repository to incorporate the latest changes from the submodule.
- **Why**:
  - **Deployment**: Prepares the code for production deployment.
  - **Synchronization**: Ensures the master repository is up-to-date with the latest stable changes from all submodules.

## Possible automations

### Creating a new feature

<!-- prettier-ignore-start -->
| Workflow Step | Automation Idea | Description|
|---------------|-----------------|------------|
| Idea Generation & Validation| Automated Project Board Management| Use GitHub Actions to automatically move items on a project board based on labels, status changes, or comments.|
| Issue Creation| Issue Templates| Use issue templates to ensure consistency and completeness when creating new issues.|
| Dependency Check| Dependency Scanning| Use Dependabot or similar tools to automatically check for updates or vulnerabilities in dependencies.|
| Feature Branch Creation & PR Initiation| Automated PR Checks| Automatically run tests and other checks when a PR is opened or updated using GitHub Actions.|
| Automated Labeling & Feature Development| Label Automation| Use GitHub Actions or bots to automatically add labels to issues or PRs based on certain criteria.|
| Branch Monitoring & Labeling| Stale Branch Detection| Use GitHub Actions to detect and label stale branches or those that need rebasing.|
| Pull Request Updates & Changelog Generation| Automated Changelog Updates| Use tools like `standard-version` or `auto-changelog` to automatically update the changelog.|
| Merge Conflict Resolution| Conflict Notification| Use GitHub Actions to notify developers when their PRs have conflicts that need resolution.|
| Developer Tagging & Code Review| Automated Review Requests| Automatically request reviews from team members based on code ownership or other criteria.|
| Code Review Feedback & Iteration| Automated Feedback Collection| Use tools or integrations to gather and present feedback in a structured manner.|
| Testing & Quality Assurance| CI/CD Testing Automation| Use GitHub Actions or other CI/CD tools to automatically run tests on code pushed to `development` or `staging`. |
| Merging to Development and Staging| Automated Merge Flow| Use GitHub Actions to automate the merging process between branches based on certain triggers or conditions. |
| Final Testing in Staging| Automated Deployment to Staging Environment| Automatically deploy changes to a staging environment for testing using CI/CD tools.|
| Merging to Main & Triggering Master Rebuild| Master Rebuild Trigger| Use webhooks or GitHub Actions to notify the master repository to rebuild when changes are merged to `main`. |
<!-- prettier-ignore-end -->
