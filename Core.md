## General overview

### Branch Overview

In the submodule repository, a structured branching model ensures organized development, testing, and deployment of code. Here's a breakdown of the core branches and their roles:

#### `main` (Production Branch)

The `main` branch represents the production-ready state of the submodule. It mirrors what's currently deployed or ready for deployment. All code in this branch should be stable, tested, and reliable. Changes are introduced to this branch through merges from the `staging` branch. Whenever such merges occur, it might trigger rebuilds to ensure the master repository incorporates the latest stable changes.

#### `staging` (Integration Branch)

Serving as the primary integration branch, `staging` is where features and fixes from the `development` branch are combined and tested cohesively. Before merging into `staging`, a code review ensures that the integrated features and fixes meet the required standards. The `staging` branch acts as a buffer before changes are moved to the `main` branch, ensuring that only well-tested and integrated code reaches production. If any bugs are discovered at this stage, they are addressed in the `bugFix` branch before being reintegrated.

#### `development` (Development Integration Branch)

The `development` branch is a dynamic and active branch where all the development efforts converge. Features, represented by branches like `feature1`, `feature2`, and `feature3`, are developed independently. Once a feature is complete, a pull request is marked, signaling that it's ready for code review. After the review, and once any feedback is addressed, the feature is merged into the `development` branch. This ensures that features and fixes are integrated and initial tests are passed before moving to the integration testing phase in `staging`.

#### Feature Branches (`feature1`, `feature2`, `feature3`, etc.)

These branches are dedicated to the development of specific features or enhancements. They allow developers to work on new functionalities without affecting the main or development branches. As developers work on these branches, they can periodically open draft pull requests, allowing for early feedback and reviews. Once a feature is fully developed, tested, and reviewed, it's merged into the `development` branch.

#### `bugFix` (Bug Fixes Branch)

In the event of a bug or issue, the `bugFix` branch is created to address and resolve it. This ensures that bug fixes are handled separately from feature development. After resolving the bug, a code review ensures the quality of the fix. Once reviewed, changes from this branch are merged back into the `development` branch.

### Branch graph

```mermaid
gitGraph
  commit
  branch staging
  branch development
  branch bugFix
  branch submodule1Update

  checkout submodule1Update
  commit
  commit
  commit

  checkout development
  merge submodule1Update

  checkout staging
  merge development

  checkout main
  merge staging tag: "trigger a rebuild"

  branch submodule2Update
  checkout submodule2Update
  commit tag: "introduced bug"
  commit

  checkout development
  merge submodule2Update

  checkout staging
  merge development tag: "found a bug"

  checkout main
  branch submodule3Update
  checkout submodule3Update
  commit
  commit

  checkout bugFix
  merge staging
  commit tag: "fixed the bug"

  checkout development
  merge bugFix tag: "merge bug fix"

  checkout submodule3Update
  commit

  checkout development
  merge submodule3Update

  checkout staging
  merge development

  checkout main
  merge staging tag: "trigger a rebuild"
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
