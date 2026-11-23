# 架构

## 两端共用一个核心

```mermaid
flowchart TB
    subgraph Core["共享核心 src/"]
        Schema["schema：简历模型（Zod）"]
        Dict["dictionary：双语词典、选项、地名"]
        Engine["engine + fill：扫描、识别、规划、填写、报告"]
        Drivers["drivers + adapters：组件库、平台、站点"]
        Import["import：离线 PDF / Word"]
    end
    subgraph Ext["Chrome 扩展（WXT + React，MV3）"]
        BG["background"]
        CS["content script（每个框架）"]
        Pages["options / sidepanel / 悬浮按钮"]
    end
    subgraph Mobile["安卓应用（Capacitor）"]
        App["mobile/app：界面"]
        Inject["mobile/inject：注入页面的引擎"]
        Native["原生：保险库、填写浏览器、输入法"]
    end
    Core --> Ext
    Core --> Mobile
```

## 一次填写经过哪些步骤

| 步骤 | 代码 | 做什么 |
|---|---|---|
| 扫描 | `src/engine/scan.ts`、`discover.ts`、`shadow.ts`、`visibility.ts` | 找出可见的输入控件，包括开放的 Shadow DOM |
| 读证据 | `src/engine/evidence.ts` | 每个控件的标签、占位符、附近文字、所在区块的标题 |
| 分组 | `src/engine/grouping.ts`、`addButtons.ts` | 把控件归进区块和卡片（第几段教育、第几段实习），找到每个区块的“添加”按钮 |
| 识别 | `src/engine/classify.ts`、`assign.ts` | 用双语词典给每个控件打分，在一个表单里分配字段键，同分时宁可不分配 |
| 规划 | `src/engine/plan.ts` | 决定每个控件填什么值、要几张卡片、哪些字段只报告不填写 |
| 补卡片 | `src/fill/ensureCards.ts` | 点“添加”按钮，直到卡片够用 |
| 填写 | `src/fill/runFill.ts`、`runStep.ts` | 逐个通过驱动写入，每个结果都从页面读回核对 |
| 报告 | `src/fill/report.ts`、`highlight.ts` | 边框、摘要卡片、侧边栏报告 |

站点适配器（`src/adapters/`）可以在识别之前替换或补充这些步骤，比如 Workday 的问题组件、校招门户的特殊结构。

## 驱动

驱动负责“怎么把一个值写进这个控件”，以及“这个控件现在显示的是什么”。

- `src/drivers/native/`：原生 HTML 控件
- `antd*.ts`、`element/`：Ant Design 和 Element Plus
- `aria.ts`、`searchBox.ts`、`dropdown.ts`、`asyncCascader.ts`、`virtualScroll.ts`：通用的下拉、搜索、异步级联、虚拟滚动列表
- `wheel.ts`：手机上的滚轮选择器
- `moka.ts`、`mokaMobile.ts`、`feishu.ts`、`feishuDesktop.ts`、`feishuMobile.ts`、`beisen.ts`、`workday/`：平台专用

## 跨框架

后台（`src/background/`）为每个标签页列出全部框架，向每个框架收集认出的字段，再按框架裁剪简历（`subset.ts`）。一个框架在规定时间内没有回应就跳过。还在填写的框架每两秒报一次进度，后台收到就继续等，长表单的报告不会因为超时丢掉。

多页表单由 `autoAdvance.ts` 和 `wizardSession.ts` 推进：按页面自己的“下一步”，等下一页出现，再填一次，到最后一页或需要你处理时停下。

## 简历模型

`src/schema/` 用 Zod v4 定义简历：19 个模块，字段键形如 `education.school`、`attachments.portfolio`。`src/schema/fieldKeys.ts` 是所有字段键的清单，`migrations` 负责旧数据升级。`src/editor/` 是编辑器的纯逻辑，扩展和安卓应用共用。
