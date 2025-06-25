```mermaid
gantt
    title Sample of GantChart
    dateFormat  YYYY/MM/DD
    section task-a
    task-a-1           :w1-1, 2025/06/25, 3d
    task-a-2          :w1-2, 2025/07/01, 2d
    section task-b
    task-b-1       :b1,after w1-2, 5d
    task-b-2       :b2, after b1, 2d
    section task-c
    task-c-1           :c1, after b1, 5d
    task-c-2           :c2, after b2, 1d
```