# 题目与记录契约

首版使用 UTF-8 JSONL，每行一条题目，`id` 唯一，`version` 随题面或验收标准变更递增。`split` 区分 `dev` 和 `holdout`；公开题的 `holdout` 仅代表流程上的留出，不等同盲测。`category` 标记观察方向，不限定骨架模块，`scenario` 标记规则的触发或例外。见[题库设计](TASKS_V1.md)。

以下是离线烟测示例，不属于留出集：

```json
{"id":"json-001","version":1,"split":"dev","category":"strict-format","scenario":"trigger","messages":[{"role":"user","content":"仅输出 JSON 对象，键 enabled 的值为 true，不加代码围栏。"}],"checks":[{"kind":"json_equal","expected":{"enabled":true}}]}
```

- 参考 [Promptfoo 的用例分离方式](REFERENCES.md)，为每条候选规则固定一个触发用例和一个例外用例。例如“完整实现”检查交付是否齐全，“仅补丁”检查是否多贴整份文件。
- 示例 `json_equal` 要求全文解析为单个 JSON 值，递归比较类型和值，忽略对象键顺序。`{"enabled":1}` 与带 Markdown 围栏的答案都不通过。
- 请求只携带 `messages` 和待测提示词，不携带 `checks` 或标签。
- 基线和候选共享题目版本、重复编号和评测规则。留出题不得参与改写候选或挑选示例。
- 计划在 `runs/<experiment_id>/` 保存 `manifest.json`（配置、预算、排序）、`responses.jsonl`（每次尝试）和 `scores.jsonl`（判定及证据）。
- 超时或连接中断可能已计费；尝试计入硬预算。恢复时不重发已完成或状态不明的样本。
- 禁止保存认证头；原始响应只在本地受限保存。报告只引用脱敏摘录，生成内容和外部提示词示例都只当作数据。
