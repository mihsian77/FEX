# ci

`upstream-baseline.json` 记录 FEX patches 支的主基线 commit，以及最近一次已知的上游 release tag。

- `commit`：patches 支当前合入的上游 main commit
- `tag`：最近一次已知的上游 release tag，仅供 `upstream-watch` 提醒；它不一定在 main 基线链上
- `tag_commit`：该 tag 指向的 commit
- `updated`：最近一次更新日期

`upstream-canary` 以 `commit` 为基线比对上游 main；`upstream-watch` 只在新 tag 出现时开 issue，合入前需另行评估 tag 与 main 的差异。
