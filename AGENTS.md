# AGENTS.md — pocket-kb

给 AI 助手看：在这个目录里干活先读这里。

## 这是什么

一个零第三方依赖的个人知识库：文件以原始格式存在 `kb/`，SQLite FTS5 做全文检索，自带深色 Web 界面。
没有向量库、没有 embedding、不需要装包。

## 怎么跑

- 启动：`run.cmd`（或 `.\run.ps1 --port 9000`）。默认端口 8777，被占用会顺延，实际端口写进 `data/kb.port`。
- 已经在跑时不要重复启动：先 `netstat -ano | findstr :8777` 或读 `data/kb.port`。
- 也可以直接 `python server.py --port 8777`。

## 常用命令（在仓库根目录执行）

```bat
python scripts\kb.py stats                        :: 概况：文档数、切片数、分类
python scripts\kb.py search "中文 索引" --limit 5  :: 检索（多词 AND）
python scripts\kb.py note "标题" "正文" --category 记忆 --tags 检索,sqlite
python scripts\kb.py log "一句话结论" "细节" --source "来源"
python scripts\kb.py digest 3 --preview 160       :: 看结构：标题树/切片/关键词
python scripts\kb.py show 3 --chars 4000          :: 读正文
```

HTTP 等价接口：`POST /api/note`、`POST /api/reindex`、`GET /api/search?q=`。

## 作答约定

- 答案结构：结论先行 → 机制 → 实现 → 代价与失败模式 → 怎么做验证 → 参考。
- 没跑过的写「设计」，不写「实现」。
- 事实性结论尽量两个独立来源；只有一个来源要标注「单一来源，待验证」。

## 改代码时

- 保持零第三方依赖：只用标准库。真要引依赖，先在 `README.md` 的「边界」里写清楚代价。
- `data/` 是派生数据，删了重启即重建，不要把逻辑依赖它。
- 改 schema 记得 `data/kb.sqlite3` 需要重建（没有迁移机制）。
- 涉及删除/覆盖 `kb/` 文件的操作先说明要删什么再动手。

## 写知识库的规矩

- 一篇只讲一件事，标题就是结论。
- 正文回链原始资料路径或 URL。
- 写完跑一次 `kb.py stats` 确认已进索引。
