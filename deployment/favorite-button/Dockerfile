# syntax=docker/dockerfile:1
#
# 用修改后的 jellyfin-web 重新打包 Jellyfin 镜像
#   修复 1：手机竖屏收藏(红心)按钮不显示 / 播放一次后详情页收藏按钮消失
#   修复 2：播放卡转圈时点返回页面卡死、转圈遮罩一直遮挡（浏览器端）
#
# 服务端代码没有任何改动，所以不需要重新编译 .NET，也不需要重装 ffmpeg：
# 复用官方已发布的镜像，只把 /jellyfin/jellyfin-web 换成我们编译出来的前端。
# 这种方式和 jellyfin-packaging 里官方 Dockerfile 的 web 阶段完全一致
# （npm ci + npm run build:production，产物是 dist/）。
#
# 构建（在 NAS 或任意有 Docker 的机器上）：
#   docker build -t jellyfin-favfix:12.4 .
# 版本不一致时指定：
#   docker build -t jellyfin-favfix:latest --build-arg BASE_IMAGE=docker.1ms.run/jellyfin/jellyfin:latest --build-arg WEB_REF=v12.4 .

ARG BASE_IMAGE=docker.1ms.run/jellyfin/jellyfin:latest
ARG NODE_IMAGE=docker.1ms.run/library/node:24-bookworm
# 必须和 BASE_IMAGE 的服务端版本一致（Jellyfin 12.4 -> v12.4）
ARG WEB_REF=v12.4
# 写进前端的构建版本号，便于在后台确认跑的是不是这个包
ARG WEB_VERSION=12.4
# 国内用 npmmirror；GitHub Actions 里用官方源
ARG NPM_REGISTRY=https://registry.npmmirror.com

# ---------------------------------------------------------------- web 构建阶段
FROM ${NODE_IMAGE} AS web

ARG WEB_REF
ARG WEB_VERSION
ARG NPM_REGISTRY

ENV JELLYFIN_VERSION=${WEB_VERSION}
# 国内构建走 npmmirror，否则 npm ci 会非常慢
ENV NPM_CONFIG_REGISTRY=${NPM_REGISTRY}

RUN apt-get update \
 && apt-get install -y --no-install-recommends git ca-certificates \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /src

# 拉取与镜像版本对应的官方前端源码
RUN git clone --depth 1 --branch "${WEB_REF}" https://github.com/jellyfin/jellyfin-web.git .

# 补丁 1：收藏按钮（窄屏 / 播放一次后消失）
COPY jellyfin-web-favorite.patch /tmp/favorite-button.patch
RUN git apply --verbose /tmp/favorite-button.patch \
 && grep -q "Do not hide" src/styles/videoosd.scss

# 补丁 2：播放卡转圈时返回失效、遮罩常驻
#   appRouter    - 挂起的路由 Promise 加 2 秒上限，路径变化时清掉全局遮罩
#   playbackMgr  - 播放初始化抛错时补 loading.hide()
COPY jellyfin-web-stuck-spinner.patch /tmp/stuck-spinner.patch
RUN git apply --verbose /tmp/stuck-spinner.patch \
 && grep -q "ROUTE_SETTLE_TIMEOUT" src/components/router/appRouter.js \
 && grep -q "loading.hide();" src/components/router/appRouter.js

RUN npm ci --no-audit --no-fund \
 && npm run build:production

# ------------------------------------------------------------------ 运行镜像
FROM ${BASE_IMAGE}

COPY --from=web /src/dist/ /jellyfin/jellyfin-web/
