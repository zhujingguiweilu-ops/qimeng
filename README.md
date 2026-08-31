# qimeng - 启蒙 v2.0 工程版

## 真理层
Source of Truth: GitHub 仓库 qimeng（不是 Drive）
Drive `启蒙` 文件夹是镜像

## 目录
- /data/cards/ - 20张母卡 JSON，带影子校验
- /data/graph/GRAPH.json
- /src/site/ - 小网站 v1.1 我的地图版（待放入）
- /state/project_state.json - 唯一工程状态（断点恢复）
- /.github/workflows/deploy.yml - 自动发版

## 怎么用（以后不用 zip）
1. 推送这个模板到 qimeng 仓库 main
2. Settings -> Pages -> Source: gh-pages (action 会创建)
3. 以后说“长第21张”，AI 提 PR，更新 /data/cards/ + /state/project_state.json
4. Merge 自动校验影子 -> 构建 -> 发 Pages

## 断点恢复
- git log = 检查点
- git revert 回滚
- project_state.json 记录 last_build

文件是根，Git是时间。
