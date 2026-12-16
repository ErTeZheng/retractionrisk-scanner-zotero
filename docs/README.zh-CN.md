# RetractionRisk Scanner for Zotero

[English](../#english) · [简体中文](../#简体中文) · [日本語](../#日本語) · [Español](../#español) · [Français](../#français) · [Deutsch](../#deutsch)

在 Zotero 文献列表中查看撤稿状态、PubPeer 评论、X 和 Bluesky 负面提及及颜色警示。

### 安装

> **升级时，请直接安装新版 .xpi 文件覆盖旧版。不要先卸载旧版。**

打开本仓库的 Releases 页面，下载最新版本的 .xpi 安装包。在 Zotero 中打开 Tools → Plugins，点击齿轮，选择 Install Add-on From File，选择下载的文件。不要使用 GitHub 自动生成的 Source code 压缩包安装。

### 颜色警示

| 颜色 | 警示条件 |
| --- | --- |
| 深红 | 撤稿或关注声明。 |
| 红 | PubPeer 有评论且 X/Bluesky 有负面提及，或有学术侦探提及。 |
| 黄 | 有 PubPeer 评论，或 X＋Bluesky 负面提及合计至少 50。 |
| 灰 | 未达到上述警示条件。 |

红色优先于黄色；保留白名单和新闻/社论排除规则，缺失数据单独显示。

PubPeer 或社交媒体上的批评仅供进一步核查，不代表已经证实学术不端或应当撤稿。

### 兼容性

当前安装包允许 Zotero 7–10。

### 数据使用

查询会将 DOI 发送给网站、PubPeer 和 OpenAlex 等服务；不上传 PDF、笔记或整个文献库。

### 仓库内容

本仓库提供文档与安装包。
