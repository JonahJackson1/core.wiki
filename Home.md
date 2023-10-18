We have been using a mono-repository system for a long time with user branches. When we first started, this was fine. We had fewer people and it was easy enough to coordinate the projects amongst the individual teams. Now that we have begun to expand all of our teams and are constantly adding more and more people, we’ll have to make some adjustments. 


For the past month or so, I have been researching ways we can organize our projects in a way where anyone can work on anything at any given moment. This led me down a few roads but I eventually wound up deciding on a centralized repository (Core) that is built from sub-modular repositories or feature branches depending on the project size. Something like UFLIP would use the submodules, while something like the task tracker would only need feature branches. This will help us scale up our teams, reduce merge conflicts, versioning our apps, etc. 



## Github core repository basic overview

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


## Github submodule repositories basic overview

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


## Github components repo basic overview (same as core repo when feature branched)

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