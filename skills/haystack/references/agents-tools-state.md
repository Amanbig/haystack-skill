# Agents, Tools, and State

## Three ways to build a Tool

### 1. `@tool` decorator (simplest)

```python
from typing import Annotated, Literal
from haystack.tools import tool

@tool
def get_weather(
    city: Annotated[str, "the city to get weather for"] = "Munich",
    unit: Annotated[Literal["Celsius", "Fahrenheit"], "temperature unit"] = "Celsius",
):
    """Get the current weather for a city."""   # docstring -> tool description
    return f"Weather for {city}: 20 {unit}, sunny"
```

`Annotated[type, "description"]` gives each parameter a schema description the LLM sees.

### 2. `Tool` class (most control)

```python
from haystack.tools import Tool

def calculate(expression: str) -> dict:
    try:
        return {"result": eval(expression, {"__builtins__": {}})}
    except Exception as e:
        return {"error": str(e)}

calculator_tool = Tool(
    name="calculator",
    description="Evaluate basic math expressions.",
    parameters={
        "type": "object",
        "properties": {"expression": {"type": "string", "description": "math expr"}},
        "required": ["expression"],
    },
    function=calculate,
    outputs_to_state={"calc_result": {"source": "result"}},  # write fn output into State
)
```

### 3. `create_tool_from_function` (auto schema)

```python
from haystack.tools import create_tool_from_function
weather_tool = create_tool_from_function(get_weather)   # infers schema from signature
```

## The Agent

```python
from haystack.components.agents import Agent
from haystack.components.generators.chat import OpenAIChatGenerator
from haystack.dataclasses import ChatMessage

agent = Agent(
    chat_generator=OpenAIChatGenerator(model="gpt-4o-mini"),
    tools=[calculator_tool, weather_tool],
    exit_conditions=["text"],                  # stop when the model returns plain text
    state_schema={"calc_result": {"type": int}},
)
response = agent.run(messages=[ChatMessage.from_user("What is 7 * (4 + 2)?")])
print(response["last_message"].text)
print(response.get("calc_result"))             # 42 — read from State
```

- **`exit_conditions`** — `["text"]` exits on a text reply; you can also exit on a tool name.
- **`state_schema`** — declares typed slots the agent and its tools can read/write.

## State (Haystack 2.28+)

State is shared, typed memory for one agent run. Three ways data flows through it:

- **`outputs_to_state`** on a Tool — maps the tool's return into State slots
  (`{"calc_result": {"source": "result"}}` takes the `result` key of the return dict).
- **`inputs_from_state`** on a Tool — injects State values into the tool call.
- **`state` parameter on a component/tool** — declare a parameter named `state` and the
  live `State` object is passed automatically at runtime, giving access to conversation
  history and accumulated context without manual pipeline wiring. (This automatic
  injection is the headline feature added in the 2.28 release.)

```python
@tool
def remember(fact: str, state):              # `state` is injected automatically
    state.set("notes", state.get("notes", []) + [fact])
    return "noted"
```

## Building an agent loop manually with a Pipeline

When you need full control instead of the `Agent` wrapper:

```python
from haystack import Pipeline
from haystack.components.routers import ConditionalRouter
from haystack.components.tools import ToolInvoker

tool_agent = Pipeline()
tool_agent.add_component("generator", OpenAIChatGenerator(model="gpt-4o-mini", tools=[web_tool]))
tool_agent.add_component("router", ConditionalRouter(routes, unsafe=True))
tool_agent.add_component("tool_invoker", ToolInvoker(tools=[web_tool]))

tool_agent.connect("generator.replies", "router")
tool_agent.connect("router.there_are_tool_calls", "tool_invoker")
tool_agent.connect("tool_invoker.tool_messages", "generator.messages")
```

Use the `Agent` component for the common case; drop to a manual pipeline only when you
need custom routing, multiple generators, or non-standard exit logic.
