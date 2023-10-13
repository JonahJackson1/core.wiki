## Branching Strategy for Core Repository

### 1. **Main (or `master` or `production`) Branch**

- **Purpose**:
  - Represents the production-ready state of the core repository.
- **Lifespan**:
  - Continuous.
- **Usage**:
  - Only stable, tested code should be merged into this branch. It reflects the codebase that's currently deployed or
    ready for deployment.
- **Releases/Tags**:
  - When significant milestones are reached or after a set period, a release is created from the main branch.
  - Each release is tagged with a version number (e.g., `v1.2.3`), providing clear checkpoints in the project's history.

### 2. **Staging (or `test` or `QA`) Branch**

- **Purpose**:
  - For pre-production testing. Acts as the last line of defense before changes are merged into the main branch.
- **Lifespan**:
  - Continuous.
- **Usage**:
  - After integrating changes from the development branch, the code is merged into the staging branch for rigorous
    testing in an environment that mirrors production.

### 3. **Development (or `dev`) Branch**

- **Purpose**:
  - Serves as an integration branch for changes related to submodule management, updates, or any other enhancements to
    the core repository.
- **Lifespan**:
  - Continuous.
- **Usage**:
  - Regular merges from feature or fix branches ensure early integration testing. Periodically, the development branch
    is merged into the staging branch for further testing.

### 4. **Hotfix Branches**

- **Purpose**:
  - For urgent fixes that need to be applied directly to the production code.
- **Naming**:
  - Typically prefixed with `hotfix/`, e.g., `hotfix/critical-submodule-issue`.
- **Lifespan**:
  - Short-lived. Merged back into both the main and development branches and then deleted.
- **Usage**:
  - Ensures critical issues are addressed without waiting for the regular feature development and release cycle.
- **Releases/Tags**:
  - After a hotfix is merged into the main branch, a new release is created to document the fix.
  - This release is tagged with an incremented version number (e.g., from `v1.2.3` to `v1.2.4`).

## Recommendation

Given that the core repository is crucial for managing submodules, it's essential to maintain a clear and structured
branching strategy. Incorporating releases and tags provides checkpoints in the project's lifecycle, allowing for better
tracking, documentation, and potential rollback scenarios.

## Feature Branch Development within Submodules

### 1. **Feature Branches**

- **Purpose**:
  - Created for each new feature, enhancement, or non-critical bugfix.
- **Naming**:
  - Typically named after the feature or issue they address, e.g., `feature/user-authentication` or
    `fix/header-styling`.
- **Lifespan**:
  - Short-lived; merged and deleted once the feature is complete and reviewed.

### 2. **Development (or `dev`) Branch**

- **Purpose**:
  - Serves as an integration branch for feature branches.
- **Lifespan**:
  - Continuous. Exists as long as the project exists.
- **Usage**:
  - Regular merges from feature branches ensure early integration testing.

### 3. **Staging (or `test` or `QA`) Branch**

- **Purpose**:
  - For pre-production testing. Mirrors the production environment.
- **Lifespan**:
  - Continuous.
- **Usage**:
  - After features are integrated in the development branch, the code is merged into the staging branch for rigorous
    testing.

### 4. **Main (or `master` or `production`) Branch**

- **Purpose**:
  - Represents the production-ready state of the project.
- **Lifespan**:
  - Continuous.
- **Usage**:
  - Once the code in the staging branch is tested and stable, it's merged into the main branch and deployed to
    production.

### 5. **Hotfix Branches** (optional but recommended)

- **Purpose**:
  - For urgent fixes to the production code.
- **Naming**:
  - Typically prefixed with `hotfix/`, e.g., `hotfix/critical-login-bug`.
- **Lifespan**:
  - Short-lived. Merged back into both the main and development branches and then deleted.
- **Usage**:
  - Ensures critical issues are addressed without waiting for the regular feature development and release cycle.

## Recommendation

For most projects, especially those with multiple developers, having a development and staging branch in addition to
feature branches provides a good balance between code integration, testing, and deployment. This setup ensures a clear
path from feature development to production deployment, with ample opportunities for testing and review at each stage.

## Interaction Between Core Repository and Submodules

### 1. **Feature Development in Submodules**

- Developers work on `feature` branches within individual submodules.
- Once a feature is complete in a submodule, it undergoes internal reviews and tests.
- After passing these checks, the feature branch in the submodule is merged into its `development` branch.

### 2. **Updating Submodules in Core Repository**

- Periodically, or after significant updates in submodules, the core repository's `development` branch updates its
  submodule references to point to the latest changes in the submodules' `development` branches.
- This ensures that the core repository's development environment always has the latest, stable versions of all
  submodules.

### 3. **Testing in Core Repository**

- With updated submodules, the core repository undergoes integration testing in its `development` environment.
- If issues arise due to submodule updates, they're addressed either within the core repository or communicated back to
  the respective submodule for resolution.

### 4. **Staging and Pre-production**

- Once the core repository's `development` branch (with the updated submodules) is stable, it's merged into the
  `staging` branch.
- The `staging` environment, which mirrors production, is used for rigorous testing. This ensures that all submodules
  work harmoniously when integrated into the core.

### 5. **Deployment to Production**

- After successful testing in `staging`, the core repository's `staging` branch is merged into `main`, updating the
  submodule references accordingly.
- The production environment now reflects the latest stable versions of both the core repository and all its submodules.
- A new release is created and tagged in the `main` branch, marking this point in the project's history.

### 6. **Hotfixes**

- If critical issues arise in production, `hotfix` branches can be created in either the core repository or the affected
  submodule.
- Once the hotfix is tested and verified, it's merged into the necessary branches (`main`, `staging`, and `development`)
  in both the core and submodule (if applicable).
- The core repository then updates its submodule references to reflect the hotfix and a new release is created and
  tagged, documenting the hotfix in the project's history.

## Summary

The core repository acts as an orchestrator, ensuring that all submodules are integrated and tested together in a
unified environment. The branching strategies, coupled with the use of releases and tags, provide a structured pathway
for changes, from individual feature development in submodules to final deployment in the core's production environment.
This layered approach ensures maximum stability and minimizes potential integration issues, while also maintaining a
clear and documented history of the project's progression.

---

```mermaid

sequenceDiagram
    participant CoreRepo as Core Repository
    participant Submodule as Submodule

    Submodule->>CoreRepo: Feature development in feature branch
    Submodule->>CoreRepo: Merge feature into submodule's development branch
    CoreRepo->>Submodule: Update submodule references in core's development branch
    CoreRepo->>Submodule: Integration testing in core's development environment
    CoreRepo->>Submodule: Merge core's development into staging branch
    CoreRepo->>Submodule: Rigorous testing in staging environment
    CoreRepo->>Submodule: Merge staging into main and update submodule references
    CoreRepo->>Submodule: Create and tag a new release
    Submodule->>CoreRepo: Hotfix development in hotfix branch (if needed)
    CoreRepo->>Submodule: Update submodule references for hotfix (if needed)
    CoreRepo->>Submodule: Create and tag a new release for hotfix (if needed)


```

---

In order to use a task list properly in github. Issues will need to be created without creating a feature branch, etc.
Those should be triggered by attaching a label. By doing this code reviewers can add sub-tickets to an issue if the
requirements change, a bug was found, etc.

To create a feature branch

- Create an issue ticket then attach the feature label

To create a hotfix branch

- Create an issue ticket then attach the hotfix label

To create a bugfix branch

- Create an issue ticket then attach the bugfix label

To create a submodule repository

- Create an issue ticket on the core repository then attach the submodule label
- Also triggers the feature branch action

---

The core repository is the manager of its associated submodules.

The core repository is the main hub for the entire project. It has a "master project" that handles the creation and
management of submodules. A project card draft is used to detail the submodule, ideally tracking the module's features
and status. Once a project draft is converted to an issue, a repository is created and linked to the core repository.
Additionally the repository has a template project created and linked to it. The submodule's project card is moved to
the development stage in the master project.

Submodules utilize projects to manage the development process. A project item draft is created and fully detailed based
on an issue template. A user must mark the type (feature, bug, etc. (defaults to task)). Once the draft is converted to
an issue a github action detects the type and makes a branch (feature or bug accordingly (unless it is a task type)). A
feature branch is merged into the development branch after a code review etc. The development branch is merged into
staging for final reviews / testing. Next the staging branch is merged into the main branch.

<!-- Once a submodule detects a change in the main branch it should trigger a build in the core repository's associated feature branch.  -->

<!-- When the core repository detects a push to a feature branch, the original pull request marked for the code to be reviewed. If the code is fine in the current env, the code is merged into the development branch triggering a rebuild for the changes to be integrated with all the latest changes from other submodules. A pull request is immediately opened from the development branch to the staging branch for final testing before preparing for a release. Once merged into staging, a new pr is opened from staging to main. Once merged into main, a release and tag are automatically generated which are then pushed to production. -->

---
