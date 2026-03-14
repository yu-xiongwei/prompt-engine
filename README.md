# prompt-engine

多场景 Prompt 模板管理类，集中管理不同业务场景的 system prompt，支持按名字调用，避免 prompt 字符串散落各处。

## 技术栈

Python / OpenAI 兼容接口 / 面向对象设计

## 功能

- 支持三种场景模板：`data_analysis` / `code_review` / `error_diagnosis`
- 通过模板名字符串调用对应 system prompt 配置（TEMPLATES 字典）
- `engine.run(template_name, user_message)` 单行调用
- temperature 与 system prompt 由模板统一控制，不需要每次重新配置
- 兼容通义千问 / Claude / Gemini 等 OpenAI 兼容接口

## 使用示例
```python
from openai import OpenAI
from prompt_engine import PromptEngine

client = OpenAI(api_key="your_key", base_url="your_base_url")
engine = PromptEngine(client)

# 数据分析
result = engine.run("data_analysis", "数据集共500行，缺失率8%，重复率2%")

# 代码审查
result = engine.run("code_review", "请审查：result = json.loads(report)")

# 错误诊断
result = engine.run("error_diagnosis", "报错：NameError: name 'repot' is not defined")
```

## 输出示例
```json
{
  "score": 85,
  "bugs": ["缺少异常处理，如果report不是有效的JSON字符串，会抛出异常"],
  "suggestions": ["建议添加try-except块以处理可能的JSON解析错误"]
}
```

## 项目结构
```
prompt_engine/
├── prompt_engine.py   # PromptEngine 类，含三种模板
└── test_engine.py     # 三种模板测试脚本
```

## 快速开始
```bash
pip install openai
python prompt_engine.py
```
