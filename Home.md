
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