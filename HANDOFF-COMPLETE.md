# CS-Agent 项目完整接手文档

> 版本：2026-12-19 ｜ 面向：从零接手本项目的工程师 / Agent
> 阅读顺序：1 概览 → 2 账号与密钥 → 3 部署 → 4 代码 → 5 运行时数据 → 6 三大维护工作流 → 7 已知问题 → 8 运维速查
> 配套：`HANDOFF-TODO.md`（交接待办清单，逐项勾选执行）

---

## 1. 项目概览

| 项 | 值 |
|---|---|
| 项目名 | 「标杆探学」AI 客服 Agent（公众号 + 微信客服双渠道） |
| 业务 | 标杆企业参访 / 游学方案咨询，AI 顾问对接客户、发方案图、导流人工成交 |
| 技术栈 | Python 3.10 / FastAPI / pydantic-ai（OpenAI 兼容协议）/ uvicorn / SQLite |
| 大模型 | MiniMax-M3.1-Flash（思考档位 `low`），OpenAI 兼容 `/chat/completions` |
| 语音识别 | 阿里云百炼 DashScope `qwen3-asr-flash`（仅微信客服渠道兜底） |
| 核心能力 | 企业库检索、方案图发送、老板微信二维码导流、内部群通知（飞书/企微） |

---

## 2. 账号与密钥（handoff 的重中之重）

### 2.1 第三方账号清单

| 账号 | 用途 | 关键标识 | 交接时需转移 |
|---|---|---|---|
| GitHub | 代码仓库 | 仓库 `Alfie0520/CS-Agent`，本地走 SSH，服务器走 HTTPS | 转移 owner / 加协作者 |
| 微信公众平台 | 公众号渠道 | AppID `wxada5d3f5…`（正式号，见 2.2） | 管理员权限 / 扫码 |
| 企业微信管理后台 | 微信客服（KF）渠道 | CorpID `wwa9e42bd2be07bea7`，客服账号 `wkEyNTDQAAfevxGVa…` | 管理员 / 自建应用 Secret |
| MiniMax 开放平台 | LLM | 模型 `MiniMax-M3.1-Flash` | API Key + 账户余额 |
| 阿里云百炼 DashScope | 语音识别 ASR | 模型 `qwen3-asr-flash` | API Key |
| 腾讯云 | 服务器 + 域名托管 | 轻量应用服务器（香港）`43.129.183.181` | 控制台账号 |
| 飞书 / 企业微信群机器人 | 内部通知 | 飞书 webhook 已配；企微 keyword 已配 | webhook 地址 |

> 域名 `bgtx.work` 未 ICP 备案（服务器在境外无法备案），这是历史遗留约束，见第 7 节。

### 2.2 密钥清单（存在服务器 `/opt/CS-Agent/.env`）

`.env` 是唯一密钥真源，**不入 git**。键名如下（交接时整份 `.env` 同步给接手人，不要逐个贴到聊天里）：

```
WECHAT_APP_ID / WECHAT_APP_SECRET / WECHAT_TOKEN / WECHAT_ENCODING_AES_KEY   # 公众号
MINIMAX_API_KEY / MINIMAX_BASE_URL / MINIMAX_MODEL / MINIMAX_REASONING_EFFORT # LLM
ASR_API_KEY / ASR_BASE_URL / ASR_MODEL / ASR_LANGUAGE                        # 语音识别
VISIT_IMAGE_API_KEY        # 维护 API 的 X-API-Key（发数据/传图都要用）
WECHAT_QR_CODE_MEDIA_ID / WECHAT_QR_CODE_ASSET_ID   # 老板微信二维码
KF_ENABLED / KF_CORP_ID / KF_SECRET / KF_TOKEN / KF_ENCODING_AES_KEY / KF_OPEN_KFID  # 微信客服
FEISHU_BOT_WEBHOOK_URL / WEWORK_BOT_KEYWORD / WEWORK_BOT_WEBHOOK_URL        # 内部通知
MENU_API_KEY / WECHAT_MENU_AUTO_CREATE_ON_STARTUP / WECHAT_MENU_FILE_PATH    # 菜单
PORT / LOG_LEVEL / SESSION_DB_PATH / SESSION_TTL / 若干 *_PATH               # 运行参数
```

**当前线上关键值（已核查）：**

| 键 | 值 |
|---|---|
| `MINIMAX_MODEL` | `MiniMax-M3.1-Flash` |
| `MINIMAX_REASONING_EFFORT` | `low` |
| `MINIMAX_BASE_URL` | `https://api.minimaxi.com/v1` |
| `KF_ENABLED` | `true` |
| `ASR_API_KEY` | 已配置（百炼 `sk-…`） |

### 2.3 服务器 SSH

- 主机：`43.129.183.181`，用户 `ubuntu`，root 需 `sudo`
- 密码明文存在 `scripts/WORKFLOW.md` 与 `HANDOVER.md`（**安全债，交接后必须改密并从文档移除**，见 TODO）

---

## 3. 部署信息

| 项 | 值 |
|---|---|
| 服务器 | 腾讯云轻量（香港）`43.129.183.181`，Ubuntu，2C2G |
| 域名 | `bgtx.work`（`www.bgtx.work`） |
| 代码路径 | `/opt/CS-Agent`（git 仓库，branch `main`，服务器远端用 HTTPS） |
| Python 环境 | `/opt/CS-Agent/.venv` |
| 进程 | systemd `cs-agent.service`，uvicorn 监听 `127.0.0.1:8000`，以 **root** 运行 |
| 反向代理 | nginx：`/wx` `/kf` `/api` `/admin` → `127.0.0.1:8000`；443 用 Let's Encrypt（certbot 自动续期） |
| 依赖 | `requirements.txt`（注意 FastAPI Form 需 `python-multipart`） |

### 3.1 服务管理

```bash
sudo systemctl status cs-agent
sudo systemctl restart cs-agent
sudo journalctl -u cs-agent -n 100 --no-pager
sudo journalctl -u cs-agent -f                # 实时日志
sudo tail -f /var/log/nginx/access.log        # 入站请求（判断微信是否推送）
```

### 3.2 代码发布流程

```bash
# 本地
git add <文件> && git commit -m "..." && git push origin main

# 服务器
ssh ubuntu@43.129.183.181
cd /opt/CS-Agent && git pull
sudo systemctl restart cs-agent
```

> **铁律：更新企业数据 / 图片 / 素材**不要**重启服务、不要 `git pull`**（走 HTTP API，见第 6 节）。重启只用于**代码或 `.env` 变更**。

---

## 4. 代码架构

```
app/
├── main.py             # FastAPI 入口：/wx /kf /api/visit-image /api/menu /admin/menu
├── config.py           # pydantic-settings，读 .env（启动时加载，改后需重启）
├── channel/            # 渠道适配：base / official_account(公众号) / kf(微信客服)
├── handler/            # 分发：router / message_handler / event_handler / kf_router
├── agent/              # llm_agent(pydantic-ai Agent+工具) / session_store(SQLite 历史)
├── assets/             # 资产库：index / router(管理API) / delivery(发送+缓存) / image_processing
├── asr/                # 阿里云百炼 Qwen3-ASR：client + audio(ffmpeg 转码)
├── wechat_api/         # 公众号 API：client / token_manager / customer_message / media / material / menu
├── kf_api/             # 微信客服 API：client / token_manager / sync / messaging / media / crypto
├── enterprise_api.py   # /api/enterprises/data
├── enterprise_data.py  # 企业库运行时读写（每次请求热加载 JSON）
├── visit_image_api.py  # /api/visit-image（微信素材库增删改）
├── media_index.py      # /data/media_index.json 读写
├── notification/       # 企微/飞书群机器人通知
└── prompts/            # base_role.md（角色话术）+ strict_rules.md（硬规则）
```

### 4.1 Agent 工具一览

| 工具 | 作用 |
|---|---|
| `query_enterprises_overview` / `get_enterprise_detail` / `list_visit_schemes` / `search_visit_scheme` | 检索企业库/方案 |
| `search_assets` / `send_asset` / `send_visit_scheme_assets` | 搜图 / 发图（跨渠道） |
| `send_wechat_qr_code` / `get_wechat_qr_code` | 发老板微信二维码 |
| `notify_colleague` | 内部群通知（飞书/企微） |
| `push_message` / `push_image` | 发纯文本 / 发图（旧接口） |
| `get_user_info` / `list_published_articles` / `get_article_detail` | 用户信息 / 已发布图文 |

### 4.2 提示词（知识库的"大脑"，改这里改行为）

- `app/prompts/base_role.md`：角色设定、话术、场景策略
- `app/prompts/strict_rules.md`：硬规则（工具调用前置、发图规则、业务红线、纯文本输出格式）

> 提示词是**代码文件**，在 `_build_pydantic_agent()` 里模块加载时读取。改提示词 = 改代码 → 走 git 发布 + 重启，**不是**走数据 API。

---

## 5. 运行时数据（与代码仓库分离，最易翻车）

| 数据 | 仓库位置 | **服务实际读取位置** | 更新方式 |
|---|---|---|---|
| 企业库 | `app/data/enterprises.json` | `/data/cs-agent-data/enterprises.json` | `POST /api/enterprises/data` |
| 本地图片资产 | 无（二进制不进仓库） | `/data/cs-agent-assets/images/` + `asset_index.json` | `/api/assets/image` 或 rsync + `/api/assets/rescan` |
| 微信素材索引 | `media_index_example.json`（示例） | `/data/media_index.json` | `/api/visit-image` 或运维脚本 |
| 对话历史 | 无 | `/data/sessions.db`（SQLite） | 自动 |
| 发送缓存 | 无 | `/data/cs-agent-assets/delivery_cache.json` | 自动（带 `expires_at`） |

**当前线上数据量（已核查）：** 企业 425 家、本地资产 424 张、微信素材索引 419 条。

> **铁律**：改仓库里的 `app/data/enterprises.json` 只是改源码，服务读不到。必须走 API 发布到 `/data/cs-agent-data/`。

### 5.1 两类"资产"不要混淆

1. **微信永久素材库** → `/data/media_index.json`（公众号素材管理用，记录 `media_id`）
2. **本地资产库** → `/data/cs-agent-assets/asset_index.json`（**Agent 发图实际查的是这个**）

`asset_id` 格式：`visit_image:<category>:<文件名主干>`（不含后缀）。
Agent 只接触 `asset_id`，看不到服务器路径。

---

## 6. 三大维护工作流

### 6.0 接手人最小操作路径（无需 GitHub / SSH / 改代码）

> 如果接手人**只做两件事**——上传图片、更新企业探学方案数据，让客服 agent 用上——
> 那完全不需要 GitHub 账号、不需要 SSH、不需要碰代码。只需一个 API Key。

**一次性前提：拿到 API Key**（交接时通过安全渠道给你，本地保存，不要贴文档/聊天）

```bash
export CS_AGENT_BASE_URL="https://bgtx.work"
export CS_AGENT_API_KEY="<交接给你的 VISIT_IMAGE_API_KEY 值>"
```

**日常两件事（agent 均立即生效，无需重启）：**

① 上传/替换一张方案图

```bash
agent_maintenance/scripts/upload_image.sh "16陕西" "西安比亚迪（展厅）.png" "./西安比亚迪（展厅）.png"
# 验证能搜到（count >= 1 才对）
agent_maintenance/scripts/search_assets.sh "比亚迪" "西安"
```

> 这一步写的是「本地资产库」（`/api/assets/image`），**客服 agent 发图查的就是它**，所以这一步就够让 agent 用上新图。无需 SSH、无需 GitHub。

② 更新企业探学方案数据

```bash
./agent_maintenance/scripts/update_enterprises.sh scripts/enterprise_db/data/2026游学资源表.xlsx
```

> build（Excel→JSON）需要本地装 Python + openpyxl；发布走 curl，无需 SSH。

**底层 curl 直调（不依赖脚本，任何系统都行）：**

```bash
# 传图
curl -fsS -X POST "$CS_AGENT_BASE_URL/api/assets/image" \
  -H "X-API-Key: $CS_AGENT_API_KEY" \
  -F "category=16陕西" \
  -F "image_name=西安比亚迪（展厅）.png" \
  -F "image_file=@./西安比亚迪（展厅）.png;type=image/png"

# 更新企业数据（dry_run 先校验）
curl -fsS -X POST "$CS_AGENT_BASE_URL/api/enterprises/data" \
  -H "X-API-Key: $CS_AGENT_API_KEY" \
  -F "dry_run=true" \
  -F "json_file=@app/data/enterprises.json;type=application/json"
```

**两种操作方式对比：**

| 方式 | 现状 | 适用 |
|---|---|---|
| 命令行 | 现成脚本 `upload_image.sh` / `update_enterprises.sh`，纯 curl 无 SSH | 技术接手人 |
| 网页 | 目前仅有 `/admin/menu`（菜单管理页）；图片/企业数据上传**暂无网页** | 需开发一个极简上传页 |

> ⚠️ 若接手人还要更新「公众号侧」微信永久素材（菜单/图文引用的图），才需要额外调 `/api/visit-image`（`batch_image_operations.py` 会同时写微信素材库 + 本地资产库）。仅让 agent 发图，用不到这一步。

### 6.1 图片上传（上传到哪、怎么传）

**两处都要写，Agent 才能搜到图：** ① 微信永久素材库（`media_index.json`）② 本地资产库（`asset_index.json`）。

#### 方式 A：批量（推荐，业务方更新一批图时用）

```bash
# 1) 把图放进 scripts/image_ops/data/images/<category>/ 子目录
#    子目录名 = category（如 16陕西、广东-深圳、02上海）
# 2) 生成操作草稿（会自动对账服务器，区分 create/update/stale）
python3 scripts/image_ops/batch_image_operations.py plan
# 3) 检查
python3 scripts/image_ops/batch_image_operations.py show
# 4) 执行（压缩到 200KB 内 → 写微信素材 + 写本地资产 → 归档到 data/processed/）
python3 scripts/image_ops/batch_image_operations.py run
```

> `plan` 会扫 `images/` 全量对账。执行成功的图会自动归档到 `data/processed/<时间戳>/`，否则下一批会重复上传。

#### 方式 B：单张上传/替换

```bash
export CS_AGENT_BASE_URL="https://bgtx.work"
export CS_AGENT_API_KEY="$(ssh ubuntu@43.129.183.181 "grep '^VISIT_IMAGE_API_KEY=' /opt/CS-Agent/.env | cut -d= -f2-")"
agent_maintenance/scripts/upload_image.sh "16陕西" "西安比亚迪（展厅）.png" "./西安比亚迪（展厅）.png"
```

> 注意：`upload_image.sh` 只写**本地资产库**（`/api/assets/image`）。若要同时进微信永久素材库，需另调 `/api/visit-image`。

#### 方式 C：全量 rsync 同步（慎用）

```bash
agent_maintenance/scripts/sync_images.sh ./visit-images ubuntu@43.129.183.181
```

> 用 `rsync --delete`，会让服务器图片目录与本地完全一致，**误删风险高**，只做全量重建用。

#### 上传后的验证（不要跳过）

```bash
agent_maintenance/scripts/search_assets.sh "比亚迪" "西安"   # count >= 1 才对
```

**历史翻车点**：只写了微信素材库、漏写本地资产库，导致 Agent 查不到新图。若发现漏同步，用 `restore_assets.sh` 全量重灌本地资产库。

### 6.2 企业知识库维护（改数据，不重启）

```bash
# 前置：业务方把 Excel 放到 scripts/enterprise_db/data/2026游学资源表.xlsx（文件名严格匹配）
export CS_AGENT_BASE_URL="https://bgtx.work"
export CS_AGENT_API_KEY="$(ssh ubuntu@43.129.183.181 "grep '^VISIT_IMAGE_API_KEY=' /opt/CS-Agent/.env | cut -d= -f2-")"

# 一行搞定：build(Excel→JSON) → validate(dry-run) → publish(写运行时)
./agent_maintenance/scripts/update_enterprises.sh scripts/enterprise_db/data/2026游学资源表.xlsx
```

或分步：`build_enterprise_db.py` → `validate_enterprises.sh` → `publish_enterprises.sh`。

企业 JSON 必需字段（每行）：`id, city, name, themes, visit_experience, sharing_topics, core_value, knowledge_points, pain_points`。`id` 唯一整数，`themes` 为字符串列表。

> 服务每次请求都热加载企业 JSON（见 `enterprise_data.py`），所以发布后**无需重启**。

### 6.3 提示词维护（改行为，走代码发布）

编辑 `app/prompts/base_role.md` / `strict_rules.md` → `git commit && git push` → 服务器 `git pull && systemctl restart cs-agent`。

---

## 7. 已知问题与遗留事项

1. **微信客服（KF）渠道**：历史上曾因自建应用被删导致回调中断（`95011/48002`）。**当前状态待验证**——近期日志显示 `KF access token refreshed` 已恢复 200 OK，但端到端收发未复测。接手后先跑一遍 2.6 节验证。
2. **域名未备案**：`bgtx.work` 无 ICP 备案（服务器在境外）。若企微要求可信域名/可信 IP，会卡在「备案主体校验」死结（详见旧 `HANDOVER.md` 第 2 节）。
3. **安全债（交接时一并处理）**：
   - ~~`scripts/WORKFLOW.md`、`HANDOVER.md` 含明文服务器密码与 API Key~~ → 已于 2026-12-19 移除
   - ~~`scripts/image_ops/batch_image_operations.py` 硬编码了 `REMOTE_API_KEY`~~ → 已改为读环境变量
   - ~~服务器 SSH 密码需更换~~ → 已于 2026-12-19 更换（新密码存本地，见 `.env` 交接）
   - `/opt/CS-Agent` 残留 `.env.bak.*`、`nohup.out`、`.cs-agent.pid` → 已清理
   - `.DS_Store` 未进 `.gitignore` → 已加入
4. **`docs/bugs.md`** 有一批未修项（公开 `/test` 后门、dedup 字典、httpx 客户端竞态等），接手后按优先级评估，不要顺手大面积重构。
5. **`/wx` POST 未校验签名**（仅公众号渠道存在伪造风险，交接文档阶段二已标记为 Critical 未完成）。

---

## 8. 运维速查

```bash
# 服务
sudo systemctl status cs-agent && sudo systemctl restart cs-agent
sudo journalctl -u cs-agent -n 100 --no-pager

# 运行时数据核对（服务器上）
sudo python3 -c "import json;print(len(json.load(open('/data/cs-agent-data/enterprises.json'))))"   # 企业
sudo python3 -c "import json;print(len(json.load(open('/data/cs-agent-assets/asset_index.json'))))" # 本地资产
sudo python3 -c "import json;print(len(json.load(open('/data/media_index.json'))))"                  # 微信素材

# 健康检查（页面/接口层）
curl -sk https://bgtx.work/api/assets/stats -H "X-API-Key: $CS_AGENT_API_KEY"

# 本地测试（38 条用例）
python3 -m pytest tests -q
```

### HTTP 管理接口（全部需 `X-API-Key: VISIT_IMAGE_API_KEY`）

- 企业库：`GET/POST /api/enterprises/data`
- 资产：`GET /api/assets`、`/api/assets/search`、`/api/assets/stats`、`GET|DELETE /api/assets/{asset_id}`、`POST /api/assets/image`、`POST /api/assets/rescan`
- 微信素材：`POST /api/visit-image`（`operation=create|update|delete`）
- 菜单：`GET/POST /api/menu`，页面 `/admin/menu`

完整 API 见 `agent_maintenance/API.md`。

---

## 9. 严禁事项

- 更新企业数据/图片/素材时**不要重启服务、不要 git pull**
- 不要手改服务器 `/data/*.json`（走 API，保证原子写 + 索引重扫）
- 不要把 `.env` 值、`VISIT_IMAGE_API_KEY`、服务器密码贴进聊天/文档/工单
- 不要用 `sync_images.sh`（`rsync --delete`）做小批量更新
- 不要在未确认 `asset_id` 前执行删除
