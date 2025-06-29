```mermaid
gantt
    title 書籍の執筆と校正スケジュール
    dateFormat  YYYY-MM-DD
    axisFormat %m/%d
    excludes weekends

    section 執筆
    章1       :done,      a1,  2025-06-01, 14d
    章2       :active     a2,  2025-06-15, 14d
    章3       :           a3,  2025-06-29, 14d
    章3CP     :milestone, a3c, 2025-06-29, 0d
    章4       :           a4,  2025-07-13, 14d
    章5       :           a5,  2025-07-27, 14d
    章6       :           a6,  2025-08-10, 14d

    section 校正
    章1       :2025-09-01, 7d
    章2       :2025-09-08, 7d
    章3       :2025-09-15, 7d
    章4       :2025-09-22, 7d
    章5       :2025-09-29, 7d
    章6       :2025-10-06, 7d
