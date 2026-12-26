<a href="https://celebrity555.github.io/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/dock-night.svg?v=2">
  <source media="(prefers-color-scheme: light)" srcset="./assets/dock-day.svg?v=2">
  <img src="./assets/dock-night.svg?v=2" width="100%" alt="celebrity555 · 湖畔实验室，长毛虎斑猫在码头上陪你写代码">
</picture>
</a>


### [去湖畔实验室逛逛 ↗](https://celebrity555.github.io/)

点电脑看项目，去小屋读手记，或者摸摸在码头打盹的猫。

我喜欢把自己碰到的小麻烦做成工具。最近，我想给「在我电脑上明明能跑」这句话找个下文。

### [Works On My Machine](https://github.com/celebrity555/works-on-my-machine)　`Node.js`　`零依赖`

把同一个项目放进名字不同的文件夹，反复跑同一条命令。只要错误能复现，工具就会逐字缩短目录名，找出触发它的字符。

**猜猜看，哪个字符让示例程序找不到插件？**

```text
project中文 练习 #1 (副本)🎄/plugin.mjs
```

<details>
<summary>点开看实验结果</summary>

是 **`#`**。把目录名缩到 `project#`，插件依然加载失败。只删掉井号，中文、空格和圣诞树全都留下，程序却跑通了。

示例直接拼接文件 URL，井号之后的部分被当成了 URL 片段。改用 `pathToFileURL` 转换完整路径后，**11 个目录全部通过**。

[看出错与修复的两行代码 ↗](https://github.com/celebrity555/works-on-my-machine/blob/main/fixtures/plugin-loader/main.mjs)

</details>

[中文上手指南](https://github.com/celebrity555/works-on-my-machine/blob/main/README.zh-CN.md)　·　[English README](https://github.com/celebrity555/works-on-my-machine#readme)　·　[分享你遇到的路径问题 ↗](https://github.com/celebrity555/works-on-my-machine/issues/new)
