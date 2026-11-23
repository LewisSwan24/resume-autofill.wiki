# 安装与上手

## 需要什么

- Node.js 22 或更新版本，以及 pnpm
- Chrome 114 或更新版本（侧边栏需要）

## 构建并加载扩展

```powershell
git clone https://github.com/LewisSwan24/resume-autofill.git
cd resume-autofill
pnpm i
pnpm build          # 输出到 .output/chrome-mv3
```

1. 打开 `chrome://extensions`，开启右上角的 **开发者模式**。
2. 点 **加载已解压的扩展程序**，选择 `.output/chrome-mv3` 文件夹。
3. 以后每次重新 `pnpm build`，在扩展卡片上点刷新图标即可更新。

第一次安装会打开欢迎页，并预置两份**虚构的**示例简历：一份中文（`zh-CN`），一份英文（`en-AU`）。这两份只是演示用的，请换成你自己的。

## 填进你自己的简历

从扩展图标、侧边栏或摘要卡片打开**设置页**：

- 直接在 19 个模块里填写，改动会自动保存；
- 或者导入一份 PDF / Word 简历，逐项核对后保存（见 [简历资料](Resume-Data)）；
- 在“附件”里放好简历 PDF、证件照、成绩单和作品集文件。

## 填第一张表

1. 打开一个网申页面。
2. 点工具栏图标打开侧边栏，选好要用的简历（`中 / EN` 开关可以切换中英文简历）。
3. 点页面右下角的悬浮按钮。按钮可以拖动，每个网站都会记住按钮的位置；也可以用 `Alt` + 方向键移动。
4. 看页面上的边框和摘要卡片，把黄色、红色的字段处理一下（见 [填写报告](Fill-Report)）。
5. 自己检查一遍，再自己点提交。

## 先在测试页上试

仓库自带三套测试页，覆盖原生 HTML、Ant Design 和 Element Plus：

```powershell
pnpm fixtures:build
pnpm fixtures:preview     # 固定端口 4173
```

| 页面 | 地址 | 对应示例简历 |
|---|---|---|
| 原生 HTML（英文） | <http://localhost:4173/native/>（内嵌 iframe） | 英文示例简历 |
| Ant Design（中文） | <http://localhost:4173/antd/> | 中文示例简历 |
| Element Plus（中文） | <http://localhost:4173/element/> | 中文示例简历 |
