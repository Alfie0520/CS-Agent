# CS-Agent 交接待办清单（Handoff TODO）

> 配套 `HANDOFF-COMPLETE.md`。本清单按「接手人能独立运行」为目标，逐项勾选。
> 勾选约定：`[ ]` 未做 ｜ `[x]` 已完成。建议按 P0 → P1 → P2 顺序执行。

---

## P0 —— 账号与权限转移（缺了接手人寸步难行）

- [ ] **GitHub 仓库** `Alfie0520/CS-Agent`：转移 owner 或把接手人加为 collaborator（含 push 权限）。本地仓库 remote 是 SSH，服务器是 HTTPS，两者都要能访问。
- [ ] **服务器 SSH**：把 `43.129.183.181` 的访问方式交给接手人（ssh key 或新密码）。
- [ ] **腾讯云控制台**：交接轻量应用服务器（香港）的控制台登录（用于防火墙、重启、备份）。
- [ ] **微信公众平台**：交接公众号（AppID `wxada5d3f5…`）管理员权限，接手人需能登录后台、拿到 `WECHAT_APP_SECRET` 并配置服务器 URL/Token。
- [ ] **企业微信管理后台**：交接 CorpID `wwa9e42bd2be07bea7` 的管理员，及客服自建应用 `CS-Agent`（AgentId 1000007）的 Secret（`KF_SECRET`）。
- [ ] **MiniMax 开放平台**：交接 API Key（`MINIMAX_API_KEY`）与账户余额。
- [ ] **阿里云百炼 DashScope**：交接 ASR 的 API Key（`ASR_API_KEY`）。
- [ ] **飞书群机器人 / 企微群机器人**：交接 `FEISHU_BOT_WEBHOOK_URL`、`WEWORK_BOT_WEBHOOK_URL`（内部通知用）。
- [ ] **域名 `bgtx.work`**：交接注册商/解析控制台（DNS A 记录指向 `43.129.183.181`）。

---

## P0 —— 密钥交接（`.env` 是唯一真源）

- [ ] 把服务器 `/opt/CS-Agent/.env` **整份**通过安全渠道（密码管理器 / 加密）交给接手人，不要逐条贴聊天。
- [ ] 确认接手人能 SSH 登录并 `sudo` 读取 `.env`（当前属主 root）。
- [ ] 交接 `/data` 运行时数据访问权限（`/data/cs-agent-data`、`/data/cs-agent-assets`、`/data/media_index.json`、`/data/sessions.db`，属主多为 root）。

---

## P0 —— 安全债清理（交接前必须做，否则等于把旧密码到处撒）

- [x] **更换服务器 SSH 密码**（原密码 `Alfie000301` 已于 2026-12-19 更换，新密码存本地 `/Users/alfie/.cs-agent-server-password.txt`）
- [x] 从 `scripts/WORKFLOW.md`、`HANDOVER.md` 移除明文密码与 API Key
- [x] 移除 `scripts/image_ops/batch_image_operations.py` 里硬编码的 `REMOTE_API_KEY`，改为读环境变量
- [x] 清理 `/opt/CS-Agent` 下残留：`.env.bak.*`、`nohup.out`、`.cs-agent.pid` 等
- [x] 把 `.DS_Store`、`*.bak` 加入 `.gitignore`

---

## P1 —— 让接手人跑通核心能力（验收标准）

- [ ] 接手人完成 `git clone` + `pip install -r requirements.txt`（含 `python-multipart`）+ 本地 `pytest tests -q` 全绿。
- [ ] 接手人 SSH 登录服务器，`systemctl status cs-agent` 确认 `active`，`journalctl` 无异常。
- [ ] 接手人跑 `agent_maintenance/scripts/check_runtime.sh`，核对：企业 425 / 本地资产 424 / 微信素材 419。
- [ ] 接手人用真实微信给公众号发消息，验证端到端回复（日志出现 `agent_run done` + 发送成功）。
- [ ] 接手人跑一遍图片上传：单张 `upload_image.sh` + `search_assets.sh` 验证能搜到。
- [ ] 接手人跑一遍企业数据：`update_enterprises.sh`（dry-run 即可，不真发布）验证流程通。
- [ ] 接手人验证提示词修改后 `git pull + restart` 能生效。

---

## P2 —— 遗留问题交底与决策

- [ ] **KF 渠道复测**：接手人验证微信客服端到端收发是否恢复（用真实微信发客服消息，看 `POST /kf` → `KF dispatch` → 回复）。
- [ ] 域名备案问题：确认是否需要推动 ICP 备案（当前香港服务器无法备案，`bgtx.work` 未备案）。
- [ ] `docs/bugs.md` 未修项：与接手人逐条过一遍优先级（尤其公开 `/test` 后门、`/wx` POST 未验签）。
- [ ] 业务资产（Excel 源表、图片源文件）所在位置与更新来源，交接给接手人。

---

## 交接完成自检

- [ ] 接手人能用**自己的**账号独立完成：登录服务器、发布代码、传图、改企业数据、改提示词。
- [ ] 所有密钥已通过安全渠道交接，旧密码已作废。
- [ ] 文档里不再有任何明文密码 / API Key。
- [ ] 业务方知道新接手人是谁，后续数据更新直接找新接手人。

---

### 关键命令速查（附在本清单，方便逐项执行）

```bash
# 服务器
ssh ubuntu@43.129.183.181
sudo systemctl status cs-agent
sudo journalctl -u cs-agent -n 100 --no-pager

# 维护 API 环境变量
export CS_AGENT_BASE_URL="https://bgtx.work"
export CS_AGENT_API_KEY="$(ssh ubuntu@43.129.183.181 "grep '^VISIT_IMAGE_API_KEY=' /opt/CS-Agent/.env | cut -d= -f2-")"

# 核对运行时
agent_maintenance/scripts/check_runtime.sh

# 传单图
agent_maintenance/scripts/upload_image.sh "16陕西" "名.png" "./名.png"

# 更新企业（Excel → 校验 → 发布）
./agent_maintenance/scripts/update_enterprises.sh scripts/enterprise_db/data/2026游学资源表.xlsx

# 发布代码
git push origin main && ssh ubuntu@43.129.183.181 "cd /opt/CS-Agent && git pull && sudo systemctl restart cs-agent"
```
