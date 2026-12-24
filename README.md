# dsh-share-image

**主页**：https://github.com/yuwang/dsh-share-image

[![test](https://github.com/yuwang/dsh-share-image/actions/workflows/test.yml/badge.svg)](https://github.com/yuwang/dsh-share-image/actions/workflows/test.yml)
[![npm version](https://img.shields.io/npm/v/dsh-share-image)](https://www.npmjs.com/package/dsh-share-image)
[![downloads](https://img.shields.io/npm/dt/dsh-share-image)](https://www.npmjs.com/package/dsh-share-image)
[![GitHub issues](https://img.shields.io/github/issues/yuwang/dsh-share-image)](https://github.com/yuwang/dsh-share-image/issues)
[![license](https://img.shields.io/github/license/yuwang/dsh-share-image)](https://github.com/yuwang/dsh-share-image/blob/main/LICENSE)

**对话分享图片**：在 DeepSeek Harness 的会话右上角，把选中的消息或整个会话生成可分享的 PNG 图片。支持浅色/深色主题、思考与工具调用开关、预览、复制到剪贴板与下载。

**Share conversation as image**: pick messages or a whole conversation in DeepSeek Harness and render them as shareable PNG images.

如果它帮到你，欢迎到 [GitHub](https://github.com/yuwang/dsh-share-image) 点个 Star、到 [Issues](https://github.com/yuwang/dsh-share-image/issues/new) 提问题，也欢迎直接提交 PR。

---

## 它提供什么

会话标题栏右侧的「分享」按钮会打开分享对话框：

| 功能 | 说明 |
| --- | --- |
| 选择消息 | 默认全选；按会话顺序列出你的消息、问答卡片和每轮的最终回复，可全选或清空。 |
| 完整历史 | 打开对话框时先加载该会话的全部历史，不用手动往上滚；加载期间按钮显示「加载中…」。 |
| 图片选项 | 包含思考过程、包含工具调用；浅色 / 深色主题。 |
| 生成图片 | 在浏览器本地用 Canvas 2D 渲染为 PNG；按消息自动分页，默认宽 1800px（900px 逻辑宽度 @2x），内容过高时会整体缩小。 |
| 预览与导出 | 每页可预览、复制或下载；可一次下载全部页面。 |

列表只保留对话里真正能看懂的内容：你的消息气泡、问答卡片（问题头 + 问题 + 回答）、每轮最终回复；模型中间过程文本与注入上下文不会混进来。默认不包含思考过程和工具调用，勾选后才补回对应轮的这些内容。

生成的图片样式：顶部是会话标题、生成时间和消息数；你的消息与问答卡是右侧浅蓝气泡，带时间；下面有「已完成，用时 …」行；最终回复按 Markdown 渲染（标题、列表、代码块、表格、引用、链接文本等）。多页时只在右下角保留页码，不显示品牌页眉或页脚。

## 用起来是什么样

1. 打开一个会话，点右上角「分享」。
2. 等待历史加载完成，在列表里保留想分享的消息（默认全选）。
3. 按需勾选「包含思考过程」「包含工具调用」，选择浅色或深色主题。
4. 点「生成图片」，在下方预览里逐张复制 / 下载，或点「下载全部」。

长会话会按消息边界分页。图片与文件附件不渲染原文件，只显示为带图标的小标签：图片显示「图片」，文件显示文件名。

## 安装

从 npm 装（发布后推荐，预构建，装得快）：

```bash
dsh plugin add dsh-share-image
```

从 GitHub 装（拿到的是仓库最新代码）：

```bash
dsh plugin add git+https://github.com/yuwang/dsh-share-image
```

也可以在 DSH 的 Plugins 页面里装：

- **插件 → 发现 → 搜索** `dsh-share-image` → 安装
- **插件 → 添加插件 → 输入准确包名** `dsh-share-image` → 安装

本地开发时用目录安装：

```bash
dsh plugin --profile desktop add /path/to/dsh-share-image
```

或 **插件 → 添加插件 → 选择插件目录**。装好并启用即可，不需要配置。

## 已知限制

- **仅 Web 客户端**：桌面应用和浏览器里的 DSH 界面会加载；纯终端 profile 不适用。
- **默认只显示每轮最终回复**：中间过程文本和工具活动不展示；勾选「包含思考过程」或「包含工具调用」后，才会把该轮对应内容加到最终回复前。
- **图片与文件仅占位**：显示为带图标的小标签，文件名过长会截断；不会绘制真实图片或文件内容。
- **打开分享时加载全部历史**：长会话需要等待；加载期间「分享」按钮显示「加载中…」。分享内容在打开对话框时抓取，之后产生的新消息需关闭后重新打开。
- **单条超长消息不跨页拆分**：会整条放在同一页，并可能让整张图片按比例缩小，以适配单张画布。
- **复制依赖浏览器能力**：需要支持 `ClipboardItem` 与剪贴板权限；不支持或没有权限时请用下载。

## 数据与权限

- 不发起网络请求，不读写凭据，不修改会话日志或会话内容；只读取当前会话用于渲染。
- 不额外保存插件数据或设置；关闭对话框后释放生成的图片对象 URL。
- 为补齐历史，会在打开对话框时通过 DSH 的会话历史接口加载更早的分页到当前会话视图。
- 复制使用浏览器剪贴板的 `navigator.clipboard.write` 写入 PNG；下载由浏览器处理。

## 开发与发布

```bash
node --check index.js
node --check client.js
npm test
```

推送到 `v*` tag 后，`.github/workflows/publish.yml` 会检查 tag 与 `package.json` 版本一致，运行检查、发布 npm 包（需要先在 npm 为该包配置 Trusted Publishing，并在仓库变量中设置 `NPM_TRUSTED_PUBLISHING=true`），并用 `CHANGELOG.md` 中对应版本的段落创建 GitHub Release。也可以手动执行 `npm publish --access public`。

## 链接

- 仓库：https://github.com/yuwang/dsh-share-image
- 发布：https://github.com/yuwang/dsh-share-image/releases
- 问题：https://github.com/yuwang/dsh-share-image/issues
- npm：https://www.npmjs.com/package/dsh-share-image

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md)。

## 许可证

MIT，见 [LICENSE](./LICENSE)。

---

## English

**Share conversation as image** adds a **Share** button to the DSH session header. Pick messages or the whole conversation and render them as PNG images locally with Canvas 2D.

- Automatically loads the complete session history before listing messages.
- Lists user messages, question-and-answer cards, and each turn's final assistant reply; intermediate process text and injected context are excluded.
- Optional thinking and tool-call blocks, light and dark image themes.
- Preview pages, copy a page to the clipboard, or download single pages / all pages.
- Images and file attachments appear as small labeled chips; the original media is not rendered.
- No network requests, no plugin storage, and no session writes.

### Install

```bash
dsh plugin add dsh-share-image
# or
dsh plugin add git+https://github.com/yuwang/dsh-share-image
```

Or use **Plugins → Add plugin** with the package name or a local plugin directory. No configuration is required.

### Development

```bash
node --check index.js
node --check client.js
npm test
```

See [CHANGELOG.md](CHANGELOG.md) and [LICENSE](./LICENSE).
