# 流水线变量命名规范

> 版本：v1 · 2026-12-14  
> 适用：`nuoyis/*` 全部 GitHub Actions 工作流  
> 首批落地：`nuoyis/lnmp`、`nuoyis/makedown`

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

### 3.2 Docker Hub / 阿里云 ACR

Variables 示例：

```
hub_docker_hub_uname        = nuoyis1024
hub_docker_aliyun_uname     = <阿里云登录用户名>
hub_docker_aliyun_namespace = nuoyis
```

Secrets 示例：

```
hub_docker_hub_passwd     = Docker Hub access token
hub_docker_aliyun_passwd  = 阿里云 ACR 密码
```

workflow 写法：

```yaml
env:
  ALIYUN_REGISTRY: registry.cn-hangzhou.aliyuncs.com
  HUB_DOCKER_HUB_UNAME: ${{ vars.hub_docker_hub_uname }}
  HUB_DOCKER_ALIYUN_UNAME: ${{ vars.hub_docker_aliyun_uname }}

steps:
  - name: Log in to Docker Hub and Aliyun ACR
    env:
      HUB_DOCKER_HUB_PASSWD: ${{ secrets.hub_docker_hub_passwd }}
      HUB_DOCKER_ALIYUN_PASSWD: ${{ secrets.hub_docker_aliyun_passwd }}
    run: |
      echo "$HUB_DOCKER_HUB_PASSWD" | docker login -u "$HUB_DOCKER_HUB_UNAME" --password-stdin
      echo "$HUB_DOCKER_ALIYUN_PASSWD" | docker login -u "$HUB_DOCKER_ALIYUN_UNAME" --password-stdin "$ALIYUN_REGISTRY"
```

镜像路径统一写成：

```
$HUB_DOCKER_HUB_UNAME/<image>:<tag>
$ALIYUN_REGISTRY/$HUB_DOCKER_ALIYUN_NAMESPACE/<image>:<tag>
```

硬规则：

- 统一 `--password-stdin`，禁止 `--password=...`。
- 登录密码只放 step 的 `env`，不直接写进 `run` 的 `${{ }}`，避免命令行回显。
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
| `ALIYUN_DOCKER_USERNAME` | `hub_docker_aliyun_uname` |
| `ALIYUN_DOCKER_PASSWORD` | `hub_docker_aliyun_passwd` |
| `GIT_PASSWORD` | `key_git_passwd` |
| `HEXO_REPO_TOKEN` | `key_github_token` |
| `MY_PAT_TOKEN` / `PERSONAL_TOKEN` | 按用途归入 `key_github_token` |
| `ACTION_TOKEN` | 同仓库 deploy 改用 `github.token` |

## 7. lnmp 仓库落地清单

Variables：

- `hub_docker_hub_uname = nuoyis1024`（已建）
- `hub_docker_aliyun_uname = <阿里云登录用户名>`（待建，仅用于登录；未建时回退 `ALIYUN_DOCKER_USERNAME`）
- `hub_docker_aliyun_namespace = nuoyis`（已建）

Secrets：

- `hub_docker_hub_passwd`（待建）
- `hub_docker_aliyun_passwd`（待建）
- `key_git_username = cnb`（已建）
- `key_git_passwd`（待建；未建时回退 `GIT_PASSWORD`）

迁移完成检查：

1. `Settings → Variables` 中 `hub_docker_*` 就位。
2. `Settings → Secrets` 中新名就位。
3. 删除 workflow 里 `|| secrets.<旧名>` 的兜底。
4. 删除旧 secret。