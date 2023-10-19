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
