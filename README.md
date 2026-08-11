# Prompt For Learning

<div align="center">

**考试速通提示词：把零散课程资料整理成可复习、可推导、可刷题的知识网络。**

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Made for](https://img.shields.io/badge/made%20for-exam%20review-blue)
![Prompt](https://img.shields.io/badge/prompt-ChatGPT-10a37f)
![Output](https://img.shields.io/badge/output-Markdown%20%2F%20PDF-orange)
![Language](https://img.shields.io/badge/language-ZH%20%7C%20EN-lightgrey)

</div>

## ✨ 项目说明

`Prompt For Learning` 是一套面向理科的考试复习提示词，目标是在资料多、时间少、知识散的情况下，帮助使用者快速建立整门课的知识网络并快速进入刷题流程。帮助大学牲们度过期末周。

Prompt For Learning is a set of prompt for preparing the science subjects.Aim to form the knowledge network and quickly get to practice when the time is limted, the materials are too many,and the knowledge is too loose.Helping the beasts of burden pass the exams.

关于网站的建议/想法/问题 都可以在这个仓库下提issue/邮箱我٩( 'ω' ) 欢迎一起把这个项目打磨成真正适合考前救急的学习工具 (ง •̀_•́)ง

这套提示词的核心思路是：

> **先构建知识网络，再压缩成可打印复习总图。**

也就是先让 AI 完整识别课程资料、知识关系、公式体系、重要性和题型信号，再把这些内容压缩成适合复习调用的 Markdown / PDF 总图。帮助你更快进入“理解主线 -> 调用公式 -> 刷题迭代”的状态。

## 🚀 使用方法

本项目主要面向 ChatGPT 用户。需要先准备资料再进行生成

先准备你的数据
### 1. 可识别资料
- 课程大纲 
- PPT / 讲义
- 老师笔记 / 学长学姐笔记 / 自己的课堂笔记
- 作业 / 例题 / 课后习题 / 小测 / 旧题
- 手绘思维导图

资料越完整，AI 越容易判断主线、组织知识。

### 2. 生成知识网络

使用 **知识网络构建提示词**，让 ChatGPT 先完成资料识别和讲解。

可以这样写prompt：

```text
根据这份“知识网络构建提示词”以及我上传的资料，给我讲解一下这门课程
```

### 3. 再生成复习总图

使用 **思维导图生成提示词**，并配合前一步得到的知识网络结果，让 ChatGPT 生成 可打印复习总图。

可以这样写prompt：

```text
根据前面形成的知识网络，以及这些资料，帮我生成复习总图
```


## 📦 生成产物说明

本项目的生成产物主要有两类：**知识网络讲解文案** 和 **竖向 Markdown / PDF 复习总图**。

| 产物               | 主要作用                          | 优势                                                                    |
| ---------------- | ----------------------------- | --------------------------------------------------------------------- |
| 知识网络讲解文案         | 把资料重组为概念、公式、模型、题型之间的关系网络      | 不按目录机械复述；先做资料管理；区分主线资料、补充资料、习题来源和大纲来源；每个小结都说明重要性、符号、公式、推导点睛和限制条件。     |
| 竖向 Markdown 复习总图 | 把完整知识网络压缩成可打印、可回忆、可刷题前快速定位的总图 | 不做横向树状图；按整科知识闭环组织；每个 branch 有核心链；重点保留公式 / 方法 / 定理 / 结论 / 重要概念 / 典型模型。 |

相比普通课程总结，我这套产物更强调：

- **关系优先**：并非知识点罗列，而是概念、公式、模型和题型如何互相连接。
- **可推导性**：遇到记忆模糊的公式时，可以从概念关系、公式来源和限制条件反推回来。考试经常忘东西好吧orz
- **复习友好**：思维导图就是不想重新去翻讲解：）
## 🗓️ 后续更新说明

后续计划我会逐步补充：

- [ ] 中文提示词与英文提示词的稳定版本
- [ ] Claude、Gemini 等其他 AI 平台的适配版提示词
- [ ] 不同课程的样例输入资料与样例输出
- [ ] 已生成的思维导图 PDF / Markdown 示例
- [ ] 根据 Issue 反馈继续优化提示词结构

如果你在使用中遇到资料乱，生成结果差等情况，欢迎开 Issue
>由于dz最近需要忙其他东西可能不会很快地更新这个repo

如果你急需某门课的样例，也可以直接dd我,我会速速更新💪💪：

```text
yunxiangleifdu@gmail.com
```


