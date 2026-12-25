# AGENTS.md

`sqlwwx/docker-node` 是个人 Docker 基础镜像仓库：基于 Alpine 构建 Node.js 镜像，产出并推送 `sqlwwx/node`、`sqlwwx/node-git`、`sqlwwx/node-builder` 三个镜像到 Docker Hub。仓库本身没有应用代码、测试或 lint 配置，核心文件是 `Makefile`、三个 `Dockerfile` 和 GitHub Actions 发布流程。

## 现状

- Node 主版本：`MAIN_VERSION = 26`（`Makefile:2`）；`Dockerfile` 用 `ARG NODE_VERSION=26` 作默认值，由 `make` 通过 `--build-arg NODE_VERSION=$(MAIN_VERSION)` 传入，升级时改 Makefile 这一处（Dockerfile 默认值顺手同步）。
- 镜像版本：`VERSION` 从 `package.json` 读取（当前 `2.0.0`），`BUILD_VERSION = $(MAIN_VERSION)-$(VERSION)`，即 `26-2.0.0`。
- 包管理：builder 阶段全局安装 `npm` 与 `pnpm`；npm registry 设为 `https://registry.npmmirror.com`；apk 源替换为阿里云镜像。

## 构建与发布（可核实命令）

- `make build` — 按顺序构建三个镜像（base → git → builder）。
- `make build-base` — 只构建 `sqlwwx/node`。
- `make publish` — `docker push` 三个镜像的全部 tag；需提前 `docker login`。
- `make all` — `build` + `publish`，CI 在 tag `v*` 推送时执行（`.github/workflows/main.yml`，用 `secrets.DOCKER_TOKEN`）。
- `make patch` / `make minor` / `make major` — 运行 `npx standard-version --release-as <level>` 并 `git push --follow-tags origin master`；会改 `package.json`、`CHANGELOG.md`、建 tag 并直接推远程。

没有 `test` / `lint` 目标。验证镜像只能本地 `docker build` 后跑容器检查（如 `node -v`、`pnpm -v`、`git --version`）。

## 镜像层次

- `Dockerfile`：`FROM scratch` 第二阶段 `COPY --from=builder / /` 整盘复制；设 `Asia/Shanghai`、装 `gcompat` 与 `python3`、清缓存与 `*.md`；`WORKDIR /app`，`NODE_ENV production`，`PNPM_HOME=/usr/local/share/pnpm`。
- `Dockerfile.git`：`FROM sqlwwx/node:latest`，装 `git openssh-client`，写 `StrictHostKeyChecking no`。
- `Dockerfile.builder`：`FROM sqlwwx/node-git:latest`，`ADD git-restore-mtime`，装 `make zip g++`，pnpm 全局装 `standard-version oss-site-deployer jscpd jest`。

## 约定

- Commit 用 Conventional Commits，`CHANGELOG.md` 由 `standard-version` 生成；历史版本提交形如 `chore(release): 2.0.0`。
- 升级 Node 主版本改 `Makefile` 的 `MAIN_VERSION`（并顺手同步 `Dockerfile` 的 `ARG NODE_VERSION` 默认值），提交信息沿用 `chore: update 26` 这类格式。

## 坑

- `make build` 需要外网（`mirrors.aliyun.com`、`registry.npmmirror.com`、Docker Hub）和 Docker daemon；`Dockerfile.builder` 依赖本地 `sqlwwx/node-git:latest`，单独构建它之前须先构建 base 与 git 镜像。
- `git-restore-mtime` 是入库文件（`Dockerfile.builder` 用 `ADD` 引入），已不再在构建时下载；别把它加进 `.dockerignore`。
- 基础镜像 `PATH` 必须包含 `${PNPM_HOME}/bin`：pnpm 12（node:26-alpine 上 `npm i -g pnpm` 装到的版本）把全局 bin 放 `$PNPM_HOME/bin`，缺了它 `pnpm i -g` 直接报 `ERR_PNPM_GLOBAL_BIN_DIR_NOT_IN_PATH`（`Dockerfile:26`）。
- `make publish`、`make patch|minor|major`、CI 都有远程副作用（推镜像 / 推代码与 tag），执行前确认。
