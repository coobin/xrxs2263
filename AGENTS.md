# AGENTS.md — xrxs2263（薪人薪事 → 263 邮箱同步）

FastAPI + APScheduler 服务：把薪人薪事的部门与员工同步到 263 企业邮箱通讯录（新版 JSON API v2）。启动即同步一次，之后定时同步；SQLite 保存部门/用户映射。

## 结构

- `app/main.py`：`/healthz`、`/config`（脱敏）、`/sync`、`/sso-url`；默认不映射宿主端口
- `app/sync_service.py`：同步规则与中文摘要日志
- `app/xrxs_client.py`、`app/mail263_client.py`：两端客户端（263 签名：去掉 `sign` 和空值 → 按键排序 → 紧凑 JSON + 密钥 → MD5 小写）
- `app/state.py`、`app/config.py`、`app/models.py`；`tests/`：pytest

## 常用命令

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt pytest
cp .env.example .env
.venv/bin/pytest
.venv/bin/uvicorn app.main:app --reload --port 8000
cp docker-compose.yml.example docker-compose.yml && docker compose up -d --build
```

## 同步规则（离职保护优先）

- 只处理能通过邮箱账号匹配上的用户；同一账号可同时属于主部门和多个兼职部门（多行合并）。
- 员工离职/停用或在薪人薪事中已缺失时：**禁用**账号并移动到 `离职待备份` 部门，而不是删除。删除受 `SYNC_DELETE_ABSENT_USERS` 控制，默认不要开启。
- 已在备份部门的禁用用户跳过；部门名需清洗非法字符；单个部门/用户失败要隔离，不中断整轮同步。
- 263 限流 `-1042` 自动退避重试；`-1007` 表示出口 IP 不在白名单，需运维处理，不要重试。
- 修改密码相关逻辑（`SYNC_UPDATE_PASSWORD` 等）必须维护者明确同意。
- 改动同步规则先在 `DRY_RUN=true` 下核对变更，并补 `tests/`。

## 安全

- `.env`（263 API 密钥、薪人薪事凭据、默认密码）和状态库不得提交；`/config` 输出必须脱敏。
