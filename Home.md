# Welcome to the core wiki!

## To do

### Core
<!-- - [ ] Set up branch protection rules for main, staging, and development
      branches.
- [ ] Set up access controls and permissions for different roles in the
      repository. -->
- [ ] Create a trigger for the core repository to be created - Could use a
      manual trigger through command line or a manual workflow run.
- [x] Create main, staging, & development branches on core.
- [ ] Create a core repository project.
  - [ ] Columns / Statuses:
    - Ideas: Initial suggestions and brainstorming for new features or
      improvements.
    - Bugs: Identified issues and defects that need to be addressed.
    - Feature development: Features that are currently in the development phase.
    - In Testing: Features or fixes that are undergoing testing procedures.
    - Review: Features, fixes, or changes that are ready for team review.
    - Ready for Staging: Items that have passed review and are ready to be
      merged into the staging branch.
    - Ready for Production: Items that have passed all tests and reviews, ready
      to be merged into the main branch.
    - Completed: Tasks that have been fully integrated and deployed.
    - Backlog: Tasks or ideas that are not immediate priorities but will be
      addressed in the future.

- [ ] Create templates for issues and pull requests to standardize the
      submission process.
- [ ] Create branches based on project cards (potentially by column).
  - Feature / app branches (vary by project size)
    - [Optional] Create a repository based on app / feature branches (submodule). 
      - Integrate as a submodule repository in the core repository. 
      - Note: A submodule will merge into its associated branch.
  - Create hotfix / bugfix branches based on project cards.

- [ ] Set up automated labeling for issues and PRs based on predefined criteria.
- [ ] Create pull requests on newly created branches excluding main, staging, &
      development. 
  - Add a changelog to automatically summarize and document the changes after a commit. 
  - Set up automated linting after a commit. 

- [ ] Configure automated notifications for PR reviews, stale branches, and
      merge conflicts.
- [ ] Implement branch staleness check: 
  - Monitor commits to the `main` branch. 
  - After every `X` commits to the `main` branch: 
  - Check all feature and development branches. 
  - If a branch is more than `X` commits behind `main`, label it as "Stale" or "Needs Rebase". 
  - Notify the branch owner or relevant developers about the stale status, prompting them to rebase or merge the latest changes from `main`.

- [ ] Configure backup solutions for the core repository.
- [ ] Document the workflow and branching strategy for the core repository.
- [ ] Integrate tools for code quality checks and performance monitoring.

### Submodules

- [x] Label an issue
- [x] Create a new branch linked to the issue ticket
- [x] Create a pull request for the issue ticket
- [x] Link an issue and pull request together
  - [x] Add a comment to an issue with the pull #
  - [x] Add a comment to an pull request with the issue #
  - [x] Actually link the tickets together
    - I haven't been able to find a way to link them together the same way a
      user can manually do it -- this is a work around
- [x] fix locating a project card to find the specific issue, not just the
      newest created draft / issue
- [ ] check out
      https://docs.github.com/en/issues/managing-your-tasks-with-tasklists/about-tasklists
- [ ] check out milestones
- [x] ? create a workflow chart for a "draft issue" when it is converted to an
      issue
- [ ] Mark a branch as stale / needs rebase after becoming 30+ commits behind
- [x] Create a flowchart for a branch being created, what happens on commits,
      when it is ready to merge, etc.
- [x] Create a flowchart for a project item from draft to completion
- [ ] Create a concise list of automations we might want to implement and at
      what stage
- [ ] Being implementing the desired automations in the testing repo
- [ ] Create a workflow / mermaid chart for a "Multi-repo with a Master
      Repository" approach for large apps / projects. - the master repo would
      serve as the source of truth for all other apps --or-- master repo
      aggregates issues from other apps - Master repo - buyer repo - flipper
      repo - admin repo



### Random workflow stuff on https://github.com/JonahJackson1/testing-project-modules.git
- [x] Label an issue
- [x] Create a new branch linked to the issue ticket
- [x] Create a pull request for the issue ticket
- [x] Link an issue and pull request together
  - [x] Add a comment to an issue with the pull #
  - [x] Add a comment to an pull request with the issue #
  - [x] Actually link the tickets together
    - I haven't been able to find a way to link them together the same way a
      user can manually do it -- this is a work around
- [x] fix locating a project card to find the specific issue, not just the
      newest created draft / issue
- [ ] check out
      https://docs.github.com/en/issues/managing-your-tasks-with-tasklists/about-tasklists
- [ ] check out milestones
- [x] ? create a workflow chart for a "draft issue" when it is converted to an
      issue
- [ ] Mark a branch as stale / needs rebase after becoming 30+ commits behind
- [x] Create a flowchart for a branch being created, what happens on commits,
      when it is ready to merge, etc.
- [x] Create a flowchart for a project item from draft to completion
- [ ] Create a concise list of automations we might want to implement and at
      what stage
- [ ] Being implementing the desired automations in the testing repo
- [ ] Create a workflow / mermaid chart for a "Multi-repo with a Master
      Repository" approach for large apps / projects. - the master repo would
      serve as the source of truth for all other apps --or-- master repo
      aggregates issues from other apps - Master repo - buyer repo - flipper
      repo - admin repo



--------



### **Project Management System Overview**

Our project management system is structured around a core repository, which serves as the central hub, orchestrating the integration and management of various submodule repositories. This hierarchical approach ensures modularity, scalability, and efficient project tracking.

#### **1. Core Repository: The Central Hub**

- **Role**: The core repository is pivotal, overseeing the entire project's lifecycle and ensuring seamless integration of all submodules.
  
- **Master Project**: Within the core, a "master project" is responsible for the initiation and management of submodules. It provides a structured framework to track each submodule's progress, features, and status.
  
- **Submodule Creation**:
  - A project card draft is formulated, detailing the prospective submodule.
  - Upon conversion of this draft into an issue, a new repository is birthed and subsequently linked as a submodule to the core repository.
  - A dedicated "submodule branch" is instantiated for integrating changes. Concurrently, a pull request is initialized, marking the commencement of the integration process.
  - To streamline the development process within the submodule, a template project is instantiated and linked, providing a structured framework for development.
  - Progress tracking is facilitated by transitioning the submodule's project card to the "development" phase within the master project.

#### **2. Submodule Repositories: Development Units**

- **Role**: Each submodule encapsulates a distinct development unit, focusing on specific features or functionalities.

- **Project Management**:
  - Development begins with the creation of a project item draft, meticulously detailed based on a predefined issue template.
  - Developers classify the issue type (defaulting to "task" if unspecified) as either a "feature", "bug", or other classifications.
  - GitHub actions, upon detecting the issue type, autonomously create the appropriate branch (e.g., "feature" or "bug").
  - Post-development and subsequent code reviews, feature branches are merged into the "development" branch.
  - After rigorous testing and final reviews, the "development" branch is integrated into the "staging" branch, prepping it for production.
  - Any modifications to the main branch of a submodule trigger a build process in the corresponding feature branch of the core repository.

#### **3. Integration & Deployment Workflow**

- **Branch Monitoring**: The core repository vigilantly monitors pushes to feature branches.
  
- **Review & Integration**:
  - Upon detecting changes, the original pull request is flagged for code review.
  - Post-review, if the code aligns with the current environment standards, it's merged into the "development" branch. This merger instigates a rebuild, ensuring the core repository is updated with the latest changes from all submodules.
  - A pull request from the "development" to the "staging" branch is immediately initialized, marking the onset of final testing and pre-release preparations.
  
- **Release & Deployment**:
  - Once the "staging" branch is deemed production-ready, it's merged into the "main" branch.
  - This merger automatically triggers the generation of a release and its corresponding tag, culminating in the deployment to production.
