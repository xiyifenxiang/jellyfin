# 收藏按钮修复：重新打包 Jellyfin 镜像

## 修的是什么

| 现象 | 原因 |
|---|---|
| 手机上播放一次之后，详情页的收藏（红心）按钮消失，刷新页面才回来 | `jellyfin-web` 的 `src/styles/videoosd.scss` 里 `@media (max-width: 30em) { .btnUserRating { display: none !important } }`。这个样式表随播放器控制器一起加载，**第一次播放后常驻页面**，于是窄屏（≤480px，手机竖屏）下把详情页的红心也一起隐藏了 |
| 竖屏播放器底部没有收藏按钮 | 同一条规则，本来就是用来在窄屏隐藏播放器里的红心 |

修法：把 `.btnUserRating` 从那条媒体查询里删掉（`.osdMediaInfo`、`.osdPoster` 保留），红心在竖屏下正常显示；播放器按钮行是 `flex-wrap: wrap`，多一个按钮会自动换行，不会挤爆。

补丁文件：`jellyfin-web-favorite.patch`（可直接 `git apply`，基于 `v12.4` 生成，同样适用于 `10.11.x`）。

## 先确认版本

镜像里的服务端版本必须和前端版本对应，否则前端连不上：

```bash
docker run --rm docker.1ms.run/jellyfin/jellyfin:latest ls /jellyfin/jellyfin-web
# 或者直接看 Jellyfin 控制台首页底部显示的版本号，例如 12.4 -> WEB_REF=v12.4
```

`docker.1ms.run/jellyfin/jellyfin:latest` 目前对应 **12.4**。

## 方案 A：源码构建（推荐，官方打包方式）

和官方 `jellyfin-packaging/docker/Dockerfile` 的 web 阶段一致：`npm ci` + `npm run build:production`，产物 `dist/`。服务端没改，所以直接复用官方镜像，只替换 `/jellyfin/jellyfin-web`。

```bash
cd deployment/favorite-button
docker build -t jellyfin-favfix:12.4 .
```

需要：能访问 GitHub（拉前端源码）+ 能拉 `node:24` 镜像。npm 已配置 `registry.npmmirror.com`。

## 方案 B：不编译，秒级打补丁（应急/网络不通时用）

直接改官方镜像里已编译的 CSS，效果相同：

```bash
cd deployment/favorite-button
docker build -f Dockerfile.thin -t jellyfin-favfix:thin .
```

只需要本地已有的 `docker.1ms.run/jellyfin/jellyfin:latest`，不联网。构建内置校验：规则找不到或替换失败会直接报错。

## 换上新镜像（极空间 Docker）

1. 停止并删除旧容器，**保留原有配置目录和媒体目录的挂载路径、端口、环境变量**
2. 镜像选 `jellyfin-favfix:12.4`（或 `:thin`），按原来的挂载/端口重新创建容器
3. 手机浏览器刷新页面 → 打开任意视频详情页，红心应在；点播放 → 竖屏底部控制条应有红心

如果用的是 docker-compose，只改一行：

```yaml
services:
  jellyfin:
    image: jellyfin-favfix:12.4
```

## 回滚

把镜像换回 `docker.1ms.run/jellyfin/jellyfin:latest` 重新创建容器即可，配置和媒体数据都在挂载目录里，不受影响。

## 另一个不用重打包的临时办法

后台 → 控制台 → 常规 → 自定义 CSS：

```css
.btnUserRating:not(.hide) { display: inline-flex !important; }
```

`:not(.hide)` 保证不可收藏的项目仍然隐藏。只改前端样式，不换镜像，保存后手机上刷新即生效。
