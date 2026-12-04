# 项目交接：Listen1 Android 维护线（v0.8.1）

## 1. 背景

维护 Listen1 音乐播放器 Android 版，fork 自官方 `listen1/listen1_mobile`（React Native 0.59）。
本维护线在 Windows 端 v2.34 修复之后建立，目标是建立独立的 Android 构建发布能力，
并评估 Windows 端修复能否对等迁移到 Android（结论见下）。

## 2. 仓库与远端

| 角色 | 说明 | 远端 |
|---|---|---|
| 可写 | Android 维护线源码 | `origin` = XeroChina/listen1_mobile（fork） |
| 只读参考 | 官方 Android 源码 | `upstream` = listen1/listen1_mobile |

- 推送一律用 `git push fork master:refs/heads/master`（或 `git push origin master`，origin 即 fork）。
- GitHub 认证：`gh auth login` 已完成（repo scope，凭据在 Windows 凭据管理器）。

## 3. 功能对等迁移评估

对照 Windows 端 v2.34 修复与 Android mobile 现状：

| Windows 端修复 | Android mobile 现状 | 评估 |
|---|---|---|
| 网易云 `os` cookie 修复（eapi 无损链接被 CDN 403） | 走 weapi + 游客态标准音质（`level:'standard'`/`aac`），无 cookie 管理、无登录态 | **无对等场景，无需移植**。根因不同：Windows 修的是 eapi 无损链接因 cookie 未携带被 403；mobile 走 weapi 标准音质，不触发 `authSecret` 签名链接，不存在同一个 bug。 |
| 咪咕登录态修复 | mobile 无咪咕 provider（`client.js` 中 `// import migu` 注释） | **已隐藏，无需改动**。平台列表由 `enabledProvider` 动态生成，咪咕入口天然不出现。 |
| 检查最新版本改用 fork 仓库 | mobile 无版本检查 UI | 不适用，无对应功能。 |
| 自动更新指向 fork | Electron 特有 | 不适用。 |
| GitHub Actions 构建 | mobile 已有 `build.yml`（APK 构建） | **已适配**，指向 fork、加 `workflow_dispatch`、升级构建环境、配置独立签名。 |

**核心结论**：Windows 端最关键的修复（网易云 cookie / 无损播放）在 Android **没有对等场景**。
真正的对等迁移落在工程层面——建立 fork、适配 CI、文档化评估结论。

## 4. 咪咕隐藏结论

咪咕在 mobile 端**已隐藏，无需代码改动**：
- `src/api/client.js` 中 `// import migu from './provider/migu';` 为注释，咪咕 provider 未加载。
- 平台列表由 `Client.getPlatformArray()` 从 `enabledProvider` 动态生成
  （见 `src/views/playlist/playlist-tabs.screen.js`），咪咕入口天然不出现。

## 5. 签名信息

- fork 生成**全新** release keystore + passphrase，GPG 加密后存于
  `.github/scripts/my-release-key.keystore.gpg`，passphrase 存于 fork GitHub secrets
  （`LARGE_SECRET_PASSPHRASE`）。
- **不复用上游密码**，独立安全。
- **签名身份与上游不同**：用户装了上游签名的旧版后，新版**无法覆盖安装**，需卸载重装。
- keystore 自身密码存于 `android/gradle.properties`（`MYAPP_UPLOAD_STORE_PASSWORD` /
  `MYAPP_UPLOAD_KEY_PASSWORD`），与 GPG 解密 passphrase 相互独立（双密码方案）。
- CI 中 `.github/scripts/decrypt_secret.sh` 用 GPG 解密 keystore 后再签名构建。

## 6. 构建环境说明

采用**层次 1**升级：仅升级 CI 构建环境，不升级 RN 框架、不改业务代码与依赖版本。

- Node 14（`actions/setup-node@v4`）
- JDK 8（Temurin，`actions/setup-java@v4`）
- Android SDK：显式安装 `platforms;android-28` + `build-tools;28.0.3`，接受 SDK license
- Gradle 仓库：`jcenter()` → `mavenCentral()`（jcenter 已停服）
- 触发：push `master` + `workflow_dispatch`
- 产物：`app-release.apk`（上传为 artifact）

**未升级 RN 框架本身**（RN 0.59 → 最新属独立大项目，不在本次范围）。

## 7. 常用命令

```powershell
# 触发 / 查看构建
gh workflow run "react-native-android-build-apk" --repo XeroChina/listen1_mobile
gh run list --repo XeroChina/listen1_mobile --limit 5
gh run watch --repo XeroChina/listen1_mobile --exit-status

# 下载产物
gh run download --repo XeroChina/listen1_mobile -D <dir>

# 推送
git -C mobile push origin master:refs/heads/master

# 重新生成 keystore（如需）
# 需 JDK 8，keytool -genkeypair -keystore my-release-key.keystore -alias my-key-alias ...
# 然后 gpg 加密覆盖 .github/scripts/my-release-key.keystore.gpg，更新 gradle.properties 密码
```

## 8. 当前发布状态

- 版本号：`0.8.1`（保持不变，待有实际功能变更再提）。
- CI：`build.yml` 已配置，推送/手动触发后构建签名 release APK。
- 首次构建验证：需推送后在 GitHub Actions 确认 APK 构建成功、产物上传、签名有效。
