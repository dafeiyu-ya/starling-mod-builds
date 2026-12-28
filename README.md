# Starling 中文汉化版 · 专属云端模组编译服务

本仓库是 **[dafeiyu-ya/starling](https://github.com/dafeiyu-ya/starling)**（Starling 中文汉化版）的专属免费云端原生模组编译与缓存托管服务（Compile v2），基于官方开源的 `starling-client/mod-builds` 改造，完全运行在 **Cloudflare Workers（免费层）+ GitHub Actions（公开仓库免费 Runner）** 之上，零服务器费用。

---

## 三仓库生态分工

- **[dafeiyu-ya/starling](https://github.com/dafeiyu-ya/starling)**：汉化版 Android 客户端与启动器本体（已内置指向本编译服务）。
- **[dafeiyu-ya/starling-mod-builds](https://github.com/dafeiyu-ya/starling-mod-builds)**（本仓库）：专属云端模组编译机、Cloudflare Worker 网关源码与编译产物（`.so`）托管 CDN。
- **[dafeiyu-ya/starling-mods](https://github.com/dafeiyu-ya/starling-mods)**：独立开发的 `.smod` 模组源码与发布仓库。

---

## 工作原理

1. 玩家在 **Starling 中文汉化版** 中导入任意原生 `.smod` 模组并点击 **选项 → 模组 → 编译**。
2. 客户端先查询本仓库 `store` / `mods-<commit>` Release 中的索引缓存；若已有同版本编译结果，**直接秒下 `.so` 无需等待**。
3. 若尚未编译，客户端将 `.smod` 发送给部署在 Cloudflare Workers 的网关（[worker/](worker/)）；网关对文件加密暂存到 `requests` 预发布 Release，并触发本仓库的 [`mod.yml`](.github/workflows/mod.yml) 工作流。
4. GitHub Runner 恢复当前 APK 对应的基础缓存（由 [`store-base.yml`](.github/workflows/store-base.yml) 预生成），在无网沙箱中增量编译该模组为 `arm64-v8a` `.so`，发布至 `mods-<commit>` Release 并更新 `index.json`。
5. 手机自动下载、校验 SHA-256，重启游戏即生效。

---

## 快速上线步骤（仅需 2 步）

> 仓库本身和 `requests` 预发布标签已初始化就绪，只需完成以下两步即可启用全自动云端编译：

### 第 1 步：为最新汉化 APK 构建基础编译缓存（每个新版 APK 运行一次）

1. 获取 [dafeiyu-ya/starling](https://github.com/dafeiyu-ya/starling) 最新发布的完整 40 位 Commit SHA（即 APK 的 `SUNRISE_GAME_BUILD_ID`）。
2. 在本仓库 **Actions → store-base → Run workflow** 中填入：
   - `build`：40 位完整 Commit SHA
   - `abi`：`arm64-v8a`
   - `profile`：`fast`
3. 等待约 35–45 分钟跑完后，工作流会自动在 `store` Release 写入 `builds.json`，此后编译单个 `.smod` 模组仅需约 2–5 分钟。

> 注：GitHub Actions 缓存若连续 7 天未被访问会自动过期，过期后重新跑一次 `store-base` 即可恢复。

### 第 2 步：部署 Cloudflare Worker 网关（免费）

1. 在 GitHub 为本仓库创建一个 Fine-grained Personal Access Token（仅授权 `dafeiyu-ya/starling-mod-builds` 仓库的 **Actions: Read & write** 与 **Contents: Read & write** 权限；也可按 [SELF-HOSTING.md](SELF-HOSTING.md) 创建专属 GitHub App）。
2. 进入 `worker/` 目录部署到你的 Cloudflare 免费账号：
   ```sh
   cd worker
   npm install
   npx wrangler login
   npx wrangler deploy
   echo "<你的_GITHUB_TOKEN>" | npx wrangler secret put GITHUB_TOKEN
   ```
3. 将 `wrangler deploy` 输出的域名（形如 `https://starling-compile.<你的子域>.workers.dev`）写入 `dafeiyu-ya/starling` 仓库的 `packaging/android/build-server.txt` 并提交即可——所有已安装的汉化版 APK 会自动获取最新地址，**无需重编 APK**！

---

## 进阶说明

完整架构细节、VPS 自托管方案与限流参数见 [SELF-HOSTING.md](SELF-HOSTING.md)。
