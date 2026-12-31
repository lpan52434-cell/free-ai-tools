# free-ai-tools

> A hands-on list of free AI APIs — only services I've personally verified to work.

## Introduction

A collection of AI large-model APIs that can be applied for free. The maintainer registers, calls, and verifies each one individually, recording free quotas, rate limits, model coverage, and gotchas. Goal: help you avoid detours and quickly judge which free quotas **actually work right now**.

Currently covered: Tencent TokenHub, Groq, Zhipu GLM, SiliconFlow, Cerebras, etc.

## Table Column Descriptions

| Column | Meaning |
| --- | --- |
| Provider | Platform name and entry link |
| Free quota | Monthly/daily tokens or requests, whether a card is required |
| Rate limit | RPM / TPM / concurrency caps |
| Covered models | Representative models callable on the free tier |
| Verification result | Stability, latency, whether real-name verification/filing is required, common errors |
| Updated date | Most recent test date |

Example:

| Provider | Free quota | Rate limit | Covered models | Verification result | Updated date |
| --- | --- | --- | --- | --- | --- |
| Tencent TokenHub | New-user bonus tokens | Medium | Hunyuan series | Fast direct connection in China, real-name required | 2025-xx-xx |
| Groq | Free tier | Low RPM | Llama series | Extremely fast inference, easily rate-limited | 2025-xx-xx |
| Zhipu GLM | Free model quota | Low | GLM-4-Flash | Stable, good for lightweight trials | 2025-xx-xx |

## How to Contribute

1. Fork this repository and create a new branch;
2. Add or correct entries according to the table columns, **with verification evidence required** (call screenshots, error text, or code snippets);
3. Update the "Updated date" accordingly; expired entries will be flagged or removed;
4. Submit a PR with the title format:
