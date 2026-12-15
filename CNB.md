# CNB 流水线说明

本仓库从 v0.0.x 起把镜像构建拆成两条链路：

| 平台 | 负责 | 配置文件 |
| --- | --- | --- |
| GitHub Actions | GHCR 构建/测试中转、Docker Hub 推送、GitHub Release | `.github/workflows/lnmp-*.yaml` |
| CNB（cnb.cool） | 阿里云 ACR 构建/推送 | `.cnb.yml` |

GitHub 不再登录/推送阿里云；阿里云镜像全部由 CNB 构建。

## 1. 触发规则

| 分支 | 触发 | 产出 |
| --- | --- | --- |
| `main` | push（相关文件变更） | `lnmp-np` / `lnmp` 的 `latest` + 版本号（如 `1.2.3`） |
| `dev` | push（相关文件变更） | `lnmp-np` / `lnmp` 的 `dev` |

相关文件：`start.sh`、`Dockerfile`、`config/**`、`software/**`、`lnmp-np/**`、`lnmp/**`。

> `.cnb.yml` 本身的变更不会自动触发构建（避免只改配置就重跑几小时）。首次上线或修改流水线后，在 CNB 页面手动运行一次 `aliyun-main` 验证。

版本号计算与 GitHub Actions 的 `tag-branch-release` 一致：
- CNB 镜像默认不带 tag，流水线会先从公开的 GitHub 仓库补拉 tag；
- 取离当前提交最近的 tag；
- 如果当前提交已经打过 tag，直接用该 tag；
- 否则 patch +1，生成下一个版本号；
- 如果 GitHub 也拉不到 tag，用 commit 短哈希兜底，避免用 `0.0.1` 覆盖旧标签。

因此 GitHub 和 CNB 在同一次 push 上会得到同一个版本号，不会互相顶掉。

## 2. 必须先在 CNB 创建密钥仓库

CNB 不允许把密码写进 `.cnb.yml`，也不允许把密钥文件放在公开仓库。本仓库使用 **密钥仓库**（KeyStore）`nuoyis/secrets`，`aliyun.yml` 已放在其根目录：

```yaml
HUB_DOCKER_ALIYUN_UNAME: "你的阿里云登录用户名"
HUB_DOCKER_ALIYUN_PASSWD: "你的阿里云 ACR 密码或访问令牌"

# 可选：限制只有 lnmp 仓库的 main/dev 分支可以引用
allow_slugs:
  - nuoyis/lnmp
allow_branches:
  - main
  - dev
```

> 阿里云 ACR 的**登录用户名**和**镜像命名空间**可能不是同一个值：登录名填 `HUB_DOCKER_ALIYUN_UNAME`，镜像命名空间在 `.cnb.yml` 的 `HUB_DOCKER_ALIYUN_NAMESPACE` 里，当前固定为 `nuoyis`。

如果密钥仓库不叫 `nuoyis/secrets`，改 `.cnb.yml` 里的这一行即可：

```yaml
CNB_ALIYUN_SECRETS: https://cnb.cool/<你的密钥仓库>/-/blob/main/aliyun.yml
```

## 3. 构建方式

- 使用 CNB 官方 `cnb:arch:amd64` 节点（8 核）。
- `services: [docker]` 提供 Docker daemon 和 CLI。
- 使用 `docker buildx build --platform linux/amd64,linux/arm64 --push`，一次产出双架构 manifest，不需要再单独执行 `docker manifest create`。
- 镜像直接推到：

```
registry.cn-hangzhou.aliyuncs.com/nuoyis/lnmp-np:latest
registry.cn-hangzhou.aliyuncs.com/nuoyis/lnmp:latest
registry.cn-hangzhou.aliyuncs.com/nuoyis/lnmp-np:<version>
registry.cn-hangzhou.aliyuncs.com/nuoyis/lnmp:<version>
```

dev 分支只推 `:dev`（双架构）。

## 4. 和 GitHub 同步的关系

GitHub 的 `.github/workflows/sync-cnb.yaml` 会把 `main` 推送到 CNB 镜像仓库。只要 `.cnb.yml` 在 GitHub `main` 上，就会随同步进入 CNB 并生效。

首次上线顺序建议：

1. 先在本仓库 `main` 合并 `.cnb.yml` 和 `CNB.md`；
2. 确认 CNB 密钥仓库 `nuoyis/secrets` 根目录的 `aliyun.yml` 已填好；
3. 手动触发一次 GitHub 的 `Sync to CNB`（或等下一次 main push）；
4. 在 CNB 分支页点「构建」运行一次 `aliyun-main`（或推送一次 `Dockerfile` / `start.sh` / `config/**` 等变更），检查日志里的 `docker buildx` 和 `docker push`。

> CNB 首次构建会跑 `lnmp-np` 和 `lnmp` 两套镜像，耗时较长；建议先在 CNB 页面手动触发 `aliyun-main` 观察一次。

## 5. 变量命名

本仓库统一遵循 [.github/PIPELINE_VARIABLES.md](.github/PIPELINE_VARIABLES.md)：

- GitHub：`hub_docker_hub_uname` / `hub_docker_hub_passwd`（Docker Hub），`key_*`（跨平台同步）
- CNB：`HUB_DOCKER_ALIYUN_UNAME` / `HUB_DOCKER_ALIYUN_PASSWD`（密钥仓库），`HUB_DOCKER_ALIYUN_NAMESPACE`（普通 env）
- GHCR：`github.actor` / `github.token` / `github.repository_owner`，不建变量
