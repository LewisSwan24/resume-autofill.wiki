# 安卓应用

`mobile/` 里的应用叫“网申简历填写”，用 Capacitor 8 构建：界面是 React，需要系统能力的部分（填写浏览器、加密存储、提醒、输入法）是原生 Java。支持 Android 10（API 29）及以上。

## 功能

| 功能 | 说明 |
|---|---|
| 首页 | 粘贴或点选刚复制的职位链接，看最近的投递和快到期的提醒，切换当前简历 |
| 简历和附件 | 和扩展一样的 19 个模块，底部弹出的选择器、系统日期选择器，自动保存 |
| 导入 | 在手机上读取 PDF 和 Word 简历 |
| 填写浏览器 | 在应用里打开网申页面，点按钮填写，看报告，不满意可以撤销。附件从加密存储里上传。多页表单可以自动前进到最后一页 |
| 网申记录 | 公司、职位、状态、截止日期、填写数量，截止前本地提醒 |
| 简历输入法 | 系统键盘，在微信小程序等浏览器进不去的地方输入简历内容 |
| 分享和快捷方式 | 从其他应用分享链接进来；桌面长按快捷方式 |

## 安装 APK

1. 把 `app-dev-release.apk` 拷到手机上打开。
2. 按提示允许从这个来源安装。安卓会提示应用不是从 Google Play 安装的，这是正常的。
3. 要用简历输入法，在应用的 设置 → 简历输入法 里按引导开启。

填写浏览器需要较新的 Android System WebView。WebView 太旧时应用会提示，简历输入法仍然能用。

## 从源码构建

需要 Node.js 和 pnpm、JDK 21、Android SDK（platform 36）。应用会引用仓库根目录 `src/` 里的填写引擎，所以先装根目录的依赖。

```powershell
pnpm i                      # 仓库根目录
cd mobile
npm ci
npm run sync                # 构建界面和页面引擎，复制进安卓工程
cd android
.\gradlew.bat assembleDevRelease
```

| 版本 | 包名 | 用途 |
|---|---|---|
| `dev` | `app.raf.dev` | 日常安装，覆盖手机上已有的开发版 |
| `prod` | `app.raf.app` | 上架用的独立应用（`assembleProdRelease`） |

正式构建用 R8 压缩，版本号来自 `RAF_VERSION_CODE` 和 `RAF_VERSION_NAME`。签名密钥从仓库外的 `keystore.properties` 读取（查找位置见 `mobile/android/app/build.gradle`）。没有这个文件时，用 `.\gradlew.bat assembleDevDebug` 构建调试版。

## 测试

| 命令 | 内容 |
|---|---|
| `pnpm vitest run tests/unit/mobile` | 界面、数据模型和页面桥的单元测试（仓库根目录） |
| `.\gradlew.bat testDevDebugUnitTest` | 原生代码的 JUnit 测试，包括输入法不联网的检查（`mobile/android`） |
| `npx playwright test --config mobile/e2e/playwright.config.ts` | 模拟器上的设备测试，用 `RAF_SERIAL` 指定设备 |

设备测试会清空应用数据、切换输入法，**不要对着你日常用的手机跑**。在真机上跑 `profile.device.spec.ts` 必须先设 `RAF_ALLOW_WIPE=1`。

GitHub Actions 的 “Mobile Release Build & Security Checks” 在推送到 `main` 或 `feat/**` 分支、以及向 `main` 提 PR 时运行，跑原生单元测试，并构建压缩后的 prod 版 APK 和 AAB。

## 限制

- 还没有 iOS 应用。
- 只允许微信登录的网站，在应用的浏览器里登不上。多数校招网站也支持手机号登录；不行的话，在微信里用简历输入法。
- 简历输入法没有中文输入，在网页里也分不出验证码框，所以那里也会显示简历条目。
