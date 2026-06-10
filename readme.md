# 我们凭什么相信

> 用寓言讲述证据、推理与判断

本书将科学哲学与统计推断的 67 个核心概念，改写为可独立阅读又彼此呼应的短篇寓言。全书按五个分册组织，正文不出现学科术语，概念映射放在正文后的讲解段。

## 在线阅读

[https://shenzhongchao.github.io/science-fable/](https://shenzhongchao.github.io/science-fable/)

## 本地预览

```bash
pip install mkdocs-material mkdocs-awesome-pages-plugin
mkdocs serve
```

## 发布到 GitHub Pages

```bash
mkdocs gh-deploy
```

然后在仓库 **Settings → Pages** 中选择从 **`gh-pages`** 分支部署。

## 目录结构

```text
.
├── drafts/              # 章节正文
│   ├── index.md         # 全书索引
│   ├── volume-01/       # 第一分册：科学为什么需要边界（01-08）
│   ├── volume-02/       # 第二分册：让理论冒险（09-16）
│   ├── volume-03/       # 第三分册：科学共同体怎样工作（17-34）
│   ├── volume-04/       # 第四分册：从数据到决定（35-51）
│   ├── volume-05/       # 第五分册：证据、信念与行动分开（52-66）
│   └── supplementary/   # 附章（67）
├── reviews/             # 审阅记录
├── concept-map.md       # 概念图谱
├── plan.md              # 写作计划
└── mkdocs.yml           # 站点配置
```
