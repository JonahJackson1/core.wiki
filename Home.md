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