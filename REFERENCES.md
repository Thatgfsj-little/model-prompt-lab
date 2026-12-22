# 参考样本与采用边界

外部来源用于提炼候选做法，不是模型适配效果的证据。每项参考记录来源、已读范围、可迁移做法与需要验证的边界；不整段移植提示词。

- [OpenAI Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices.md)：已核对正文摘录。采用任务专属评测、日志前移除无关个人信息、用人工标签校准可选的模型评审。这里只用作评测方法参考。

用户提供的 DS1214 草稿作为低权重的假设线索，不收录原文，不作为基线或已验证模板。

## 社区参考（2026-12-23，跟踪页未锁定版本）

- [SWE-agent 模板](https://swe-agent.com/latest/config/templates/)及[默认配置](https://github.com/SWE-agent/SWE-agent/blob/main/config/default.yaml)：常驻规则、任务、执行观察和格式纠正分层。借鉴分层，不移植命令或提交约定。单轮接口不能验证多轮反馈。
- [Promptfoo 测试用例](https://www.promptfoo.dev/docs/configuration/test-cases/)和[断言](https://www.promptfoo.dev/docs/configuration/expected-outputs/)：分离输入、标签和验收条件。借鉴固定用例回归，不引入运行依赖；关键词命中不说明代码可运行。
- Aider：未取得足够的提示词正文，暂不采用。
