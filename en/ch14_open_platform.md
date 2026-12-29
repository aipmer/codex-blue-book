---
title: "Ch.14 OpenAI API in practice | Codex Blue Book"
description: "Use the Responses API to extract fixed fields and check them against the log before filing a ticket."
lastUpdated: 2026-12-29
---

[Index](/en/codex/) | [Prev (Ch.13)](./ch13_2026_frontier.md) | [中文版](../chapters/ch14_open_platform.md)

# Ch.14 OpenAI API in practice · Turn test failures into verifiable reports

> **Problem**　A CI job emits 30 warnings and one failure. The next engineer has to find the assertion all over again.
> **Output**　Use the Responses API to extract fixed fields and check them against the log before filing a ticket.
> **Run mode**　Offline by default with the Python standard library. Live calls consume API credits.

## 14.1 When to use the API

A developer can ask follow-up questions in Codex. A CI job needs its own project credentials and API budget. Remove credentials and user data locally and send only the failing excerpt.

## 14.2 Choose a model with a test set

GPT-6.3 Astra handles one step in a debugging workflow here. Parse stable JSON logs directly. For mixed formats, compare field accuracy and cost per report on labeled failures before choosing a model.

## 14.3 Set up project credentials

Skip this step offline. Use the [official guide](https://developers.openai.com/api/docs/quickstart) to provision a test project key and check model access. Run this in a local terminal. Keep the key out of web pages, screenshots and source control.

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade openai
export OPENAI_API_KEY="$(python3 -c 'import getpass; print(getpass.getpass("API key: "))')"
```

## 14.4 Bound the first request

Save the script in section 7 as `codex_check.py`. Run `python3 codex_check.py` with the fixture first. Use `python3 codex_check.py --live` only when ready to call `gpt-6.3-astra`. Check project credentials on auth errors, model access on availability errors, and rate limits and balance on HTTP 429.

## 14.5 Keep the assertion as evidence

[Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs) constrains keys and types. Check status before reading `output_text`. A valid object can still reverse actual and expected values, so compare it with the assertion.

## 14.6 Estimate cost from usage

Using [standard rates](https://developers.openai.com/api/docs/models/gpt-6.3-astra) checked on 2026-12-29, input / output per million tokens cost USD 8 / 40. For 10,000 input and 1,000 output tokens across the task, budget **USD 0.120**. Multiply the input rate by 0.01 and the output rate by 0.001, then add them. This illustration excludes cache effects, extra tools and tier adjustments. Sum usage across all calls and reconcile with billing.

## 14.7 Turn test failures into verifiable reports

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

Expect `test_tax`, expected 12 and actual 10. Swap the two numbers in the fixture to trigger an error. Route refusals, truncation and mismatches to a reviewer with the sanitized excerpt. Do not infer a root cause from the assertion.

After testing, run `unset OPENAI_API_KEY` and `deactivate`.

## 14.8 Updates and migration

GPT-6.3 Astra became available in Responses on December 11, 2026. Check the [deprecations list](https://developers.openai.com/api/docs/deprecations). Keep the previous baseline and replay empty logs, parallel failures and reversed assertions before switching.

[Official release notes](https://developers.openai.com/api/docs/changelog) · [PMER Codex API updates](https://pmer.cn/en/ai/tools/codex/#platform)
