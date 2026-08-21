# Document Desensitization Check

## 中文介绍

这是一个面向 Codex 的文档与开发材料脱敏检查 Skill。

当 Codex 准备执行 GitHub 上传、`git push`、创建或更新 PR、发布 Release 或公开仓库时，本 Skill 会先暂停远程写入，提醒用户确认是否需要脱敏，并询问是否有公司、客户、项目、产品、内部代号、人员姓名等关键词词库。

它可以检查文档、表格、演示文稿、PDF、Markdown、文本、图片、截图和开发过程材料中的以下风险：

- 个人身份信息、联系方式和可识别截图
- 密码、Token、API Key、私钥、二维码和登录链接
- 客户、供应商、项目、报价、预算和业务数据
- 未公开的产品思路、策略、创意方向和开发路线
- 工作区路径、仓库信息、调试日志、界面分类和文件名
- 多项公开信息组合后产生的上下文重识别风险

默认只读检查，不修改、不覆盖、不上传原文件。报告会给出风险等级、具体位置、判断依据和最小修改建议，并对凭证与个人信息使用掩码显示。

本 Skill 只拦截由 Codex 发起的 GitHub 操作，不监听 GitHub Desktop、IDE、外部终端或其他进程执行的上传。

## English

Document Desensitization Check is a Codex skill for reviewing documents and development artifacts before external sharing.

Before Codex performs a GitHub upload, `git push`, pull request update, release, or repository publication, the skill pauses the remote write, asks whether a desensitization review is needed, and requests an optional keyword list covering company, client, project, product, internal code name, personnel, and domain-specific terms.

It checks documents, spreadsheets, presentations, PDFs, Markdown, text files, images, screenshots, and development artifacts for:

- Personal information, contact details, and identifiable screenshots
- Passwords, tokens, API keys, private keys, QR codes, and login links
- Client, vendor, project, pricing, budget, and business information
- Unreleased product ideas, strategies, creative directions, and roadmaps
- Workspace paths, repository details, debug logs, interface categories, and filenames
- Contextual re-identification risks created by combining otherwise public details

The default workflow is read-only: it does not modify, overwrite, or upload source files. Reports include severity, precise location, rationale, and minimal remediation guidance while masking credentials and personal data.

The skill only intercepts GitHub operations initiated by Codex. It does not monitor GitHub Desktop, IDEs, external terminals, or other processes.
