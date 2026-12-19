# CS-Agent 接手说明（Handover）

> 最后更新：2026-10-28
> 面向：完全没有上下文、需要独立接手本项目的工程师 / Agent
> 读法建议：先读第 1、2 节（现状 + 当前事故），再按需读后面章节。不要依赖任何聊天记录。

---

## 1. 一页速览

| 项 | 值 |
|---|---|
| 项目 | 微信「标杆探学」AI 客服 Agent（公众号 + 微信客服双渠道） |
| 技术栈 | Python 3.10 / FastAPI / pydantic-ai（OpenAI 兼容协议）/ uvicorn |
| 生产服务器 | 腾讯云轻量（香港），公网 `43.129.183.181`，Ubuntu，2C2G |
| 域名 | `bgtx.work`（**未 ICP 备案**，服务器在境外，无法备案） |
| 代码路径（服务器） | `/opt/CS-Agent`（git 仓库，branch `main`） |
| Python 环境 | `/opt/CS-Agent/.venv` |
| 进程 | systemd `cs-agent.service`，uvicorn 监听 `127.0.0.1:8000` |
| 反向代理 | nginx：`/wx` `/kf` `/api` `/admin` → 127.0.0.1:8000；443 用 Let's Encrypt 证书 |
| 运行时数据 | `/data/cs-agent-data/`（企业库）、`/data/cs-agent-assets/`（图片资产）、`/data/media_index.json`（微信素材索引）、`/data/sessions.db`（对话历史） |
| 当前线上数据量 | 企业 425 家、本地资产 424 张、微信素材索引 419 条 |
| 本地仓库 HEAD | `2534680 data: 更新游学资源表至 425 家` |
| 远端 | `git@github.com:Alfie0520/CS-Agent.git`（本地走 SSH；服务器上仍配的是 HTTPS） |
| 服务启动时间 | 2026-10-28 00:55:52 CST（本次为加载新代码 + 新 KF Secret 而重启） |
| 线上状态 | **公众号渠道正常；微信客服（KF）渠道自 2026-10-21 13:31 起中断，尚未恢复** |

---

## 2. 当前事故：微信客服渠道中断（最高优先级）

### 2.1 现象

- 客户通过「微信客服链接」发消息，Agent 不回复
- 服务器侧表现：`POST /kf` 回调从 2026-10-21 13:31:49 之后**归零**（nginx 日志可证）
- 调用 KF API 报错演进：
  - 最初：`95011 已在企业微信使用微信客服`
  - 换新 Secret 后：`48002 api forbidden`

### 2.2 根因（已定位）

1. **负责管理客服账号的自建应用被删除**：企业微信后台 → 应用管理 → 微信客服 → “In-house development” 页面显示 **“No custom apps available for managing customer service accounts”**；自建分组里只剩「消息推送」（群机器人，与本项目无关）。
2. 该应用被删后，微信客服 API 调用权限、回调配置、可信 IP 一并失效 → 消息不再推送、API 全报错。
3. 客服账号的接待方式被改成 **Bot + CSR**（企微自带机器人 + 人工客服，接待人「江慧晶」，Bot 知识库配了 10 组问答）→ 消息进了企微工作台，不进我们的回调。
4. 同一时期第三方客服应用 **智齿智客** 出现在企业微信「Third-party」应用列表中，时间点吻合，属于高度可疑的触发源。

### 2.3 已做过的处置（避免重复操作）

- 已新建自建应用 **`CS-Agent`，AgentId = 1000007**
- 新 Secret 已写入服务器 `/opt/CS-Agent/.env` 的 `KF_SECRET`，`.env` 备份为 `/opt/CS-Agent/.env.bak.20261028-005506`
- 服务已重启（2026-10-28 00:55:52），`KF_ENABLED=true` 生效，**新代码已上线**（含语音识别、资产遮蔽修复）
- 已确认服务端 `/kf` 验签/解密逻辑正常：用真实 Token/AESKey/CorpID 构造 echostr 请求，返回 MATCH
- 已验证 80 端口 `/kf` 可访问（返回 422 = 缺参数，属正常）

### 2.4 卡点（下一步必须由人操作）

企微要求：**自建应用必须先配置「可信 IP」，才能加入「Apps that can call APIs」白名单**。
而配置可信 IP 的前置条件二选一：

- 可信域名（要求 **ICP 备案主体 = 当前企业**）
- 接收消息服务器 URL（同样触发域名备案主体校验）

实际测试结果：
- 填 `https://bgtx.work/kf` → `Domain entity verification failed. Configure a domain name whose filing entity is the same as or related to the current company entity.`
- 填 `http://43.129.183.181/kf` → 同样失败（IP 不通过）

**死结**：域名要备案 → 备案要中国境内服务器 → 我们的服务器在香港，腾讯云直接拒绝（`IP非中国境内服务器...无法用于备案`）。

### 2.5 两条恢复路径

**路径 A（推荐，零成本）：提企微工单恢复原应用**

工单入口：企业微信管理后台 → 帮助与反馈 → 提交工单 → 微信客服。
工单要点：

```
企业ID：wwa9e42bd2be07bea7
客服账号 open_kfid：wkEyNTDQAAfevxGVak25N4dYuoLNdsaw
现象：自 2026-10-21 13:31 起 KF 回调中断；API 返回 95011/48002；
      原管理客服账号的自建应用已从应用列表消失（疑似被删除）；
      新建应用无法配置可信 IP（域名未备案 + 服务器在境外）。
诉求：恢复原自建应用及可信 IP（原调用 IP 43.129.183.181），
      或告知该场景下合法启用微信客服 API 的方式。
```

**路径 B（成本可控，周期 2-4 周）：买境内服务器 + 备案**

1. 买一台腾讯云**中国境内**轻量（备案要求包月 ≥ 3 个月）
2. 用这台机器给 `bgtx.work` 做 ICP 备案（注意：`.work` 后缀不一定在工信部批复名单内，提交时会校验；不行就换 `.com/.cn`）
3. 备案通过后，域名**可以重新解析回香港这台机器**（备案只校验域名与主体，不强制解析到境内）
4. 再回企微配置：可信域名 / 接收消息 URL / 可信 IP / API 白名单 / 接待方式切回 API

### 2.6 恢复后要做的验证

1. 企微后台：客服账号 Reception Mode 里能选回 API 接待（不再是 Bot + CSR / CSR only）
2. 服务器调用 `/cgi-bin/kf/account/list` 返回 `errcode=0`
3. 用真实微信给客服链接发一条消息，日志按顺序出现：
   `POST /kf` → `KF dispatch` → `KF received: type=text` → `asset_delivery`/发送结果
4. 让客户发一条语音，确认 `voice transcribed channel=kf`

### 2.7 止血建议（业务侧）

公众号渠道全程正常。可在客服账号欢迎语、对外物料里临时引导客户去公众号提问；公众号回调一直在线。

---

## 3. 部署信息

### 3.1 服务器与访问

- IP：`43.129.183.181`，用户 `ubuntu`
- SSH 认证：使用 SSH 密钥或环境变量 `CS_AGENT_SSH_PASSWORD`（原明文密码已于 2026-12-19 更换并移除）
- 服务器时区 CST；机器已连续运行 262 天

### 3.2 systemd

`/etc/systemd/system/cs-agent.service`：

```ini
[Unit]
Description=CS-Agent WeChat Service
After=network.target
StartLimitIntervalSec=300
StartLimitBurst=5

[Service]
Type=simple
User=root
WorkingDirectory=/opt/CS-Agent
Environment=PATH=/opt/CS-Agent/.venv/bin:/usr/bin
ExecStartPre=/bin/bash -c 'if ss -lntp | grep -q ":8000 "; then echo "[cs-agent] port 8000 already in use"; exit 1; fi'
ExecStart=/opt/CS-Agent/.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000
Restart=on-failure
RestartSec=5
TimeoutStopSec=20
KillMode=mixed

[Install]
WantedBy=multi-user.target
```

注意：服务以 **root** 运行，`/data` 下大量文件属主也是 root；`ubuntu` 用户写 `/data` 需要 sudo。

### 3.3 nginx

`/etc/nginx/sites-enabled/cs-agent`：

- 443 + 80，`server_name bgtx.work www.bgtx.work`
- 证书：`/etc/letsencrypt/live/bgtx.work/fullchain.pem`（certbot 自动续期，`/etc/cron.d/certbot`）
- 反代路径：`/wx`、`/kf`、`/api`、`/admin` → `http://127.0.0.1:8000`
- 因为证书是给域名的，**用 IP 走 HTTPS 会证书告警**；脚本里统一 `verify=False`

### 3.4 发布流程

```bash
# 本地
git add <具体文件> && git commit -m "..." && git push origin main

# 服务器
ssh ubuntu@43.129.183.181
cd /opt/CS-Agent && git pull
sudo systemctl restart cs-agent
sudo systemctl status cs-agent
```

**注意**：多数业务数据更新**不需要发版、不需要重启**（见第 5 节）。重启只用于代码或 `.env` 变更。

### 3.5 日志

```bash
sudo journalctl -u cs-agent -f                 # 应用实时日志
sudo journalctl -u cs-agent --since "1 hour ago" | grep -E "KF|asset_delivery|Errcode"
sudo tail -f /var/log/nginx/access.log         # 入站请求（判断微信是否推送）
```

### 3.6 服务器上的未跟踪残留（建议清理，但别误删）

`/opt/CS-Agent` 下存在：`.cs-agent.pid`、`.env.bak.20260918010016`、`.env.bak.20261028-005506`、`app/data/enterprises.json.bak`、`nohup.out`。
`/data` 下存在：`media_index.json.bak-20261023-022750`、`media_index.json.save`、`sessions.db`。

---

## 4. 代码架构

### 4.1 目录

```
app/
├── main.py            # FastAPI 入口：/wx、/kf、/api/visit-image、/api/menu、/admin/menu
├── config.py          # pydantic-settings，读 .env
├── channel/           # 渠道适配器：base.py(协议) / official_account.py / kf.py
├── handler/           # 消息分发：router.py / message_handler.py / event_handler.py / kf_router.py
├── agent/             # llm_agent.py（pydantic-ai Agent + 工具）/ session_store.py（SQLite 历史）
├── assets/            # 资产库：index.py(索引) / router.py(管理API) / delivery.py(发送+缓存) / image_processing.py
├── asr/               # 阿里云百炼 Qwen3-ASR：client.py + audio.py(ffmpeg 转码)
├── wechat_api/        # 公众号 API：client / token_manager / customer_message / media / material / menu
├── kf_api/            # 微信客服 API：client / token_manager / sync / messaging / media / crypto
├── enterprise_api.py  # /api/enterprises/data
├── enterprise_data.py # 企业库运行时读写
├── visit_image_api.py # /api/visit-image（微信素材库增删改）
├── media_index.py     # /data/media_index.json 读写
├── notification/      # 企微/飞书群机器人通知
└── prompts/           # base_role.md（角色与话术）+ strict_rules.md（硬规则）
```

### 4.2 公众号渠道（official_account）

1. 微信 POST `https://<host>/wx`（XML，明文模式）
2. `app/main.py` 校验签名 → `parse_xml` → 立即返回 `success`（或转人工 XML）
3. `BackgroundTasks` 异步：`handler/router.py` → `message_handler.py` → `LLMAgent`
4. Agent 通过「客服消息接口」回复（先拿 access_token，再发消息）
5. 语音：微信若在 XML 里下发 `<Recognition>`，直接当文本用（零成本）；没有则下载语音 → ffmpeg 转 mp3 → 百炼 ASR

### 4.3 微信客服渠道（kf）

1. 企微把消息事件推到 `https://<host>/kf`（加密 XML：msg_signature + AES）
2. `app/main.py` 解密 → 异步 `kf_dispatch()`
3. `kf_dispatch()` 调 `sync_msg` 拉取消息（游标 token），逐条解析 `text` / `voice` / `enter_session`
4. 与公众号共用 `message_handler` + `LLMAgent`，只是 `ChannelAdapter` 不同（发送走 `kf/send_msg`）
5. 可选：`KF_AUTO_TRANSITION_ENABLED=true` 时自动把会话状态切到「智能助手接待」

### 4.4 Agent 与工具

模型：MiniMax（OpenAI 兼容），配置项 `MINIMAX_API_KEY/BASE_URL/MODEL`。
系统提示词 = `app/prompts/base_role.md` + `strict_rules.md`，在 `_build_pydantic_agent()` 里拼装。
工具通过 `@_pydantic_agent.tool` 注册，工具名 = 函数名：

| 工具 | 作用 |
|---|---|
| `get_user_info` | 查公众号用户关注信息/备注/标签 |
| `get_visit_scheme_overview` | 游学方案总览（按城市/主题统计） |
| `list_visit_schemes` | 列方案（可按 category 过滤） |
| `query_enterprises_overview` | 按城市/关键词/主题检索企业库 |
| `get_enterprise_detail` | 单个企业的参访价值、痛点、知识点 |
| `search_visit_scheme` | 搜索参访方案（query + category） |
| `search_assets` | 搜索本地图片资产（返回 asset_id） |
| `send_asset` | 按 asset_id 发图（跨渠道，自动上传临时素材 + 缓存） |
| `send_visit_scheme_assets` | 按企业名批量发方案图（最常用） |
| `push_image` | 按 media_id 发图（旧接口，仍保留） |
| `push_message` | 发纯文本（长度受微信 2048 限制） |
| `send_wechat_qr_code` / `get_wechat_qr_code` | 发老板微信二维码 |
| `notify_colleague` | 内部群机器人通知（企微/飞书） |
| `list_published_articles` / `get_article_detail` | 公众号已发布图文查询 |

对话历史：SQLite `/data/sessions.db`（`SESSION_TTL=0` 默认永不过期）。

### 4.5 资产体系（容易踩坑的部分）

- 本地资产根：`/data/cs-agent-assets/images/<category>/<文件名>`
- 索引：`/data/cs-agent-assets/asset_index.json`，`asset_id = visit_image:<category>:<文件名主干>`（**不含后缀**）
- 发送缓存：`/data/cs-agent-assets/delivery_cache.json`，按 `asset_id + sha256 + channel` 命中，命中后复用临时 `media_id`
- 微信侧另有一份 `media_index.json`（永久素材 `media_id`），用于公众号素材库；**它不等于本地资产索引**
- 目标尺寸策略：压缩到 200KB 以内（逐级缩尺寸/降质量）

---

## 5. 数据：仓库数据 vs 运行时数据（历史翻车点）

| 数据 | 仓库位置 | **服务实际读取位置** | 更新方式 |
|---|---|---|---|
| 企业库 | `app/data/enterprises.json` | `/data/cs-agent-data/enterprises.json` | 调 `POST /api/enterprises/data`，**不要只 git pull** |
| 图片资产 | 无（二进制不进仓库） | `/data/cs-agent-assets/images/` + `asset_index.json` | 调 `/api/assets/image` 或 rsync + `/api/assets/rescan` |
| 微信素材索引 | `media_index_example.json`（示例） | `/data/media_index.json` | `/api/visit-image` 或运维脚本 |

**铁律**：改仓库里的 `app/data/enterprises.json` 只是改源码，服务不会读它。必须走 API 发布。

---

## 6. 运维技能 / 工作流（Agent 可复用的"skill"）

### 6.1 两个标准工作流：`scripts/WORKFLOW.md`（必读）

- **工作流一：图片素材更新**
  `scripts/image_ops/data/images/<category>/*.png` → `python3 scripts/image_ops/batch_image_operations.py plan` 生成 `ops.json` → `run` 执行 → 自动归档到 `data/processed/<时间戳>/`
  `run` 会做两件事：写微信素材库（`/api/visit-image`）+ 写本地资产库（`/api/assets/image`），两步都成功 Agent 才搜得到图
- **工作流二：企业数据更新**
  放 `scripts/enterprise_db/data/2026游学资源表.xlsx` → `python3 scripts/enterprise_db/build_enterprise_db.py` → `validate_enterprises.sh` → `publish_enterprises.sh`

两个工作流通常串行：图片先、企业表后。

### 6.2 维护脚本：`agent_maintenance/scripts/`

| 脚本 | 用途 |
|---|---|
| `check_runtime.sh` | 查看运行时企业数 / 资产分布 |
| `validate_enterprises.sh` | 企业 JSON dry-run 校验 |
| `publish_enterprises.sh` | 发布企业 JSON 到运行时 |
| `update_enterprises.sh` | build + validate + publish 一条龙 |
| `upload_image.sh` | 上传/替换单张图 |
| `search_assets.sh` | 检索资产（含企业名、category） |
| `delete_asset.sh` | 按 asset_id 删除（自动 URL 编码中文） |
| `asset_detail.sh` | 查资产是否存在及大小 |
| `sync_images.sh` | rsync 全量同步（`--delete`，慎用） |
| `restore_assets.sh` | 从 media_index 全量重灌本地资产 |
| `common.sh` | 公共函数 |

凭据不落盘：`export CS_AGENT_API_KEY="$(ssh ubuntu@43.129.183.181 "grep '^VISIT_IMAGE_API_KEY=' /opt/CS-Agent/.env | cut -d= -f2-")"`

### 6.3 HTTP 管理接口（全部需要 `X-API-Key: VISIT_IMAGE_API_KEY`）

- 企业库：`GET/POST /api/enterprises/data`
- 资产：`GET /api/assets`、`/api/assets/search`、`/api/assets/stats`、`GET|DELETE /api/assets/{asset_id}`、`POST /api/assets/image`、`POST /api/assets/rescan`
- 旧素材接口：`POST /api/visit-image`（`operation=create|update|delete`）
- 菜单：`GET/POST /api/menu`，页面 `/admin/menu`

---

## 7. 已知坑与历史事故

1. **资产同名不同后缀遮蔽（已修）**：`联想.jpg` 与 `联想.png` 同 asset_id，`get_asset` 取排序第一条 → 更新不生效、一直发旧图。修复在 `app/assets/router.py`（写新图后删同主干旧后缀，返回 `removed_shadowing`），并有测试覆盖。
2. **暂存目录累积（已修）**：`plan` 全量扫描 `images/`，处理过的图不挪走会导致每批重复上传。现在成功后自动归档到 `data/processed/<时间戳>/`。
3. **企业表编号 = 行序**：插入/删除行会导致后续 id 整体后移，前端若按 id 关联需注意。
4. **仓库数据 ≠ 运行时数据**：见第 5 节，历史上导致"新增企业查不到"。
5. **微信客服 95001**：企业主动发消息后最多回 5 条，超限报错；回复策略别无限拆条。
6. **临时素材 3 天过期**：`delivery_cache.json` 里带 `expires_at`，过期会自动重传。
7. **公众号客服消息不支持 file 类型**：只能发图片/图文卡片。
8. **公众号「语音识别」开关有约 24h 生效延迟**：新关注用户立即生效，老用户可能仍走 ASR 兜底。日志可区分：`voice recognition reused from wechat`（直通）vs `voice transcribed channel=official_account`（走百炼）。
9. **`.gitignore` 未含 `.DS_Store`**：本地有 6 个未跟踪的 `.DS_Store`。
10. **`docs/bugs.md`** 里还有一批未修项（公开 `/test` 后门、dedup 字典、httpx 客户端竞态等），接手后建议逐条评估，但**不要为了"顺手"大面积重构**。

---

## 8. 严禁事项

- 不要为了更新企业数据/图片而重启服务
- 不要手改服务器上的 `/data/*.json` 作为常规更新手段（走 API，保证原子写 + 索引重扫）
- 不要把 `.env` 里的任何值、`VISIT_IMAGE_API_KEY`、服务器密码贴进聊天/文档/工单
- 不要用 `sync_images.sh`（`rsync --delete`）做小批量更新
- 不要在 KF 事故未定性前反复改企微后台的应用/接待配置（会破坏现场证据）
- 不要在未确认 `asset_id` 前执行删除

---

## 9. 常用命令速查

```bash
# 服务
sudo systemctl status cs-agent
sudo systemctl restart cs-agent
sudo journalctl -u cs-agent -n 100 --no-pager

# 健康检查（页面/接口层）
curl -sk https://bgtx.work/api/assets/stats -H "X-API-Key: $CS_AGENT_API_KEY"
curl -s  http://43.129.183.181/api/assets/stats -H "X-API-Key: $CS_AGENT_API_KEY"

# 运行时数据核对
sudo python3 -c "import json;print(len(json.load(open('/data/cs-agent-data/enterprises.json'))))"
sudo python3 -c "import json;d=json.load(open('/data/cs-agent-assets/asset_index.json'));print(len(d))"

# 本地测试（当前 13 个测试文件 / 38 条用例全绿）
python3 -m pytest tests -q
# 依赖注意：FastAPI 的 Form 需要 python-multipart，缺失会 ImportError
python3 -m pip install python-multipart

# 代码发布
cd /opt/CS-Agent && git pull && sudo systemctl restart cs-agent
```

---

## 10. 待决策 / 未完成事项

1. **微信客服恢复**（阻塞中，见第 2 节）——当前唯一 P0
2. **PPT / 信息承载能力**：调研已完成，等业务拍板三件事：产物形态（pptx / H5 / PDF）、服务号承载方式（图文卡片跳 H5 vs 逐页长图）、触发方式（用户明说 vs Agent 自动判断）
3. **公众号语音识别开关验证**：等 24h 后用真实用户发语音，确认日志变为 `voice recognition reused from wechat`
4. **回调静默告警**：建议加「N 小时无 KF 回调 → 群机器人报警」，这次故障就是靠用户反馈才发现的
5. **安全债**：`scripts/WORKFLOW.md` 含明文服务器密码与 API Key；服务器 SSH 密码需更换；`.DS_Store` 应加入 `.gitignore`
6. **`docs/bugs.md` 未修项**：按优先级逐条评估

---

## 11. 接手第一天 checklist

1. 读本文件 + `scripts/WORKFLOW.md` + `agent_maintenance/README.md`
2. SSH 登录，`systemctl status cs-agent` 确认 active，`journalctl` 看最近日志有无异常
3. 用 `check_runtime.sh` 核对：企业 425 / 资产 424
4. 核对公众号渠道可用：用个人微信给公众号发「测试」，日志应出现 `type=text` 与发送成功
5. 核对 KF 渠道状态：`/cgi-bin/kf/account/list` 是否仍报错；跟进企微工单
6. 确认本地仓库与远端一致（`git log -1`，`git status`）
