# 流水线变量命名规范

> 版本：v1.1 · 2026-12-14  
> 适用：`nuoyis/*` 的 GitHub Actions 与 CNB 流水线  
> 首批落地：`nuoyis/lnmp`、`nuoyis/makedown`

## 0. 平台分工

| 平台 | 负责 |
| --- | --- |
| GitHub Actions | GHCR 构建/测试中转、Docker Hub 推送、GitHub Release |
| CNB（`.cnb.yml`） | 阿里云 ACR 构建/推送 |

同一个 registry 只由一个平台负责；GitHub 不再登录/推送阿里云。

## 1. 优先级：能用内置的，绝不自定义

1. **GitHub 内置上下文**：同仓库读写、GHCR 登录与镜像路径，一律用 `github.*`，不建 secret / variable。
2. **Repository Variables（`vars.*`）**：用户名、命名空间、registry 地址等非敏感值。
3. **Repository Secrets（`secrets.*`）**：密码、access token、PAT 等敏感值。

workflow 中禁止硬编码用户名、命名空间、registry 密码。

## 2. 名称总表

| 名称 | 类型 | 用途 |
| --- | --- | --- |
| `github.actor` / `github.token` / `github.repository_owner` | 内置上下文 | GHCR 登录、镜像路径、同仓库写操作 |
| `hub_docker_<registry>_uname` | Variable | 容器 registry 登录用户名，默认兼作镜像命名空间 |
| `hub_docker_<registry>_passwd` | Secret | 容器 registry 密码 / access token |
| `hub_docker_<registry>_namespace` | Variable（可选） | 命名空间与登录用户名不同时使用 |
| `hub_docker_<registry>_registry` | Variable（可选） | 非默认 registry 地址 |
| `key_github_token` | Secret | 跨平台 / 跨仓库 GitHub PAT |
| `key_git_username` | Secret | 跨平台 git 用户名 |
| `key_git_passwd` | Secret | 跨平台 git 密码 / token |

`<registry>` 固定取值：

| 值 | 平台 |
| --- | --- |
| `hub` | Docker Hub |
| `aliyun` | 阿里云 ACR |
| `quay` | Quay.io |
| `tencent` | 腾讯云 TCR |
| `huawei` | 华为云 SWR |

GHCR 不建变量，直接用内置上下文。

## 3. 容器 push / pull

### 3.1 GHCR：全部用内置变量

```yaml
- name: Login GHCR
  env:
    GHCR_TOKEN: ${{ github.token }}
  run: echo "$GHCR_TOKEN" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
```

镜像名统一写成：

```
ghcr.io/${{ github.repository_owner }}/<image>:<tag>
```

禁止写法：

- `secrets.GITHUB_TOKEN`（等价于 `github.token`，但语义混乱）
- `ghcr.io/nuoyis/...` 这类硬编码 owner
- `--password=${{ ... }}` 把密码放进命令行

### 3.2 Docker Hub（GitHub Actions）

Variables：

```
hub_docker_hub_uname = nuoyis1024
```

Secrets：

```
hub_docker_hub_passwd = Docker Hub access token
```

workflow：

```yaml
env:
  HUB_DOCKER_HUB_UNAME: ${{ vars.hub_docker_hub_uname }}

steps:
  - name: Log in to Docker Hub
    env:
      HUB_DOCKER_HUB_PASSWD: ${{ secrets.hub_docker_hub_passwd }}
    run: |
      echo "$HUB_DOCKER_HUB_PASSWD" | docker login -u "$HUB_DOCKER_HUB_UNAME" --password-stdin
```

镜像路径：`$HUB_DOCKER_HUB_UNAME/<image>:<tag>`

### 3.3 阿里云 ACR（CNB）

阿里云由 CNB 的 `.cnb.yml` 负责，GitHub Actions 不再登录阿里云。

CNB 密钥仓库文件（`nuoyis/secrets/aliyun.yml`）：

```yaml
HUB_DOCKER_ALIYUN_UNAME: "<阿里云登录用户名>"
HUB_DOCKER_ALIYUN_PASSWD: "<阿里云 ACR 密码>"
```

`.cnb.yml`：

```yaml
env:
  ALIYUN_REGISTRY: registry.cn-hangzhou.aliyuncs.com
  HUB_DOCKER_ALIYUN_NAMESPACE: nuoyis
imports:
  - https://cnb.cool/nuoyis/secrets/-/blob/main/aliyun.yml
stages:
  - name: docker login aliyun
    script: echo "$HUB_DOCKER_ALIYUN_PASSWD" | docker login -u "$HUB_DOCKER_ALIYUN_UNAME" --password-stdin "$ALIYUN_REGISTRY"
```

镜像路径：`$ALIYUN_REGISTRY/$HUB_DOCKER_ALIYUN_NAMESPACE/<image>:<tag>`

硬规则：

- 统一 `--password-stdin`，禁止 `--password=...`。
- 密码只放 GitHub step `env` 或 CNB 密钥仓库，不写进命令行。
- 一个 registry 一套变量，不跨 registry 复用。
- Docker Hub 的 `uname` 同时是登录名和镜像命名空间；阿里云登录名与命名空间可能不同，命名空间用 `_namespace`（本仓库为 `nuoyis`）。

## 4. 跨平台 git 凭据

只在 GitHub 与 CNB / Gitee / Codeberg 等平台之间同步，或跨 GitHub 仓库 push 时使用。

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| `key_github_token` | Secret | 目标 GitHub 仓库的 PAT |
| `key_git_username` | Secret | 目标平台用户名（CNB 固定 `cnb`） |
| `key_git_passwd` | Secret | 目标平台密码 / token |

三个一组，缺一不可。

```yaml
- name: Sync to CNB
  env:
    PLUGIN_USERNAME: ${{ secrets.key_git_username }}
    PLUGIN_PASSWORD: ${{ secrets.key_git_passwd }}
  run: |
    docker run --rm \
      -e PLUGIN_USERNAME \
      -e PLUGIN_PASSWORD \
      tencentcom/git-sync
```

硬规则：

- 同仓库操作优先 `github.token` + `permissions:`，不建 `key_github_token`。
- 只有跨平台 / 跨仓库才用 `key_*`。
- 用 `-e VAR` 传递，不写 `-e VAR=明文`。

## 5. 命名细节

- 全部小写 snake_case：`hub_docker_hub_uname`，不写 `HUB_DOCKER_USERNAME`。
- 固定缩写：`uname`（不写 `username`）、`passwd`（不写 `password`）。
- 前缀即分类：`hub_docker_` = 容器 registry，`key_` = 跨平台凭据。
- 一个名称只表达一件事，不允许 `DOCKER_USERNAME` 这种 Hub / 通用模糊名。
- GitHub 后台会把 Variable / Secret 名称统一存为大写（平台行为）；`vars.*` / `secrets.*` 的上下文属性名大小写不敏感，workflow 内按本文的小写规范书写即可。

## 6. 迁移与弃用

过渡期允许「新名优先 + 旧名兜底」：

```yaml
FOO: ${{ vars.hub_docker_hub_uname || secrets.DOCKERHUB_USERNAME }}
BAR: ${{ secrets.hub_docker_hub_passwd || secrets.DOCKERHUB_TOKEN }}
```

新变量 / secret 就位后，删除 `||` 后的旧名，再删除旧 secret。旧名清单：

| 旧名 | 新名 |
| --- | --- |
| `DOCKERHUB_USERNAME` | `hub_docker_hub_uname` |
| `DOCKERHUB_TOKEN` | `hub_docker_hub_passwd` |
| `ALIYUN_DOCKER_USERNAME` | `HUB_DOCKER_ALIYUN_UNAME`（CNB 密钥仓库） |
| `ALIYUN_DOCKER_PASSWORD` | `HUB_DOCKER_ALIYUN_PASSWD`（CNB 密钥仓库） |
| `GIT_PASSWORD` | `key_git_passwd` |
| `HEXO_REPO_TOKEN` | `key_github_token` |
| `MY_PAT_TOKEN` / `PERSONAL_TOKEN` | 按用途归入 `key_github_token` |
| `ACTION_TOKEN` | 同仓库 deploy 改用 `github.token` |

## 7. lnmp 仓库落地清单

### GitHub Actions（Docker Hub）

Variables：

- `hub_docker_hub_uname = nuoyis1024`（已建）

Secrets：

- `hub_docker_hub_passwd`（待建）
- `key_git_username = cnb`（已建）
- `key_git_passwd`（待建；未建时回退 `GIT_PASSWORD`）

### CNB（阿里云 ACR）

CNB 密钥仓库 `nuoyis/secrets` 的 `aliyun.yml`：

- `HUB_DOCKER_ALIYUN_UNAME`（待建）
- `HUB_DOCKER_ALIYUN_PASSWD`（待建）

`.cnb.yml` 普通 env：

- `HUB_DOCKER_ALIYUN_NAMESPACE = nuoyis`（已写死，可按实际命名空间改）

GitHub 侧的 `ALIYUN_DOCKER_USERNAME` / `ALIYUN_DOCKER_PASSWORD` 已不再被任何 workflow 使用，确认 CNB 可用后从 GitHub 删除。

迁移完成检查：

1. GitHub `Settings → Variables` 中 `hub_docker_hub_uname` 就位。
2. GitHub `Settings → Secrets` 中 `hub_docker_hub_passwd`、`key_*` 就位。
3. CNB 密钥仓库 `aliyun.yml` 就位。
4. 删除 workflow 里 `|| secrets.<旧名>` 的兜底。
5. 删除 GitHub 旧 secret。

## 规范化状态

GitHub 侧 Secret/Variable 名称统一为平台展示的大写形式，但 workflow 一律使用小写规范名；迁移期保留旧名兜底，不影响当前构建。CNB 侧统一复用 bing-auto 的 imports + ACR 登录方式，Docker Hub workflow 与 CNB ACR workflow 分离。
