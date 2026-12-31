# Coarena 实测（2027-01-01）

> 一句话：免绑卡建 key、pricing=0 的模型真能调通；代价是请求会被存档，只适合非敏感活。

## 全路径核查

| 项目 | 结果 |
| --- | --- |
| 入口 | https://coarena.ai ，登录后在 API 页建 key |
| 绑卡门槛 | 官方文档口径 “Free, no card”；本次账号未绑卡、未充值，调用成功 |
| 手机号/实名 | 本次已注册账号路径未见强制手机号/实名（新账号注册页以当时页面为准，未在本轮重新注册核验） |
| API | OpenAI 兼容 `https://coarena.ai/api/v1`，`POST /chat/completions`，Bearer key |
| 免费判定 | 只认模型列表里 `pricing.prompt=0` 且 `pricing.completion=0`；名单会轮换，每次调用前先查 `/models` |
| 限速 | 文档口径 30 请求/分钟、2 并发，00:00 UTC 重置；账号日请求上限未公布 |
| 数据风险 | 请求与回复会被平台存档、可能进入授权数据集。**只派非敏感内容，绝不发密钥/隐私/持仓** |

## 本轮真调用（2027-01-01 00:20 CST）

先查模型列表，确认 `deepseek-v4-1-flash-1017` 的 pricing 为 `prompt=0 / completion=0`，再发最小请求：

```bash
curl https://coarena.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $COARENA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4-1-flash-1017","messages":[{"role":"user","content":"只回复：收到"}]}'
```

回执（节选，无密钥）：

```json
{
  "model": "deepseek-v4-1-flash-1017",
  "choices": [{"message": {"role": "assistant", "content": "收到"}, "finish_reason": "stop"}],
  "usage": {"prompt_tokens": 34, "completion_tokens": 3, "total_tokens": 37}
}
```

同批在模型列表前段确认 pricing=0 的还有 `gpt-6-1-sol`、`gpt-6-1-terra`（名单轮换，不保证明天还在）。`gpt-6-2-astra` 等 pricing>0 的模型不要碰，helper/脚本应直接拒绝。

## 踩坑与结论

- 免费 ≠ 无限：30 RPM / 2 并发决定了它适合轻量、串行的小活，不适合批量并发。
- 免费名单会变：写死模型名迟早踩空，调用前查 pricing 是硬规矩。
- 数据会被存档是最大代价：公开资料整理、草稿、非敏感代码片段可以，私密内容不行。
- 结论：**可用，定位为非敏感轻量备胎池**，不作生产主力。

## 附：同日 Requesty 复测（未通过）

2027-01-01 同轮复测 Requesty：模型列表 843 个、pricing=0 共 4 个（`google/gemma-4-31b-it` 等），但两个免费模型 chat 均返回 HTTP 429（上游 provider 限流，fallbacks exhausted）。免费口径（200 次/天、免绑卡）未变，但当天调不通，如实记录，不写成可用。隔时段再复测。
