```mermaid

gitGraph
  commit tag: "initial commit"
  branch "release/v1.0.0"
  branch "release/v1.0.1"
  branch "hotfix/layout-background-xs"
  branch staging
  branch development
  branch "component/layout"

  checkout "component/layout"
  commit
  commit

  checkout development
  merge "component/layout"

  branch "component/navigation"
  commit
  commit
  commit tag: "bug"

  checkout development
  merge "component/navigation"


  branch "component/body"
  checkout "component/body"
  commit
  commit

  checkout development
  branch "bugFix/navigation"
  checkout "bugFix/navigation"
  commit
  commit
  
  checkout development
  merge "bugFix/navigation"

  checkout "component/body"
  merge development
  commit


  checkout development
  merge "component/body"

  checkout staging
  merge development

  checkout main
  merge staging

  checkout "release/v1.0.0"
  merge main tag: "v1.0.0"


  checkout "hotfix/layout-background-xs"
  merge main
  commit
  
  checkout main
  merge "hotfix/layout-background-xs"
  

  checkout "release/v1.0.1"
  merge main tag: "v1.0.1"
  
```

### Initializing a feature / component

- 1. In associated project, create a project draft card for the component
- 2. Once component is fully fleshed out and designed -- the draft is converted to an issue
  - A branch is automatically created
  - A pull request draft is automatically created into the development branch
  - The pr and issue and branch are linked together
- 3. Develop the feature / component

### Merging a feature / component into development

- 4. When ready for review, convert the pr draft into a pr
- 5. If successfully reviewed, merge the pr into the development branch
- 6. Create a draft pr for merging the development branch into staging

### Merging the development branch into staging

- 7. A reviewer monitors the features in development to determine whether or not changes should be merged into staging
- 8. If ready for merge, reviewer converts draft and merges changes to staging and begins the testing
- 9. A draft pull request is opened to merge staging into master

### Merging into main and creating a new release

- 10. When ready to merge into master, convert the drafted pr and merge
- 11. A new tag is created, incrementing the version based on the # of changes
- 12. A new release is published

## Storybook JS

https://storybook.js.org/


| Task                                              | Command                                                    |
|---------------------------------------------------|------------------------------------------------------------|
| Clone a repository                                | `git clone <repository-url>`                               |
| Fetch all branches from a repository              | `git fetch origin`                                         |
| Switch to a specific branch                       | `git checkout <branch-name>`                               |
| Create and switch to a new branch                 | `git checkout -b <new-branch-name>`                        |
| View changes in your working directory            | `git status`                                               |
| Add all changes to staging area                   | `git add .`                                                |
| Commit changes                                    | `git commit -m "Your commit message"`                      |
| Push commits to a branch                          | `git push origin <branch-name>`                            |
| Pull latest changes from a branch                 | `git pull origin <branch-name>`                            |
| Merge another branch into current branch          | `git merge <other-branch-name>`                            |
| View commit history                               | `git log`                                                  |
| Sync local branch with remote branch              | `git pull --rebase origin <branch-name>`                   |
| Pull from another branch                          | `git pull origin <other-branch-name>:<current-branch-name>`|
| Delete a local branch                             | `git branch -d <branch-name>`                              |
| Delete a remote branch                            | `git push origin --delete <branch-name>`                   |
| Create a new tag                                  | `git tag <tag-name>`                                       |
| Push a specific tag to remote                     | `git push origin <tag-name>`                               |
| Push all tags to remote                           | `git push origin --tags`                                   |
| View all tags                                     | `git tag`                                                  |
| Delete a local tag                                | `git tag -d <tag-name>`                                    |
| Delete a remote tag                               | `git push --delete origin <tag-name>`   