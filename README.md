# technique-blogs

本项目致力于持续沉淀技术学习与实践过程中的经验、思考与总结，以文章为载体对相关内容进行记录、归纳与复盘，并通过系统化写作与整理，逐步构建可检索、可复用、可持续积累的技术知识库；同时依托 GitHub 与 Gitee 双平台托管，降低单一平台风险，兼顾版本管理、数据备份与公开分享，既便于个人回顾复盘，也方便对外交流与知识传播，从而提升技术沉淀的可靠性、可维护性与共享效率。

记录技术学习与实践的博客文章仓库，源码同时托管在 [GitHub](https://github.com/myth8/technique-blogs) 与 [Gitee](https://gitee.com/crzzx/technique-blogs)。

## 目录结构

```text
.
├── README.md      # 仓库说明
├── LICENSE        # MIT 许可证
└── posts/         # 博客文章（按主题/日期组织）
```

## 写作约定

- 每篇文章一个独立 Markdown 文件，放在 `posts/` 下，按主题分目录。
- 文件名使用小写英文与连字符，例如 `posts/git/dual-push.md`。
- 文首使用 front matter 记录标题、日期与标签：

```markdown
---
title: 一条命令同时推送 GitHub 与 Gitee
date: 2026-12-15
tags: [git, workflow]
---
```

## 分支与推送

- 主分支为 `master`。
- 本地 `origin` 配置了双推送地址，执行一次 `git push` 即可同时更新 GitHub 与 Gitee。

## License

[MIT](./LICENSE)
