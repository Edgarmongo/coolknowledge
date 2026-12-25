# 02 · 如何编写一个简单 Agent

> 本质：Agent = 让模型循环「思考 → 调用工具 → 看结果 → 再思考」的程序。不依赖复杂框架，核心只是一个 while 循环 + 工具定义 + 退出条件。

配套代码：`E:\aitools\mycodes\agents\agent.py`

## 一、执行循环

```
用户输入 → 模型推理 → 回复里有 tool_calls？
   否 → 最终回答 · 结束
   是 → 执行工具，得到结果 → 结果写回 messages → 带着新结果再来一轮
```

## 二、四块代码结构

### 1. 工具 schema（`TOOLS`）

用 JSON Schema 告诉模型「有哪些工具、每个要什么参数」。模型靠 `description` 决定何时调哪个——写得含糊模型就乱调，要写得像给新同事看的说明。

```json
{
  "type": "function",
  "function": {
    "name": "calc",
    "description": "计算一个四则运算表达式，例如 '1+2*3' 或 '(10-4)/2'。",
    "parameters": {
      "type": "object",
      "properties": { "expr": { "type": "string", "description": "只含数字、+-*/() 的算式" } },
      "required": ["expr"]
    }
  }
}
```

### 2. 工具实现（`FUNCS`）

真正执行操作的普通 Python 函数，只做确定性的事。**参数来自模型输出 = 不可信输入**：示例中的 `calc` 用 `ast` 白名单求值，而不是 `eval`。

### 3. 循环（`run_agent`）

```python
def run_agent(chat, user_input, max_steps=8):
    messages = [{"role": "system", "content": SYSTEM},
                {"role": "user", "content": user_input}]
    for step in range(1, max_steps + 1):
        reply = chat(messages)
        messages.append(reply)
        calls = reply.get("tool_calls") or []
        if not calls:                    # 没有再要工具 → 最终回答
            return reply.get("content") or ""
        for call in calls:               # 否则执行工具，结果写回上下文
            name = call["function"]["name"]
            args = json.loads(call["function"]["arguments"] or "{}")
            try:
                result = FUNCS[name](**args)
            except Exception as e:
                result = f"工具执行失败：{e}"
            messages.append({"role": "tool",
                             "tool_call_id": call["id"],
                             "content": str(result)})
    return "已达到最大步数限制，任务未完成。"
```

要点：
- 工具报错必须当作结果回给模型（`try/except`），让它自己纠正，而不是抛异常中断。
- `max_steps` 兜底，模型可能反复要工具形成死循环。

### 4. 模型接口（`chat(messages)`）

循环不依赖厂商，只约定返回统一结构的 dict：

```python
# 有工具调用时
{"role": "assistant", "content": None,
 "tool_calls": [{"id": "call_1", "type": "function",
                 "function": {"name": "calc", "arguments": "{\"expr\": \"1+2*3\"}"}}]}
# 无工具调用时
{"role": "assistant", "content": "结果是 7。"}
# 工具结果消息
{"role": "tool", "tool_call_id": "call_1", "content": "7"}
```

- `openai_chat`：走真实 OpenAI 兼容接口（国内模型改 `OPENAI_BASE_URL` 即可）。
- `demo_chat`：规则模拟 `tool_calls` 的离线 stub，不联网、不花钱，用来观察循环怎么转。

## 三、运行方式

离线演示（无需 Key）：

```bash
python agent.py --demo "1+2*3 等于几？"
python agent.py --demo "现在几点了？"
```

真实模型：

```bash
pip install openai
export OPENAI_API_KEY=sk-...          # 可加 OPENAI_BASE_URL 指向兼容网关
python agent.py "现在几点，顺便算下 12*12"
```

## 四、四个最容易翻车的点

1. **工具报错必须回给模型**，不要直接抛出中断；回一句 `"工具执行失败：..."`，模型通常能换参数重试。
2. **参数要校验，尤其有副作用的工具**（发邮件、删文件、支付）：先生成待确认草稿，人点了才执行。
3. **工具描述和 system 提示一起决定行为**：`SYSTEM` 里明确"先调工具再回答"能显著减少模型直接编答案。
4. **把日志打出来**（`verbose`）：Agent 的 bug 九成是"模型选错工具或传错参数"，看清每一步才调得动。

## 五、继续扩展的方向

- 记忆：把历史会话或用户偏好存进 `messages` 或外部存储
- 加 RAG 检索工具（查知识库）
- 加人工确认环节（写操作先问人）
- 多工具并行与规划
- 或直接使用成熟框架：LangGraph、OpenAI Agents SDK 等
