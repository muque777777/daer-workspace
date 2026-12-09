# 泸州大贰 · 工作区

两个代码仓库由各自的 git 远程管理，本仓库只补充跨机必需的内容：

| 目录 | 归属 | 说明 |
| --- | --- | --- |
| `daer_code/` | 独立仓库 | Go 后端（分支 `dev`），含本机脚本 `scripts/bootstrap.sh`、`scripts/sync.sh`、`scripts/env-crypt.sh` |
| `web-client/` | 独立仓库 | 网页客户端（分支 `main`） |
| `secrets/env.enc` | 本仓库 | 加密后的 `.env`，明文只留在本机 |
| `*.md`、`reports/`、`.trae/` | 本仓库 | 规则手册、评审报告、压测结果与 Trae 项目上下文 |

## 新机初始化

```bash
git clone git@github.com:muque777777/daer-workspace.git 泸州大贰
cd 泸州大贰
git clone -b dev git@github.com:muque777777/daer_code.git
git clone git@github.com:muque777777/web-client.git
./daer_code/scripts/bootstrap.sh
```

`bootstrap.sh` 会解密 `secrets/env.enc`、启动 postgres/redis、编译并拉起全部进程，最后检查 `/api/v1/health` 与网关 `/health`。

## 双机日常切换

```bash
./daer_code/scripts/sync.sh          # 查看三个仓库的领先/落后与未提交状态
./daer_code/scripts/sync.sh leave    # 离开当前机器前：要求已提交并推送
./daer_code/scripts/sync.sh arrive   # 到达另一台机器后：拉取并检查环境
```

数据库和 Redis 数据不跨机同步，各自保留本地测试数据；需要搬迁时用 `pg_dump`。

## .env 加密

```bash
cd daer_code
./scripts/env-crypt.sh encrypt   # 首次：输入口令，密文写入 ../secrets/env.enc
./scripts/env-crypt.sh decrypt   # 新机：输入同一口令，恢复 .env
```

口令保存在 macOS 登录钥匙串（服务名 `daer-workspace-env`）。**钥匙串不跨机同步**，新机首次解密时手动输入一次同口令即可。查看/修改口令：

```bash
security find-generic-password -s daer-workspace-env -w
```

## 首次把本工作区推到远程

```bash
git add -A && git commit -m "初始化工作区"
git remote add origin git@github.com:muque777777/daer-workspace.git   # 先在 GitHub 建同名私有仓库
git push -u origin main
```
