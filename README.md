[![简历对位 · Resume and Job Description Matcher](ross-guide/cover.svg)](https://wym671222-cyber.github.io/resume-workbench/)

# 简历对位 · Resume and Job Description Matcher

**[在线体验 ↗](https://wym671222-cyber.github.io/resume-workbench/)**　·　[使用示例](#使用示例)　·　[Agent 指南](AGENTS.md)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)

一份岗位描述往往混着职责、任职要求和加分项。简历对位把它们分开，逐条展示能支撑这些要求的简历原文，帮助求职者判断哪些地方已经说清楚、哪些地方还需要补证据。用内置的虚构样例就能完成练习。

[![简历对位界面全览](ross-guide/overview.png)](https://wym671222-cyber.github.io/resume-workbench/)

左侧两栏分别放岗位描述和简历，右侧显示岗位拆解。第一次打开时，点右上角「试用示例」即可填入虚构资料。

## 适合做什么

| 如果你想 | 可以这样用 |
| --- | --- |
| 拆解一份 JD | 分别列出任职条件、加分项和工作职责，逐项阅读。 |
| 找出证据缺口 | 对照简历原句和待补充提示，判断哪一条还需要具体事例。 |
| 准备投递和面试 | 切换简历优化、排版预览和面试准备，检查草稿并梳理待回答的问题。 |

## 使用示例

1. 点「试用示例」，加载虚构的企业 AI 产品经理岗位和配套简历。
2. 点「生成分析」，查看右侧的任职要求、加分项和岗位职责。
3. 对照 RAG 知识库试点的简历原文，再看哪些要求标出了「暂缺简历佐证」。
4. 点「查看投递稿」，结合上一步找到的证据检查草稿，把证据不足之处列为面试准备问题。

![简历对位操作示例](ross-guide/detail.png)

同一份虚构简历里，RAG 评测要求有对应的项目原文，而完整交付经历仍显示缺少佐证。两处结果提示你该回到哪些段落核对。

## 使用范围

GitHub Pages 版使用本地示例分析，刷新页面会清空输入。请只使用虚构材料，勿上传真实简历或联系方式。匹配结果用于辅助核对，经历和数字须由本人确认。

## 本地预览

下载本仓库并在仓库根目录执行以下命令，用浏览器打开 [本地预览](http://127.0.0.1:8080/resume-workbench/)。

```sh
site=$(mktemp -d)
ln -s "$PWD/." "$site/resume-workbench"
python3 -m http.server 8080 --bind 127.0.0.1 --directory "$site"
```

## 给 AI Agent 的检索入口

使用隔离浏览器，在首页点击「试用示例」和「生成分析」。检查任职要求下同时出现「简历原文」与「暂缺简历佐证」，刷新后确认岗位描述框为空。只处理内置虚构样本，输出时将要求与原句一一对应，证据缺失处用待核实问题代替编造的经历。

- [index.html](./index.html)　体验版入口及前端资源引用
- [editor.html](./editor.html)　跳转到简历编辑区
- [editor/index.html](./editor/index.html)　编辑区目录入口
- [LICENSE.txt](./LICENSE.txt)　上游项目许可文本
- [THIRD-PARTY-NOTICES.txt](./THIRD-PARTY-NOTICES.txt)　第三方软件与许可清单

可检索的任务包括 「用示例简历逐条对照岗位要求和加分项」、「模拟 JD 拆解和面试准备」。

compare a sample resume against a job description · browser resume matcher with evidence gaps and interview preparation

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

基于 oopooa 的 [OpResume](https://github.com/oopooa/opresume) 制作。详见 [MIT 许可](LICENSE.txt) 和 [第三方声明](THIRD-PARTY-NOTICES.txt)。
