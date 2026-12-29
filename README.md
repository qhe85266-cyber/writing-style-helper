# 文稿室 · 写作风格助手

选择受众、语气、篇幅和需要避开的词，文稿室会根据同一份简报给出三份草案。你可以驳回、修改，再决定哪一份可以导出。

[使用说明](使用说明书.md) · [源码](src/) · [本地运行](#本地运行)

![文稿室根据发布说明的写作简报生成三个角度不同的草案](.github/preview.png)

## 试一遍

1. 选择「发布说明」，点「生成三份草案」，比较场景、对话和前后对照三种开头。
2. 试着驳回一轮，写下原因。下一轮会列出对反馈的处理方式。
3. 选一份草案，点「采纳定稿」，在编辑区修改一句话。点击「确认定稿」后才能导出 Markdown。

草案由本地规则拼装，无需模型密钥。简报和编辑状态保存在浏览器的 `sessionStorage` 中。

## 本地运行

推荐 Node.js 22.16 或更高版本。

```sh
git clone https://github.com/qhe85266-cyber/writing-style-helper.git
cd writing-style-helper
npm ci
npm run dev
```

打开终端显示的本地地址。可以用 `npm run build` 检查类型并生成生产版本。 构建完成后可用 `npm run preview` 本地预览。

## 实现方式

[预设简报](src/data/presets.ts)提供不同写作任务。[草稿生成逻辑](src/lib/engine.ts)根据参数和驳回理由组合文本，[导出逻辑](src/lib/markdown.ts)把定稿放在前面，稿签和决策记录附在文后。

项目使用 React、TypeScript 和 Vite 构建，采用 [MIT 许可](LICENSE)。
