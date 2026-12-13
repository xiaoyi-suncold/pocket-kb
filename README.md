# Pocket KB · 文件夹即知识库

> 零第三方依赖、零构建、零数据库服务：文件原样躺在 `kb/` 里，SQLite FTS5 建倒排索引，自带深色 Web 界面和知识图谱。

只要有 **Python 3.8+** 就能跑，`pip install` 什么都不用装。

```
kb/ 文件夹  ──扫描──▶  切片 + 中文预处理  ──▶  SQLite（元数据 + FTS5 倒排索引）
    ▲                                                │
    └──── 上传 / 删除 / 下载 ◀── Web API ◀── 检索 + 高亮片段 ──▶ 浏览器
```

## 快速开始

```bat
run.cmd
```

浏览器打开 <http://127.0.0.1:8777>（端口被占会自动顺延，控制台会打印实际地址）。首次启动自动扫描 `kb/` 建索引。

PowerShell / macOS / Linux：

```powershell
.\run.ps1 --port 9000
python3 server.py
```

启动脚本按 `.venv` → 环境变量 `POCKET_KB_PYTHON` → `py -3` / `python` / `python3` 的顺序找解释器；都没有才报错。

## 目录

```
kbcore/
  config.py     路径与常量（全部基于项目根目录推导，整包可移动）
  textutil.py   中文预处理、查询解析、片段高亮
  extract.py    文本提取（md/docx/html/代码/二进制兜底）与切片
  index.py      SQLite schema、写入、BM25 检索、统计
  library.py    文件夹读写、上传、扫描、删除、展示数据
  keywords.py   关键词抽取（字级 n-gram + 左右熵，无词典）
  graph.py      知识图谱节点/连线构建与缓存
server.py       HTTP 服务（标准库，静态资源 + JSON API）
web/            index.html / style.css / app.js / graph.js（原生 JS，无构建）
scripts/
  kb.py         命令行：写笔记 / 检索 / 统计（给 Agent 用，不依赖服务）
  smoke_test.py 端到端冒烟（上传→检索→改标签→删除→重建索引，12 项）
kb/             知识库正文，子文件夹即分类
data/           运行时产物：kb.sqlite3、kb.port（可删，重启重建）
```

## 功能

- **上传**：拖拽或多选，可选分类目录与标签，传完立即建索引。
- **检索**：中文按字短语匹配，英文前缀匹配，多关键词 AND；标题 / 路径 / 标签额外加分；命中片段高亮。
- **三级降级**：`strict`（连续短语）→ `loose`（单字 AND）→ `broad`（双字组合 OR），保证有召回再谈排序。
- **知识图谱**：分类 / 文档 / 标签 / 关键词四类节点，力导向布局，可拖拽缩放、按类型筛选，点文档开正文、点关键词直接搜它。
- **维护**：重建索引（按 SHA-256 + mtime 跳过未变文件）、改标题、改标签、下载原件、删除。

## 中文检索是怎么做的

`unicode61` 分词器把连续汉字当成一个词元（「知识库」= 1 个 token），所以「知识」搜不到。解法：

1. 写索引前把每个汉字空格隔开：`知识库` → `知 识 库`；
2. 查询时把中文词转成 FTS5 短语 `"知 识 库"`，要求 token 连续；
3. 无结果自动降级为按字 AND，再降为双字 OR；
4. BM25 排序后叠加元数据命中加分，按文档去重返回片段。

细节见 `kb/技术笔记/全文检索设计.md`。

## 作为 Agent 的长期记忆

写笔记不需要开服务：

```bash
python scripts/kb.py note "标题结论" "正文" --category 记忆 --tags 检索,sqlite
python scripts/kb.py search "中文 索引" --limit 5
python scripts/kb.py digest 3 --preview 160     # 看骨架
python scripts/kb.py show 3 --chars 4000        # 读正文
python scripts/kb.py log "主题" "一句话结论" --source "来源"
python scripts/kb.py stats
```

HTTP 等价：`POST /api/note`，`{"title":"…","content":"…","category":"记忆","tags":"…"}`。

## API

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/health` | 健康检查 |
| GET | `/api/config` | 知识库路径等配置 |
| GET | `/api/stats` | 文档数 / 切片数 / 占用 / 分类统计 |
| GET | `/api/tree` | 分类树与文档列表 |
| GET | `/api/search?q=&limit=&category=` | 全文检索 |
| GET | `/api/graph?docs=&terms=` | 知识图谱节点与连线 |
| GET | `/api/doc/{id}` | 文档详情 |
| GET | `/api/doc/{id}/raw` | 原始文件下载 |
| POST | `/api/upload` | multipart 上传（`files` / `category` / `tags`） |
| POST | `/api/note` | 写入一条笔记（`title` / `content` / `category` / `tags`） |
| POST | `/api/reindex` | 重建索引 |
| PATCH | `/api/doc/{id}` | 修改 title / tags |
| DELETE | `/api/doc/{id}` | 删除文档与文件 |

## 验证

```bat
python scripts\smoke_test.py http://127.0.0.1:8777
```

12 项覆盖：中文文件名上传 → 分类落盘 → 中文唯一词检索 → 片段高亮 → 英文前缀 → 标签命中 → 标签修改 → 详情正文 → 切片数 → 重建索引 → 删除 → 删除后不再命中。

## 边界

- 服务默认只监听 `127.0.0.1`；要局域网访问用 `--host 0.0.0.0`，自行加访问控制。
- 单文件上传上限 64 MB（`kbcore/config.py` 的 `MAX_UPLOAD_BYTES`）。
- 索引是派生数据：删掉 `data/kb.sqlite3` 重启即重建，不动 `kb/` 里的原件。
- 没有权限体系，单用户本地工具。
- 关键词抽取是统计方法（左右熵淘汰跨词边界碎片），不是分词器，长句关键词偶尔会偏。

## 后续加向量检索的落点

- 新增 `chunks_vec` 表（chunk_id, 向量, 模型名），写入时同事务生成。
- `Index.search()` 里 BM25 结果与向量 top-k 做 RRF 或归一化加权融合。
- 前端不用改：接口保持 `{hits: [...]}`，只多一个 `mode: "hybrid"`。
- 不引第三方库也能做：调任意 embedding HTTP 接口 + 本地缓存表防重复计费。

## License

MIT，见 [LICENSE](LICENSE)。
