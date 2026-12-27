# 按任务选用 Agent Skills

要交付一页产品方向、带验收条件的需求文档，还是一份可以追溯来源的调研？从下表选一个任务即可。每个技能有独立说明，额外工具和授权在最后一列。

| 想完成什么 | 选哪个 | 准备什么 |
|---|---|---|
| 用一页纸讨论产品方向 | [one-pager-doc](one-pager-doc/SKILL.md) | 用户、任务、证据和待定问题。[填写模板](one-pager-doc/references/one-pager-template.md) |
| 写可验收的需求 | [prd-doc](prd-doc/SKILL.md) | 主要流程、限制与关键例外。先写本地草稿，飞书发布另需授权 |
| 判断数据能否支持结论 | [research-doc](research-doc/SKILL.md) | 要回答的问题、样本和出处。画图及写入飞书分别需要工具 |
| 润色或评审一份文稿 | [elegant-docs](elegant-docs/SKILL.md) | 原稿、读者和用途。无需外部工具 |
| 把操作指南整理成表格 | [table-docs](table-docs/SKILL.md) | 要保留的原文。按类型、事项、说明重排 |
| 整理简历与个人主页 | [personal-brand-builder](personal-brand-builder/SKILL.md) | 经历和职责。编译 LaTeX 或发布网站另需对应工具 |
| 归集发票并核对汇总 | [invoice-archive](invoice-archive/SKILL.md) | 已获准处理的文件。提取 PDF 需 pypdf，邮箱接入单独配置 |
| 录入创作者公开数据 | [creator-stats](creator-stats/SKILL.md) | 主页清单、本人登录的浏览器和可用的 Chrome 扩展 |

## 用一个例子选工具

同一个问题在不同阶段需要不同的文档。假设用户点了两次“导出”，却不知道第一份文件是否还在生成。

- 方向会上，用 **one-pager-doc** 写清目标用户、问题和最想验证的假设。
- 确定开发后，用 **prd-doc** 约定处理中、已完成、失败三种状态，并写出下面的验收样例。
- 上线复盘时，用 **research-doc** 比较重复提交率，交代统计窗口和排除项。

| 前提 | 操作 | 预期结果 |
|---|---|---|
| 同一份导出仍在处理 | 再点一次导出 | 显示已有任务进度，不新增任务 |
| 任务已完成且结果有效 | 再次进入 | 能找到并下载原文件 |
| 首次任务明确失败 | 点击重试 | 展示重试进度，旧失败记录可查 |

以上为虚构需求示例，无需连接业务系统。

## 只安装需要的一项

把下面这段请求交给支持 Agent Skills 的助手。替换目录名即可选择其他工具。

```text
请从 https://github.com/yaowenhu-pm/yaowenhu-skills 获取 prd-doc 完整目录，
安装到当前用户的技能目录。若有同名版本，先比较差异，保留我的定制。
用上面的导出场景写一份本地草稿，给出三个可以复测的用例。
```

也可以手动把目录复制到工具支持的位置，例如 `~/.agents/skills/prd-doc/` 或 `~/.claude/skills/prd-doc/`。保留子目录，再重新打开会话检查技能名和输出。只想参考写法时，直接读对应的 SKILL.md 即可。

## 什么时候需要额外工具

**写入飞书**　写作方法可以独立使用。仓内的[研究表格脚本](research-doc/scripts/feishu_bigtable.py)依赖外部授权组件，运行时会重建目标文档。仅在已确认的新建空文档上使用。对已有人手工修改的文档，使用支持增量更新的工具。

**处理本地文件**　发票的邮箱读取组件未随仓库发布。二维码脚本使用 macOS 的 Swift 和 Core Image。创作者数据录入依赖已授权的浏览器环境。不要将真实票据、登录状态、会话或个人凭据提交到仓库。

**更新与来源**　[个人品牌独立仓](https://github.com/yaowenhu-pm/personal-brand-skill)维护同名技能和案例。更新合集时先比对原文，用同一条样例复查。团队定制版本单独维护。

[MIT 许可](LICENSE)
