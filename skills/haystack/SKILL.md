---
name: haystack
description: Expert guidance for building production AI applications with Haystack 2.x (deepset-ai) — RAG pipelines, custom Components, Agents, Tools, and State. This skill should be used whenever the user writes, debugs, reviews, or designs Haystack code, mentions Haystack, or builds pipelines/components/agents with the `haystack`/`haystack-ai` Python package. It enforces the correct 2.x API and flags the deprecated 1.x API. Verified against Haystack 2.28.
---

# Haystack 2.x Expert

Haystack (deepset-ai) is an open-source AI orchestration framework for building RAG
applications, AI agents, and multimodal search. This skill gives you the **correct,
current 2.x API**. The 1.x API (`BaseComponent`, `Pipeline.add_node`, YAML-first) is
**deprecated and wrong for 2.x** — never use it.

## When to apply

Apply this skill whenever the task involves the `haystack` package (`haystack-ai` on
PyPI): writing or reviewing Components, building Pipelines, configuring Agents/Tools,
RAG, document stores, or debugging Haystack errors.

## The 5 core rules (get these right first)

1. **Components are decorated classes, not subclasses.** Use `@component` on the class
   and `@component.output_types(...)` on a mandatory `run()` method. Never subclass
   `BaseComponent` (that's 1.x).
2. **`run()` returns a dict whose keys match `@component.output_types`.** A mismatch is
   the #1 silent bug. The decorator declares the contract; the dict must honor it.
3. **Pipelines connect named outputs to named inputs.** `pipeline.connect("a.output",
   "b.input")`. The socket names must exist on both sides or connection fails at build
   time (good — fail early).
4. **Run with a nested dict keyed by component name.**
   `pipeline.run({"component_name": {"input_name": value}})`.
5. **Prefer existing components over custom ones.** Reach for `OpenAIChatGenerator`,
   retrievers, `ToolInvoker`, `ConditionalRouter`, splitters, etc. before writing a
   custom component. Check `references/components.md`.

## Writing a custom Component

```python
from haystack import component, Document, Pipeline
from typing import List, Optional

@component
class DocumentSummarizer:
    """One-line purpose. Docstrings are read by Agents when used as tools."""

    def __init__(self, max_length: int = 100):
        self.max_length = max_length            # config goes in __init__

    @component.output_types(summary=str, document_count=int)
    def run(self, documents: List[Document], custom_prompt: Optional[str] = None):
        combined = "\n\n".join(d.content for d in documents)
        summary = combined[: self.max_length]
        return {"summary": summary, "document_count": len(documents)}  # keys MUST match
```

Connect it:

```python
pipe = Pipeline()
pipe.add_component("summarizer", DocumentSummarizer(max_length=200))
pipe.add_component("formatter", TextFormatter(prefix="Summary: "))
pipe.connect("summarizer.summary", "formatter.text")
result = pipe.run({"summarizer": {"documents": docs}})
```

For input/output dataclasses, serialization (`to_dict`/`from_dict`), optional inputs,
variadic inputs, and `@component.output_types` edge cases, read
`references/custom-components.md`.

## Agents, Tools, and State (Haystack 2.28+)

There are three ways to make a Tool — `@tool` (simplest), the `Tool` class (most
control), and `create_tool_from_function` (auto schema). Tools and components can read
and write the agent's **State**.

```python
from typing import Annotated, Literal
from haystack.tools import Tool, tool, create_tool_from_function
from haystack.components.agents import Agent
from haystack.components.generators.chat import OpenAIChatGenerator
from haystack.dataclasses import ChatMessage

@tool
def get_weather(
    city: Annotated[str, "the city to get weather for"] = "Munich",
    unit: Annotated[Literal["Celsius", "Fahrenheit"], "temperature unit"] = "Celsius",
):
    """Get the current weather for a city."""   # docstring becomes the tool description
    return f"Weather for {city}: 20 {unit}, sunny"

calculator_tool = Tool(
    name="calculator",
    description="Evaluate basic math expressions.",
    parameters={
        "type": "object",
        "properties": {"expression": {"type": "string", "description": "math expr"}},
        "required": ["expression"],
    },
    function=lambda expression: {"result": eval(expression, {"__builtins__": {}})},
    outputs_to_state={"calc_result": {"source": "result"}},   # write into State
)

agent = Agent(
    chat_generator=OpenAIChatGenerator(model="gpt-4o-mini"),
    tools=[calculator_tool, create_tool_from_function(get_weather)],
    exit_conditions=["text"],
    state_schema={"calc_result": {"type": int}},
)
response = agent.run(messages=[ChatMessage.from_user("What is 7 * (4 + 2)?")])
print(response["last_message"].text)
print(response.get("calc_result"))   # 42, read from State
```

**State** lets tools/components share live data across the agent loop without manual
wiring: a component declares a `state` parameter (or a tool uses `outputs_to_state` /
`inputs_from_state`) and receives the running `State` automatically. Full State patterns
are in `references/agents-tools-state.md`.

## Debugging checklist

When Haystack code fails, check in this order:
1. **Output-key mismatch** — does the `run()` return dict match `@component.output_types`?
2. **Connection names** — do `connect("x.out", "y.in")` sockets exist on both components?
3. **Run input shape** — is it `{"component_name": {"input": value}}`, not flat?
4. **1.x leakage** — any `BaseComponent`, `add_node`, `Pipeline.load_from_yaml`? Migrate it.
5. **Missing deps** — many integrations live in separate packages
   (`haystack-ai` core vs. `xxx-haystack` integrations). See `references/components.md`.

## Reference files

- `references/custom-components.md` — full custom-component patterns, serialization, types
- `references/agents-tools-state.md` — Agents, all three Tool styles, State, ToolInvoker, routing
- `references/rag-pipeline.md` — end-to-end indexing + RAG pipeline, retrievers, document stores
- `references/migration-1x-to-2x.md` — mapping deprecated 1.x APIs to the 2.x equivalents
