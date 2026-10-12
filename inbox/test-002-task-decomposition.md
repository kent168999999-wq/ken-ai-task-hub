---
title: "任务拆解能力测试"
status: pending
priority: normal
created_at: 2026-10-11
requested_by: "Ken"
---

# 任务目标
测试 Hermes 是否能读取任务并拆解成可执行的子任务。

# 输入
请阅读当前任务箱的目录说明和本任务内容。

# 期望输出
将任务拆解为 3 到 5 个清晰的子任务，并写入 `outbox/test-002-task-decomposition-result.md`。
每个子任务需要包含：目的、动作、完成标准。

# 限制
只做分析和拆解，不修改原任务，不修改 Hermes 配置，不安装软件，不删除文件。

# 完成标准
- [ ] 成功读取本任务
- [ ] 输出 3 到 5 个子任务
- [ ] 每个子任务包含目的、动作、完成标准
- [ ] 拆解结果写入 outbox/
