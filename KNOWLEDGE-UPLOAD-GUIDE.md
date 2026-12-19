# CS-Agent 知识库上传与生效指南

> 本文档面向**接手维护的 Agent**：从 0 到 1 完成「探学方案知识库」的上传，并确认它已对客服 Agent 生效。
> 只讲两件事：**上传图片** 和 **上传企业探学方案数据**。不涉及代码、部署、账号。
> 配套完整交接见 `HANDOFF-COMPLETE.md`。

---

## 0. 你要完成的最终目标

让客服 Agent（公众号/微信客服里的 AI 顾问）能：

1. 查到最新的企业探学方案（文字）
2. 把最新的方案图发给客户

这两类资料就是「知识库」。上传后**立即生效，无需重启服务**。

---

## 1. 前置准备（只需做一次）

### 1.1 拿到两个值（由交接人提供，不要贴进聊天/文档）

- `CS_AGENT_BASE_URL`：`https://bgtx.work`
- `CS_AGENT_API_KEY`：即服务器 `.env` 里的 `VISIT_IMAGE_API_KEY` 值

把这两个值写到你的本地 shell 环境（每次开新终端都要 export，或写进 `~/.zshrc`）：

```bash
export CS_AGENT_BASE_URL="https://bgtx.work"
export CS_AGENT_API_KEY="<交接人给你的 key>"
```

### 1.2 安装依赖（只在上传企业数据时需要）

- Python 3
- `pip install openpyxl`（Excel → JSON 转换用）

> 只传图片不需要装任何东西，有 `curl` 即可。

### 1.3 拿到代码仓库里的脚本（只上传图片的批量场景需要）

```bash
git clone git@github.com:Alfie0520/CS-Agent.git
cd CS-Agent
```

> 只传单张图、或只更新企业数据，也可以用纯 `curl`（见下文），不 clone 仓库也能做。

---

## 2. 知识库一：图片上传

### 2.1 关键概念：图片要写进「本地资产库」

客服 Agent 发图时，查的是服务器的「本地资产库」索引（`/data/cs-agent-assets/asset_index.json`），对应 HTTP 接口 `POST /api/assets/image`。

- `asset_id` 格式：`visit_image:<category>:<文件名主干>`（**不含后缀**）
- `category` = 图片所在分类目录名（通常是省份/城市，如 `16陕西`、`广东-深圳`、`02上海`）

**只要调 `POST /api/assets/image` 成功，Agent 就能立刻搜到并发出这张图。**

### 2.2 方式 A：单张上传/替换（最常用）

用脚本：

```bash
agent_maintenance/scripts/upload_image.sh "16陕西" "西安比亚迪（展厅）.png" "./西安比亚迪（展厅）.png"
```

参数顺序：`<category>` `<image_name>` `<本地图片路径>`。

等价 curl（不依赖仓库，任何机器都能跑）：

```bash
curl -fsS -X POST "$CS_AGENT_BASE_URL/api/assets/image" \
  -H "X-API-Key: $CS_AGENT_API_KEY" \
  -F "category=16陕西" \
  -F "image_name=西安比亚迪（展厅）.png" \
  -F "image_file=@./西安比亚迪（展厅）.png;type=image/png"
```

规则：
- `category` 不能是绝对路径、不能含 `..`
- `image_name` 只能是纯文件名，不能带路径
- 支持后缀：`.jpg .jpeg .png .gif .bmp .webp`
- 空文件会被拒绝；上传后自动重建索引

### 2.3 方式 B：批量上传（业务方一次给一批图时用）

```bash
# 1) 把图放进子目录，子目录名 = category
scripts/image_ops/data/images/16陕西/西安比亚迪（展厅）.png
scripts/image_ops/data/images/广东-深圳/华为松山湖.png

# 2) 生成操作草稿（自动对账服务器，区分新增/更新/多余）
python3 scripts/image_ops/batch_image_operations.py plan

# 3) 检查草稿
python3 scripts/image_ops/batch_image_operations.py show

# 4) 执行
python3 scripts/image_ops/batch_image_operations.py run
```

> `plan` 需要 SSH 密码（环境变量 `CS_AGENT_SSH_PASSWORD`）去服务器拉 `media_index.json` 对账；`run` 会同时写微信素材库 + 本地资产库。
> 执行成功的图会自动归档到 `data/processed/<时间戳>/`，避免下批重复上传。

### 2.4 验证图片已生效（必做）

```bash
# 用脚本搜
agent_maintenance/scripts/search_assets.sh "比亚迪" "西安"

# 或 curl
curl -fsS -G "$CS_AGENT_BASE_URL/api/assets/search" \
  -H "X-API-Key: $CS_AGENT_API_KEY" \
  --data-urlencode "query=比亚迪" \
  --data-urlencode "category=西安"
```

**判定生效：返回 JSON 里 `count >= 1`，且能找到你刚上传的 `asset_id`。**

---

## 3. 知识库二：企业探学方案数据上传

### 3.1 数据源：Excel 表格

- 文件名必须严格是 `2026游学资源表.xlsx`
- 放在 `scripts/enterprise_db/data/` 目录下
- 必须包含名为 **「标杆企业」** 的工作表
- 前两行是表头，数据从第 3 行开始

**Excel 列顺序（脚本硬编码，顺序不能乱）：**

| 列 | 字段 | 说明 |
|---|---|---|
| A(0) | id | 唯一整数编号 |
| B(1) | （未使用） | — |
| C(2) | city | 城市 |
| D(3) | name | 企业名（必填） |
| E(4) | themes | 主题标签，用 `、` `，` `,` 空格分隔 |
| F(5) | visit_experience | 参观体验 |
| G(6) | sharing_topics | 主题分享 |
| H(7) | core_value | 研学核心价值 |
| I(8) | knowledge_points | 知识点 |
| J(9) | pain_points | 客户痛点 |

> 编号或企业名为空的行会被自动跳过。

### 3.2 步骤：Excel → JSON → 校验 → 发布

先判断你手里有什么：

**分支 A：你拿到的是一份 Excel 表格**（业务方最常见的交付形式）

一条命令搞定（build + validate + publish）：

```bash
./agent_maintenance/scripts/update_enterprises.sh scripts/enterprise_db/data/2026游学资源表.xlsx
```

脚本内部会：
1. `build_enterprise_db.py`：Excel → `app/data/enterprises.json`
2. `validate_enterprises.sh`：dry-run 校验
3. 询问是否发布（`--yes` 跳过确认）
4. `publish_enterprises.sh`：写入服务器运行时数据

分步执行（更可控）：

```bash
# 1) 从 Excel 生成 JSON
python3 scripts/enterprise_db/build_enterprise_db.py

# 2) 校验（dry-run，不真正写入）
agent_maintenance/scripts/validate_enterprises.sh app/data/enterprises.json

# 3) 正式发布
agent_maintenance/scripts/publish_enterprises.sh app/data/enterprises.json
```

**分支 B：你拿到的已经是现成 JSON 文件**（不需要 build，直接从第 2 步开始）

```bash
# 校验（dry-run，不真正写入）
agent_maintenance/scripts/validate_enterprises.sh /path/to/你的文件.json

# 正式发布
agent_maintenance/scripts/publish_enterprises.sh /path/to/你的文件.json
```

等价 curl（不依赖仓库/脚本，任何机器都能跑，路径指向你本地 JSON 即可）：

```bash
# 校验（dry_run=true 只看结果不写入）
curl -fsS -X POST "$CS_AGENT_BASE_URL/api/enterprises/data" \
  -H "X-API-Key: $CS_AGENT_API_KEY" \
  -F "dry_run=true" -F "json_file=@/path/to/你的文件.json;type=application/json"

# 正式发布（dry_run=false 真正写入）
curl -fsS -X POST "$CS_AGENT_BASE_URL/api/enterprises/data" \
  -H "X-API-Key: $CS_AGENT_API_KEY" \
  -F "dry_run=false" -F "json_file=@/path/to/你的文件.json;type=application/json"
```

> 注意：`json_file=@` 后面跟的是**你本地 JSON 文件的真实路径**，不是固定路径。上面的 `app/data/enterprises.json` 只是 build 脚本的默认输出位置。

### 3.3 企业数据字段校验规则

每条记录必须含这些字段，否则校验失败：

```text
id  city  name  themes  visit_experience  sharing_topics
core_value  knowledge_points  pain_points
```

约束：
- 顶层是 JSON 数组
- `id` 必须是唯一整数
- `themes` 必须是字符串列表

**完整 JSON 样例（顶层是数组，每条是一个企业对象）：**

```json
[
  {
    "id": 1,
    "city": "西安",
    "name": "西安比亚迪",
    "themes": ["智能制造", "数字化转型"],
    "visit_experience": "参观新能源整车生产线与展厅",
    "sharing_topics": "精益生产与智能制造实践",
    "core_value": "对标头部车企的产线管理与数字化",
    "knowledge_points": "了解整车制造流程、自动化产线",
    "pain_points": "解决制造业降本增效、产线升级的痛点"
  },
  {
    "id": 2,
    "city": "深圳",
    "name": "华为松山湖",
    "themes": ["ICT", "研发管理"],
    "visit_experience": "参访研发基地",
    "sharing_topics": "研发流程与组织管理",
    "core_value": "学习头部科技企业的研发管理体系",
    "knowledge_points": "IPD 流程、研发组织设计",
    "pain_points": "研发效率低、跨部门协同难"
  }
]
```

> 从 Excel build 出来的 `app/data/enterprises.json` 就是这种结构，可直接当样例参考。

### 3.4 验证企业数据已生效（必做）

```bash
curl -fsS -H "X-API-Key: $CS_AGENT_API_KEY" \
  "$CS_AGENT_BASE_URL/api/enterprises/data" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print('企业总数:', d['count'])"
```

**判定生效：`count` 等于你 Excel 里的有效行数；且用新企业名能搜到。**

---

## 4. 纯 curl 直调速查（不依赖仓库/脚本）

```bash
# 上传单张图
curl -fsS -X POST "$CS_AGENT_BASE_URL/api/assets/image" \
  -H "X-API-Key: $CS_AGENT_API_KEY" \
  -F "category=16陕西" -F "image_name=名.png" -F "image_file=@./名.png;type=image/png"

# 搜图（验证）
curl -fsS -G "$CS_AGENT_BASE_URL/api/assets/search" \
  -H "X-API-Key: $CS_AGENT_API_KEY" --data-urlencode "query=企业名"

# 资产统计
curl -fsS -H "X-API-Key: $CS_AGENT_API_KEY" "$CS_AGENT_BASE_URL/api/assets/stats"

# 企业数据：dry-run 校验
curl -fsS -X POST "$CS_AGENT_BASE_URL/api/enterprises/data" \
  -H "X-API-Key: $CS_AGENT_API_KEY" \
  -F "dry_run=true" -F "json_file=@app/data/enterprises.json;type=application/json"

# 企业数据：正式发布
curl -fsS -X POST "$CS_AGENT_BASE_URL/api/enterprises/data" \
  -H "X-API-Key: $CS_AGENT_API_KEY" \
  -F "dry_run=false" -F "json_file=@app/data/enterprises.json;type=application/json"

# 读当前企业总数（验证）
curl -fsS -H "X-API-Key: $CS_AGENT_API_KEY" "$CS_AGENT_BASE_URL/api/enterprises/data"
```

---

## 5. 上传后的最终验收清单

完成上传后，逐条确认：

- [ ] 图片：`search_assets.sh "企业名"` 能搜到刚传的 `asset_id`，`count >= 1`
- [ ] 企业数据：`GET /api/enterprises/data` 的 `count` 正确
- [ ] 用真实微信给公众号发一句「XX 城市有哪些企业」，Agent 能答出刚更新的企业
- [ ] 让 Agent 发该企业的方案图，能收到图片

---

## 6. 常见坑（务必看）

1. **只传图没写本地资产库**：历史上最常翻车。批量脚本 `batch_image_operations.py` 会同时写微信素材库 + 本地资产库；但如果你只用 `/api/visit-image`（微信素材）而没调 `/api/assets/image`，Agent 发图时搜不到。**让 Agent 发图，只依赖 `/api/assets/image` 这一路。**
2. **同名不同后缀遮蔽**：`联想.jpg` 和 `联想.png` 会生成相同 `asset_id`，更新可能发旧图。用 `/api/assets/image` 上传时会自动删同目录同名不同后缀的旧图。
3. **`asset_id` 不含后缀**：删除/查询时要写 `visit_image:16陕西:西安比亚迪（展厅）`，不是带 `.png` 的完整名。
4. **企业数据改了仓库里的 JSON 没用**：服务读的是服务器运行时路径 `/data/cs-agent-data/enterprises.json`，必须走 `publish`（HTTP API），不能只 `git pull`。
5. **上传企业数据不用重启**：服务每次请求热加载 JSON。
6. **Excel 文件名/工作表名/列顺序**：文件名 `2026游学资源表.xlsx`、工作表「标杆企业」、列顺序按第 3.1 节，任何一处对不上 build 脚本就解析错。
