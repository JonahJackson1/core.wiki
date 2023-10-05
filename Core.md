## General overview

### Branch Overview

In the submodule repository, a structured branching model ensures organized development, testing, and deployment of code. Here's a breakdown of the core branches and their roles:

#### `main` or `production` (Production Branch)

The `main` or `production` branch represents the stable state that mirrors what's currently in production. All code in this branch should be deployable at any time. Changes are introduced to this branch through merges from the `staging` branch. Whenever such merges occur, it might trigger rebuilds to ensure the master repository incorporates the latest stable changes.

#### `staging` (Integration Branch)

Serving as the primary integration branch, `staging` is where features and fixes from the `development` branch are combined and tested cohesively. Before merging into `staging`, a code review ensures that the integrated features and fixes meet the required standards. The `staging` branch acts as a buffer before changes are moved to the `main` or `production` branch, ensuring that only well-tested and integrated code reaches production.

#### `development` (Development Integration Branch)

The `development` branch is a dynamic and active branch where all the development efforts converge. Features and bug fixes are merged into this branch before they are tested in `staging`. Once a feature or fix is complete, a pull request is marked, signaling that it's ready for code review. After the review, and once any feedback is addressed, the changes are merged into the `development` branch, ensuring they are integrated and initial tests are passed before moving to the integration testing phase in `staging`.

#### `hotfix/*` (Quick Fixes Branch)

For urgent fixes that need to be applied directly to the production code. These branches allow for rapid fixes to critical issues in the production environment. Once the fix is complete and tested, it's merged into the `main` or `production` branch and subsequently into other relevant branches to ensure consistency.

#### `release/*` (Pre-release Branch)

When preparing a new production release, the `release/*` branch is used. This branch allows for final testing and any meta-level changes needed for a release, such as updating documentation, version numbers, etc. Once the release is deemed stable, it's merged into the `main` or `production` branch and then back into the `development` and `staging` branches to ensure all branches have the latest changes.

### Branch table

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
  commit
  branch release
  branch staging
  branch development
  branch hotfix
  branch submodule-a

  checkout submodule-a
  commit
  commit
  commit

  checkout development
  merge submodule-a

  checkout staging
  merge development

  checkout release
  merge staging
  commit tag: "preparing for release"

  checkout main
  merge release tag: "trigger a rebuild"

  branch submodule-b
  checkout submodule-b
  commit tag: "introduced bug"
  commit

  checkout development
  merge submodule-b

  checkout staging
  merge development tag: "found a bug"

  checkout main
  branch submodule-c
  checkout submodule-c
  commit
  commit

  checkout hotfix
  merge staging
  commit tag: "fixed the bug"

  checkout development
  merge hotfix tag: "merge bug fix"

  checkout submodule-c
  commit

  checkout development
  merge submodule-c

  checkout staging
  merge development

  checkout release
  merge staging
  commit tag: "preparing for release"

  checkout main
  merge release tag: "trigger a rebuild"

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
