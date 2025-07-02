```mermaid
gantt
    title ガントチャートのサンプル
    dateFormat  YYYY/MM/DD
    excludes weekends
    tickInterval 1day

    section タスク①
     タスクA: done,      wbs11, 2025/06/25, 5d
     タスクB: active,    wbs12, after wbs11, 2d
     タスクC: crit,      wbs13, after wbs12, 1d
     タスクD: milestone, wbs14, after wbs13, 0d
     タスクE: active,    wbs15, 2025/06/26, until wbs12
     タスクF: active, 2025/06/29, until wbs13
     タスクG: vert, 2025/07/01, 0d

    section タスク②
     タスクA: done,      wbs21, 2025/07/10, 5d
     タスクB: active,    wbs22, after wbs21, 2d
     タスクC: crit,      wbs23, after wbs22, 1d
     タスクD: milestone, wbs24, after wbs23, 0d
     タスクE: active,    wbs25, 2025/07/16, until wbs22
     タスクF: active, 2025/07/21, until wbs23
     タスクG: vert, 2025/07/11, 0d
```
```mermaid
gitGraph
   commit id: "Initial commit"
   commit id: "Main commit 1"
   commit id: "Main commit 2"

   checkout main
   branch staging
   checkout staging
   commit id: "Staging base commit"

   checkout main
   branch dev1
   checkout dev1
   commit id: "Dev1 commit 1"
   commit id: "Dev1 commit 2"
   checkout staging
   merge dev1

```
```mermaid
gitGraph
   commit id: "Initial"
   branch develop
   checkout develop
   commit id: "dev com 1"
   commit
   checkout main
   merge develop
```

```mermaid
graph TD
    main["main"]
    staging["staging"]
    dev1["Dev1"]
    dev2["Dev2"]
    dev3["Dev3"]

    main --- staging
    staging --- dev1
    staging --- dev2
    staging --- dev3
```