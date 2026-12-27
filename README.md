# [![简历对位 · Resume and Job Description Matcher · 对照一份岗位和简历](ross-guide/cover.svg)](https://resume.aiross.wang/)

**[对照一份岗位和简历 ↗](https://resume.aiross.wang/)** · [个人主页](https://aiross.wang/projects/resume-workbench) · [GitHub 版](https://wym671222-cyber.github.io/resume-workbench/)

岗位要求「完整交付过 AI 产品」，简历里写着「组织了 12 位客服试用知识库」。这句话能证明你做过试点，离证明完整交付还差什么？打开简历对位，用一份虚构简历逐条找证据。

**先用虚构资料试一遍。** [跟图操作请用 GitHub 体验版](https://wym671222-cyber.github.io/resume-workbench/)，刷新后清空。个人主页的完整版会在当前浏览器保存资料。

[![简历对位界面全览](ross-guide/overview.png)](https://wym671222-cyber.github.io/resume-workbench/)

左侧两栏放招聘要求和简历原文。生成分析后，右侧会逐条列出任职要求、加分项和岗位职责。

## 把一次知识库试点讲清楚

1. 打开 GitHub 体验版，点「试用示例」载入虚构的 AI 产品经理岗位和简历。
2. 点「生成分析」，在右侧找到 RAG 知识库相关要求，读一遍它引用的简历原句。
3. 再看「暂缺简历佐证」的条目。试点之后有没有上线？谁验收、看了哪些指标？把还答不出来的部分记下来。
4. 点「查看投递稿」，核对哪些句子有材料支持。缺证据的地方先保留为面试准备问题。

[![简历对位 · 把一次知识库试点讲清楚](ross-guide/detail.png)](https://wym671222-cyber.github.io/resume-workbench/)

同一段项目经历，可以支持你参与过 RAG 评测，却还不足以说明你负责过整个交付。右侧同时保留了原句和证据缺口。

> 讲项目时，先说「我做了什么」，再补一句「用什么判断结果」。如果只做到了试点，就把试点的范围和发现写具体。

## 还能怎样用

| 想解决的问题 | 可以从这里开始 |
| --- | --- |
| 拆解一份 JD | 分别列出任职条件、加分项和工作职责，逐项阅读。 |
| 找出证据缺口 | 对照简历原句和待补充提示，判断哪一条还需要具体事例。 |
| 准备投递和面试 | 切换简历优化、排版预览和面试准备，检查草稿并梳理待回答的问题。 |

### 个人主页和 GitHub 体验版会互相同步简历吗？

两处独立运行。个人主页工具会在当前浏览器保存资料，GitHub 体验版刷新后清空。使用示例就能走完这里的练习。

## 使用范围

GitHub Pages 版使用本地示例分析，刷新页面会清空输入。请只使用虚构材料，勿上传真实简历或联系方式。匹配结果用于辅助核对，经历和数字须由本人确认。

## 本地预览

在 macOS 或 Linux 上准备 Git 和 Python 3，复制下面整段命令，即可预览仓库里的静态页面。启动后打开 [本地预览](http://127.0.0.1:8080/resume-workbench/)，按 `Ctrl+C` 停止。

```sh
git clone --depth 1 https://github.com/wym671222-cyber/resume-workbench.git
cd resume-workbench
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

可检索的任务包括「用示例简历逐条对照岗位要求和加分项」、「模拟 JD 拆解和面试准备」。

compare a sample resume against a job description · browser resume matcher with evidence gaps and interview preparation

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

基于 oopooa 的 [OpResume](https://github.com/oopooa/opresume) 制作。详见 [MIT 许可](LICENSE.txt) 和 [第三方声明](THIRD-PARTY-NOTICES.txt)。

**[打开「简历对位」↗](https://resume.aiross.wang/)**　·　[个人主页](https://aiross.wang/projects/resume-workbench)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)
