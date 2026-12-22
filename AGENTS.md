# 仓库入口

当任务是给一个模型生成或改进专属提示词时，先读 [Agent 工作流](AGENT_WORKFLOW.md)、[实验协议](EXPERIMENT_PROTOCOL.md)、[题目与记录契约](TASK_FORMAT.md) 和 [提示词骨架](PROMPT_SKELETON.md)。

默认只规划，不发送真实请求。拿到测试模型标识、API 路由、题目与请求预算授权后再执行。配置不全时，可先产出带明确假设的试验计划；没有对照数据时不得把提示词标成已验证。
