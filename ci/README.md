# ci

`upstream-baseline.json` 记录 FEX 侧当前跟到的上游 tag，巡检 workflow 按它比对。

- `tag`：本仓 patches 支的基线 tag
- `commit`：该 tag 对应的 commit
- `updated`：最近一次更新日期

上游出新 tag 时，巡检会开 issue，人评估合入后再改这里的字段。
