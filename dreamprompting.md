# DreamPrompting 实测（2027-01-02）

> 一句话：免费档真能调通且额度可查（滚动 24 小时 50 万 tokens / 5000 次），但它是聚合网关、上游忙时免费账号会被暂停，只适合非敏感轻量活。

## 全路径核查

| 项目 | 结果 |
| --- | --- |
| 入口 | https://dreamprompting.com ，注册后建 API key |
| 绑卡门槛 | 本次账号未绑卡、未充值，quota 与 chat 均调用成功 |
| API | OpenAI 兼容 `https://dreamprompting.com/api/v1`，`POST /chat/completions`，Bearer key |
| 免费额度 | plan=free：滚动 24 小时 500,000 tokens + 5,000 次请求；100 请求/分钟/IP；单请求输入上限 5,000 tokens、输出上限 8,192 |
| 额度查询 | `GET /quota` 直接返回已用/剩余（少见的好设计），本次实测前后数字精确扣减 |
| 模型 | 本次列表 20 个：`auto` 路由 + Groq/Mistral/Cohere/Google/OpenRouter/Cloudflare 等上游模型 |
| 数据风险 | 请求经第三方网关转发到上游免费档。**只派非敏感内容，绝不发密钥/隐私/持仓** |

## 本轮真调用（2027-01-02 02:09 CST）

先查额度与模型，再发最小请求：

```bash
curl https://dreamprompting.com/api/v1/quota \
  -H "Authorization: Bearer $DREAMPROMPTING_API_KEY"

curl https://dreamprompting.com/api/v1/chat/completions \
  -H "Authorization: Bearer $DREAMPROMPTING_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"auto","messages":[{"role":"user","content":"只回复：收到"}]}'
```

回执（节选，无密钥）：

```json
{
  "model": "ministral-8b-2512",
  "provider": "mistral",
  "choices": [{"message": {"role": "assistant", "content": "收到。"}, "finish_reason": "stop"}],
  "usage": {"prompt_tokens": 113, "completion_tokens": 4, "total_tokens": 117}
}
```

耗时约 1.1 秒。调用前 quota：tokens 已用 6,798 / 500,000，请求已用 85 / 5,000；调用后 tokens 已用 6,915（正好 +117）、请求 86（+1），账目对得上。

注意：quota 返回 `scope: linked_accounts`、`linked_accounts: 7`，额度按关联账号合并计算，多开小号不会叠加额度。

## 踩坑与结论

- 历史记录：2026-12-27 晚七次 chat 全部失败（429 server_busy / 503 / 502，上游免费档忙时暂停免费账号），当时只能算「key 通、chat 未通」。本轮凌晨时段一次成功——**可用性随时段波动，忙时大概率被暂停**，不能当主力。
- `auto` 路由实际落到哪个上游模型不固定（本次 ministral-8b-2512），对模型一致性有要求的活请钉具体模型 id，并接受它可能 503。
- 单请求输入 5,000 tokens 上限决定了它只适合短提示词小活，长文档/长代码塞不进去。
- 结论：**可用，定位为非敏感轻量备胎池**；额度可查是加分项，忙时暂停是硬伤。
