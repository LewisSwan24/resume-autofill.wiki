# 开发

## 常用命令

| 命令 | 作用 |
|---|---|
| `pnpm dev` | WXT 开发模式 |
| `pnpm build` | 构建扩展到 `.output/chrome-mv3` |
| `pnpm zip` | 打包扩展 |
| `pnpm typecheck` | `wxt prepare`，再对扩展和测试站跑 `tsc --noEmit` |
| `pnpm test` / `pnpm test:watch` | 单元测试（Vitest + jsdom） |
| `pnpm harness:build` | 构建页面内的驱动测试工具 |
| `pnpm test:drivers` | Playwright 驱动测试和整页准确率测试 |
| `pnpm e2e` / `pnpm e2e:headed` | 在测试站上跑端到端，无头 / 有界面 |
| `pnpm visual` | 明暗两套界面截图测试 |
| `pnpm fixtures:dev` / `fixtures:build` / `fixtures:preview` | 测试站的开发、构建、预览（端口 4173） |
| `pnpm capture` | 录制真实网申页面 |
| `pnpm test:captured` | 回放录制的页面并打分 |
| `pnpm accuracy:table` | 生成各平台的准确率表 |
| `pnpm live-check` | 在真实页面上做一次受保护的检查 |

## 测试分几层

| 层 | 位置 | 测什么 |
|---|---|---|
| 单元 | `tests/unit/` | 词典、识别、规划、驱动逻辑、存储、界面组件 |
| 驱动 | `tests/drivers/` | 在真实浏览器里操作各组件库的控件 |
| 端到端 | `tests/e2e/` | 加载构建好的扩展，在三套测试站上完整填写 |
| 回放 | `tests/captured/` | 录制的真实页面，逐字段打分 |
| 截图 | `tests/visual/` | 设置页、侧边栏、悬浮按钮的明暗截图 |

改引擎时，先写一个会因为缺少这个行为而失败的测试，再改代码。

## 录制和回放

真实网站不能每次都去访问，所以把页面录下来离线回放。

```powershell
# 公开页面，无头录制
pnpm capture --ats greenhouse --name sample-a --url <网址>
# 要登录的页面：打开窗口，等你手动登录
pnpm capture --ats workday --name step-1 --url <网址> --login
# 用手机的样子录
pnpm capture --ats moka --name phone-a --url <网址> --device mobile --locale zh-CN --login
```

录制**只加载页面**，不填写、不点击，并会抹掉手机号、证件号和简历内容。录下的文件放在 `fixtures/captured/<平台>/<样本>/`，包括页面的 HAR 和一份 `expected.json`：

| 键 | 含义 |
|---|---|
| `fields` | 每个应该填的字段：选择器、期望值、字段键 |
| `__leaveEmpty` | 应该保持原样的字段（比如申请人自己的答案、隐私勾选框） |
| `__knownGaps` | 已知填不了的字段和原因（比如需要真实网站的搜索服务） |
| `__review` | 应该报告为待确认的字段 |
| `__pageOwn` | 页面自己的输入框（比如搜索框），不算答案 |

`pnpm test:captured` 回放每个样本，用示例简历填写，再和 `expected.json` 逐项对比。**只要有一个字段填错，测试就失败**（`__wrongGuessesMax` 默认为 0）。

`fixtures/captured/` 整个被 `.gitignore` 排除：录的是别人网站的页面，不能放进公开仓库。期望值也只用虚构的示例简历，不用任何真人的资料。

## 实网检查

```powershell
pnpm live-check --url <网址> [--locale en-AU] [--advance]
```

用构建好的扩展和虚构简历在真实页面上跑一次，**所有写入请求都被拦下**。这是在访问别人的网站，偶尔用一次即可。`--advance` 会再点“自动前进到最后一页”，报告停在哪里。

## 持续集成

`.github/workflows/mobile-build.yml` 跑安卓原生单元测试（包括输入法不联网检查），并构建 R8 压缩后的 prod 版 APK 和 AAB。扩展本身的测试目前在本地跑。

## 提交

- 提交说明写清楚改了什么行为，例如 `fix: read a Feishu phone date box that shows Invalid date as empty`。
- 不提交任何真实的个人资料、录制文件或签名密钥。示例数据一律虚构。
