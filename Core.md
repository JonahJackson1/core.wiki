### Main repository overview

```mermaid

gitGraph
       commit  id: "v0.0.1"

       branch submodule-a

       checkout submodule-a
       commit tag: "initial commit"
       commit
       commit


       checkout main
       merge submodule-a id: "v0.1.0" tag: "trigger a build"


       branch submodule-b
       commit tag: "initial commit"
       commit
       commit
       commit
       commit


       checkout main
       merge submodule-b id: "v1.0" tag: "trigger a build"

```
