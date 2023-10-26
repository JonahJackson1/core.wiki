```mermaid

gitGraph
  commit
  branch release
  branch staging
  branch development
  branch hotfix
  branch bugFix
  branch component1

  checkout component1
  commit
  commit
  commit

  checkout development
  merge component1

  checkout staging
  merge development tag: "undergoing testing"

  checkout main
  merge staging tag: "ready for new release"

  checkout release
  merge main tag: "v1.0.0"

  branch component2
  checkout component2
  commit tag: "introduced bug"
  commit

  checkout development
  merge component2

  checkout staging
  merge development tag: "found a bug"

  checkout main
  branch component3
  checkout component3
  commit
  commit

  checkout bugFix
  merge staging
  commit tag: "fixed the bug"

  checkout development
  merge bugFix tag: "merge bug fix"

  checkout component3
  commit

  checkout development
  merge component3

  checkout staging
  merge development tag: "testing"

  checkout main
  merge staging tag: "ready for release"

  checkout release
  merge main tag: "v1.1.0"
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
