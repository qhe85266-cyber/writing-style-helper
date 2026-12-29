# 文稿室 · 写作风格助手

选择受众、语气、篇幅和需要避开的词，文稿室会根据同一份简报给出三份草案。你可以驳回、修改，再决定哪一份可以导出。

[查看演示源码](https://github.com/qhe85266-cyber/writing-style-helper/tree/a8037ce6b3cac91eb4fd0000ed5629ff47041939) · [下载源码 ZIP](https://github.com/qhe85266-cyber/writing-style-helper/archive/a8037ce6b3cac91eb4fd0000ed5629ff47041939.zip) · [操作说明](https://github.com/qhe85266-cyber/writing-style-helper/blob/a8037ce6b3cac91eb4fd0000ed5629ff47041939/使用说明书.md) · [开发记录](https://github.com/qhe85266-cyber/writing-style-helper/pull/1)

![文稿室根据发布说明的写作简报生成三个角度不同的草案](preview.png)

## 试一遍

1. 选择「发布说明」，点「生成三份草案」，比较场景、对话和前后对照三种开头。
2. 试着驳回一轮，写下原因。下一轮会列出对反馈的处理方式。
3. 选一份草案，点「采纳定稿」，在编辑区修改一句话。点击「确认定稿」后才能导出 Markdown。

草案由本地规则拼装，无需模型密钥。简报和编辑状态保存在浏览器的 `sessionStorage` 中。

## 本地运行

使用 Node.js 22.16 或更高版本。上面的源码链接指向已验证的演示版本 `a8037ce`。下载后解压，进入含有 `package.json` 的目录，运行以下命令。

```sh
npm ci
npm run dev
```

打开终端显示的本地地址。可以用 `npm run build` 检查类型并生成生产版本。

用 Git 获取同一版本时，可执行以下命令。

```sh
git clone https://github.com/qhe85266-cyber/writing-style-helper.git
cd writing-style-helper
git switch --detach a8037ce6b3cac91eb4fd0000ed5629ff47041939
```

项目使用 React、TypeScript 和 Vite 构建。许可见 [MIT](https://github.com/qhe85266-cyber/writing-style-helper/blob/a8037ce6b3cac91eb4fd0000ed5629ff47041939/LICENSE)。
