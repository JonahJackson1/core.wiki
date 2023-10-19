## General overview

### Branch Overview

In the core repository, a structured branching model ensures organized development, testing, and deployment of code.
Here's a breakdown of the core branches and their roles:

<!-- prettier-ignore-start -->
| Branch Name | Purpose | Description |
|--------------|---------------|--------------|
| `main` or `production` | Production| This is the stable branch that mirrors what's currently in production. All code in this branch should be deployable at any time. Changes are introduced to this branch through merges from the `staging` branch. Whenever such merges occur, it might trigger rebuilds to ensure the master repository incorporates the latest stable changes.|
| `staging`| Integration| Serving as the primary integration branch, this is where features and fixes from the `development` branch are combined and tested cohesively. Before merging into `staging`, a code review ensures that the integrated features and fixes meet the required standards. The `staging` branch acts as a buffer before changes are moved to the `main` or `production` branch, ensuring that only well-tested and integrated code reaches production. |
| `development`| Development Integration  | This is a dynamic and active branch where all the development efforts converge. Features and bug fixes are merged into this branch before they are tested in `staging`. Once a feature or fix is complete, a pull request is marked, signaling that it's ready for code review. After the review, and once any feedback is addressed, the changes are merged into the `development` branch.|
| `hotfix/*`| Quick Fixes| For urgent fixes that need to be applied directly to the production code. These branches allow for rapid fixes to critical issues in the production environment. Once the fix is complete and tested, it's merged into the `main` or `production` branch and subsequently into other relevant branches to ensure consistency.|
| `release/*`| Pre-release| When preparing a new production release, this branch is used. It allows for final testing and any meta-level changes needed for a release, such as updating documentation, version numbers, etc. Once the release is deemed stable, it's merged into the `main` or `production` branch and then back into the `development` and `staging` branches to ensure all branches have the latest changes.|
<!-- prettier-ignore-end -->

### Branch graph

```mermaid

gitGraph
    branch buyer-app-repo
    branch flipper-app-repo
    branch admin-app-repo

    checkout main
    commit tag: "initializing repo"
    branch release
    branch staging
    branch development

    checkout buyer-app-repo
    commit tag: "initial commit to main branch" id: "buyer-init"

    checkout development
    merge buyer-app-repo tag:"rebuild"

    checkout flipper-app-repo
    commit tag: "commit"
    checkout development
    merge flipper-app-repo tag:"rebuild"

    checkout admin-app-repo
    commit tag: "commit"
    checkout development
    merge admin-app-repo tag:"rebuild"

    checkout staging
    merge development tag: "testing before release"

    checkout main
    merge staging tag: "ready for release"

    checkout release
    merge main tag: "release v3.0.0"


    checkout buyer-app-repo
    commit tag: "new feature ready for release"

    checkout development
    merge buyer-app-repo tag: "rebuild"

    checkout staging
    merge development tag: "testing before release"

    checkout main
    merge staging tag: "ready for release"

    checkout release
    merge main tag: "release v3.0.1"
```

### Core Repository Workflow

#### 1. **Initialization**:

- The core repository is initialized either manually or through a trigger.
- Main branches (`main`, `staging`, and `development`) are created.
- Branch protection rules are set up for the main branches to ensure code quality and prevent direct pushes.
- Access controls and permissions are configured to define roles and responsibilities within the repository.

#### 2. **Project Board Creation**:

- A project board is set up within the core repository.
- Columns are defined to represent the development lifecycle:
  - Ideas
  - Bugs
  - Feature Development
  - In Testing
  - Review
  - Ready for Staging
  - Ready for Production
  - Completed
  - Backlog

#### 3. **Branch Management**:

- **Feature Branches**: Created based on project cards from the "Ideas" column.
- **Hotfix/Bugfix Branches**: Created based on critical bugs or issues, especially from the "Bugs" column.
- **Submodule Integration** (Optional): Repositories based on app/feature branches can be integrated as submodules in
  the core repository.
- **Staleness Check**: After every `X` commits to the `main` branch, all other branches are checked. If they are more
  than `X` commits behind `main`, they are labeled as "Stale" or "Needs Rebase".

#### 4. **Issues & Pull Requests (PRs)**:

- Templates for issues and PRs are created to standardize submissions.
- Automated labeling is set up for issues and PRs based on predefined criteria.
- PRs are created for every new branch (excluding `main`, `staging`, and `development`).
- PRs undergo a review process:
  - Code is reviewed by designated code reviewers.
  - Feedback is provided and necessary changes are made.
  - Changelogs are automatically generated to document changes.
  - CI/CD pipelines run automated tests on PR updates.
  - Notifications are sent out for PR reviews, stale branches, and merge conflicts.
- Merging a PR into `development` triggers a PR for `staging`
- Merging into `staging` triggers a PR for `main`.

#### 5. **Testing & Deployment**:

- Code in the "In Testing" column undergoes rigorous testing.
- Any bugs or issues found are documented and moved to the "Bugs" column for resolution.
- Once all tests are passed, the code (or feature) is ready for deployment.
- The project card is moved to the "Ready for Production" column and, post-deployment, to the "Completed" column.

#### 6. **Backup & Monitoring**:

- Backup solutions are configured for the core repository to ensure data safety and recovery.
- Tools are integrated for code quality checks, performance monitoring, and other metrics.

#### 7. **Documentation**:

- The workflow, branching strategy, and other processes are documented to provide clarity and guidance to the team.

#### Workflow Graph

```mermaid
graph TD

A[Initialization]
    A1[Create core repository]
    A2[Create main branches]
    A3[Set branch protection rules]
    A4[Configure access controls]

B[Project Board Creation]
    B1[Set up project board]
    B2[Define columns]
    B3[Issue Drafting / Creation]

    C1a[Create Feature Branches]
    C1b[Create Hotfix/Bugfix Branches]
    C2[Optional: Integrate Submodules]
    C3[Staleness Checks]

D[Issues & PRs]
    D1[Create templates]
    D2[Automated labeling]

    D3[Create PRs]
    D4[Review process]
    D5[PR triggers]
    Commit[Commits]
    Test[Code testing]


E[Testing & Deployment]
    E1[Code testing]
    E2[Document bugs]
    E3[Deployment readiness]
    E4[Move to Completed]

F[Backup & Monitoring]
    F1[Configure backups]
    F2[Integrate monitoring tools]



A --> A1
A1 --> A2
A2 --> A3
A3 --> A4

A --> B
B --> B1
B1 --> B2
B2 --> B3
B3 --> D2


D2 --> C1a
D2 --> C1b
C1a --> C2
C1b --> D3
C2 --> D3
D3 --> C3
C3 --> D4
D4 --> D5

D3 --> Commit --> Test --> D4

A --> D
D --> D1


A --> E
E --> E1
E1 --> E2
E2 --> E3
E3 --> E4

A --> F
F --> F1
F1 --> F2


```

## Possible automations

### Managing submodule updates

<!-- prettier-ignore-start -->

| Workflow Step | Automation Idea | Description|
|---------------|-----------------|------------|
| Submodule Update Detection | Automated Submodule Check | Use GitHub Actions or similar tools to periodically check if submodules have updates. |
| Submodule Update Branch Creation | Automated Branch Creation | When a submodule update is detected, automatically create a branch dedicated to this update. |
| Testing Submodule Updates | CI/CD Testing Automation | Use GitHub Actions or other CI/CD tools to automatically run tests on the master repository when a submodule is updated. |
| Reviewing Submodule Updates | Automated Review Requests | Automatically request reviews from team members when a submodule update branch is ready for review. |
| Merging Submodule Updates | Automated Merge Flow | Use GitHub Actions to automate the merging process of submodule updates into development, staging, and main branches. |
| Rebuilding After Submodule Update | Master Rebuild Trigger | Use webhooks or GitHub Actions to trigger a rebuild of the master repository when a submodule update is merged into the main branch. |

### General repository management

| Workflow Step | Automation Idea | Description|
|---------------|-----------------|------------|
| Issue Creation | Issue Templates | Use issue templates to ensure consistency and completeness when creating new issues for the master repository. |
| Dependency Check | Dependency Scanning | Use Dependabot or similar tools to automatically check for updates or vulnerabilities in dependencies of the master repository. |
| Branch Monitoring & Labeling | Stale Branch Detection | Use GitHub Actions to detect and label stale branches or those that need rebasing in the master repository. |
| Pull Request Updates | Automated Changelog Updates | Use tools like `standard-version` or `auto-changelog` to automatically update the changelog of the master repository. |
| Merge Conflict Resolution | Conflict Notification | Use GitHub Actions to notify developers when their PRs in the master repository have conflicts that need resolution. |
| Code Review | Automated Review Requests | Automatically request reviews from team members based on code ownership or other criteria for the master repository. |
| Testing & Quality Assurance | CI/CD Testing Automation | Use GitHub Actions or other CI/CD tools to automatically run tests on code pushed to development or staging branches of the master repository. |
| Deployment | Automated Deployment | Use CI/CD tools to automatically deploy changes from the main branch of the master repository to the production environment. |

<!-- prettier-ignore-end -->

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
