---
title: "Ch.14 OpenAI API 开放平台实战 | Codex 蓝皮书"
description: "让 Responses API 输出固定字段，写入工单前用原始日志复核。"
lastUpdated: 2026-12-29
---

[主目录](/codex/) | [上一章 (Ch.13)](./ch13_2026_frontier.md) | [English](../en/ch14_open_platform.md)

# Ch.14 OpenAI API 开放平台实战 · 把失败日志变成可核对的报告

> **工程麻烦**　CI 显示 30 条告警和 1 个失败。把整段日志贴进工单，接手的人还要重新找出断言。
> **实战产出**　让 Responses API 输出固定字段，写入工单前用原始日志复核。
> **运行方式**　默认离线，只用 Python 标准库。真实请求另行开启，会消耗 API 额度。

## 14.1 什么时候需要开放平台

在 Codex 中排障时，开发者可以追问上下文。CI 中的脚本要靠项目凭据独立调用 API，不能假设它继承桌面登录或订阅额度。先从测试输出中去掉凭据和用户数据，只送失败片段。

## 14.2 用一组样本选模型

这里用 GPT-6.3 Astra 演示复杂排错中的一个步骤。若日志本身有稳定的 JSON 格式，直接读取字段即可。对格式混杂的日志，先用一组已知结果比较候选模型的字段准确率和单次费用。

## 14.3 准备独立的项目凭据

离线练习跳过这一步。需要联调时，按[官方接入文档](https://developers.openai.com/api/docs/quickstart)为测试项目创建密钥并查看可用模型。在本地终端执行以下命令，密钥只进入当前会话。不要把密钥放进网页、截图或代码库。

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade openai
export OPENAI_API_KEY="$(python3 -c 'import getpass; print(getpass.getpass("API key: "))')"
```

## 14.4 首次请求先限定范围

先保存第 7 节的脚本为 `codex_check.py`。运行 `python3 codex_check.py` 检查固定回答，再决定是否运行 `python3 codex_check.py --live`。联调使用 `gpt-6.3-astra`。认证失败时核对密钥和项目权限，模型不可用时核对账号开放范围，遇到 429 先检查速率与余额。

## 14.5 让报告保留断言证据

[结构化输出](https://developers.openai.com/api/docs/guides/structured-outputs)限定键名和类型。先检查状态，再读 `output_text`。模型可能给出符合格式却交换了实际值和预期值的答案，必须对照断言。

## 14.6 按实际用量估算成本

按 2026-12-29 核对的[标准价格](https://developers.openai.com/api/docs/models/gpt-6.3-astra)，每百万输入 / 输出 token 分别为 USD 8 / 40。假设整个任务共用 10,000 输入和 1,000 输出，费用约为 **USD 0.120**。计算式为输入单价 × 0.01 + 输出单价 × 0.001。这是算例，未计缓存、额外工具或分层差价。联调时把每次返回的用量相加，对照账单。

## 14.7 把失败日志变成可核对的报告

```python
import json
import os
import sys

live = sys.argv[1:] == ["--live"]
if live:
    key = os.environ["OPENAI_API_KEY"]
model = "gpt-6.3-astra"
log = "WARN slow setup\nFAIL test_tax expected 12 got 10"
schema = {
    "type": "object", "additionalProperties": False,
    "properties": {"test": {"type": "string"},
                   "expected": {"type": "integer"},
                   "actual": {"type": "integer"}},
    "required": ["test", "expected", "actual"]
}
raw = '{"test":"test_tax","expected":12,"actual":10}'
if live:
    from openai import OpenAI
    client = OpenAI(api_key=key, timeout=90, max_retries=0)
    reply = client.responses.create(
        model=model, store=False, input="Extract the failure:\n" + log,
        text={"format": {"type": "json_schema", "name": "failure",
                         "strict": True, "schema": schema}})
    if reply.status != "completed" or not reply.output_text:
        raise ValueError("No complete report")
    print(reply.usage)
    raw = reply.output_text
report = json.loads(raw)
line = "FAIL {test} expected {expected} got {actual}".format(**report)
if line not in log.splitlines():
    raise ValueError("Report contradicts assertion")
print(report)
```

期望报告包含 `test_tax`、预期值 12 和实际值 10。交换模拟数据中的两个数字，应触发错误。拒答、截断或字段不符时，保留脱敏片段交给人检查，避免把模型猜测写成根因。

联调结束执行 `unset OPENAI_API_KEY`，退出虚拟环境用 `deactivate`。

## 14.8 更新与迁移检查

2026 年 12 月 11 日，GPT-6.3 Astra 开放 Responses API 调用。迁移时对照[弃用清单](https://developers.openai.com/api/docs/deprecations)，保留旧版基准，复跑空日志、并行失败和断言交换三组样本后再切换。

[官方更新记录](https://developers.openai.com/api/docs/changelog) · [PMER Codex 开放平台动态](https://pmer.cn/ai/tools/codex/#platform)
