# 收藏按钮修复：重新打包 Jellyfin 镜像

## 分支约定

本 fork 只保留两条分支：

| 分支 | 用途 |
|---|---|
| `master` | 跟随上游 `jellyfin/jellyfin`，不放任何本地改动 |
| `fix/stuck-loading` | **唯一**放本地改动的分支（收藏按钮 + 卡转圈，以及后续所有修改），CI 也只从这条分支触发构建 |

## 修的是什么

| 现象 | 原因 |
|---|---|
| 手机上播放一次之后，详情页的收藏（红心）按钮消失，刷新页面才回来 | `jellyfin-web` 的 `src/styles/videoosd.scss` 里 `@media (max-width: 30em) { .btnUserRating { display: none !important } }`。这个样式表随播放器控制器一起加载，**第一次播放后常驻页面**，于是窄屏（≤480px，手机竖屏）下把详情页的红心也一起隐藏了 |
| 竖屏播放器底部没有收藏按钮 | 同一条规则，本来就是用来在窄屏隐藏播放器里的红心 |

修法：把 `.btnUserRating` 从那条媒体查询里删掉（`.osdMediaInfo`、`.osdPoster` 保留），红心在竖屏下正常显示；播放器按钮行是 `flex-wrap: wrap`，多一个按钮会自动换行，不会挤爆。

补丁文件：`jellyfin-web-favorite.patch`（可直接 `git apply`，基于 `v12.4` 生成，同样适用于 `10.11.x`）。

## 修的是什么 2：播放卡转圈时返回失效、遮罩一直遮挡

| 现象 | 原因 |
|---|---|
| 打开视频一直转圈，播不了 | 服务端首片没出来（转码慢/卡死、硬盘休眠、硬解初始化失败、网络挂起）。属环境问题，见文末排查 |
| 转圈时点返回，页面卡在转圈的样子不动 | `appRouter.back()` 里 `await this.promiseShow`——该 Promise 只在目标页面触发 `viewshow` 后才 resolve；播放页没起来就永远 pending，于是连 `history.back()` 都不执行 |
| 返回后转圈画面一直盖在页面上 | `components/loading/loading.ts` 的 spinner 是 `document.body` 上的**全局单例**（`z-index: 9999999`），路由切换时没有任何地方调用 `hide()`；`playbackManager.play()` 也只在成功走到 `playOther()` 时才隐藏 |

补丁里改了三处（`jellyfin-web-stuck-spinner.patch`）：

1. `src/components/router/appRouter.js`：`show()` / `back()` 等待挂起路由最多 2 秒（`ROUTE_SETTLE_TIMEOUT`），并且 `back()` 在 `history.back()` 没有产生跳转时也会自我解锁 → **返回永远可用**
2. 同上，`listen()` 里路径变化时无条件 `loading.hide()` → **遮罩不会跟着你跑到别的页面**
3. `src/components/playback/playbackmanager.js`：`play()` 里给初始化流程加了 `try/catch`，抛错时补 `loading.hide()` → 播放失败会正常收起转圈并报错，而不是无限转

效果：服务端该慢还是慢，但**页面不再被卡死**，转圈会消失、能退回、能换片；真正的原因仍需按文末排查。

> 注意：这个补丁改的是 JS，**方案 B（`Dockerfile.thin`）只改已编译的 CSS，覆盖不到**，必须用方案 A 重新编译前端。


## 先确认版本

镜像里的服务端版本必须和前端版本对应，否则前端连不上：

```bash
docker run --rm docker.1ms.run/jellyfin/jellyfin:latest ls /jellyfin/jellyfin-web
# 或者直接看 Jellyfin 控制台首页底部显示的版本号，例如 12.4 -> WEB_REF=v12.4
```

`docker.1ms.run/jellyfin/jellyfin:latest` 目前对应 **12.4**。

## 方案 0：直接用 GitHub Actions 构建好的镜像（最省事）

仓库里已配好 `.github/workflows/favorite-button-image.yml`，推送到 `fix/stuck-loading` 分支（或手动 Run workflow）即自动构建并推送：

```
ghcr.io/xiyifenxiang/jellyfin-favfix:v12.4
ghcr.io/xiyifenxiang/jellyfin-favfix:latest
```

包已设为 **public**，匿名可拉，不需要 `docker login`。国内拉 ghcr.io 慢可以直接用镜像源（实测可用）：

```
ghcr.nju.edu.cn/xiyifenxiang/jellyfin-favfix:v12.4
```

如需改回私有，GitHub → 头像 → Your packages → `jellyfin-favfix` → Package settings → Change visibility；或改为带令牌拉取：`echo <有 read:packages 的PAT> | docker login ghcr.io -u xiyifenxiang --password-stdin`。

想彻底不依赖镜像源，也可以先拉下来打个本地标签，compose 里就写 `jellyfin-favfix:12.4`：

```bash
docker pull ghcr.nju.edu.cn/xiyifenxiang/jellyfin-favfix:v12.4
docker tag  ghcr.nju.edu.cn/xiyifenxiang/jellyfin-favfix:v12.4 jellyfin-favfix:12.4
```

## 方案 A：源码构建（推荐，官方打包方式）

和官方 `jellyfin-packaging/docker/Dockerfile` 的 web 阶段一致：`npm ci` + `npm run build:production`，产物 `dist/`。服务端没改，所以直接复用官方镜像，只替换 `/jellyfin/jellyfin-web`。

```bash
cd deployment/favorite-button
docker build -t jellyfin-favfix:12.4 .
```

需要：能访问 GitHub（拉前端源码）+ 能拉 `node:24` 镜像。npm 已配置 `registry.npmmirror.com`。

## 方案 B：不编译，秒级打补丁（应急/网络不通时用）

**只覆盖修复 1（CSS）**，修复 2 是 JS，必须用方案 A。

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

## 附：一直转圈的服务端排查（补丁不解决这部分）

复现时按 `F12` → Network，刷新后重新播放，看是哪一个请求一直 pending：

| 卡住的请求 | 说明 |
|---|---|
| `POST /Items/{id}/PlaybackInfo` | 服务端决策阶段卡住：探测、转码启动、或数据库忙（`database is locked`） |
| `GET /videos/{id}/master.m3u8` | ffmpeg 起不来，或媒体盘没唤醒 |
| `.../main/0.ts` 或 `main.m3u8` | ffmpeg 出不了首片：转码太慢、硬解初始化失败 |

NAS 侧两条命令：

```bash
docker exec jellyfin ps aux | grep -c ffmpeg          # 是否有转码进程堆积
docker logs --tail 200 jellyfin | grep -iE "ffmpeg|error|timed out"
```

常见成因（按概率）：

1. **4K/HEVC + PGS/ASS 图像字幕** 必须软转，弱 CPU 首片要几十秒甚至出不来
2. **硬解没配对**：后台 → 播放 → 硬件加速选 QSV/VAAPI，转码日志出现 `Failed to initialise` 就是没生效
3. **机械盘休眠**：首片要等盘 spin-up
4. **媒体库扫描占锁**：扫描期间播放会排队或超时

定位到具体原因再调（关掉 tone mapping、限制转码码率、改字幕策略、或换可直连的封装），比继续在前端打补丁有效。

