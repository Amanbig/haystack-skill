# Custom Components — full patterns

A component is any class decorated with `@component` that implements `run()`.

## Anatomy

```python
from haystack import component
from typing import List, Optional

@component
class MyComponent:
    def __init__(self, setting: str = "default"):
        # Static configuration only. Heavy init (loading models) is fine here.
        self.setting = setting

    @component.output_types(result=str, count=int)
    def run(self, text: str, multiplier: int = 1):
        # The returned dict keys MUST exactly match output_types names.
        return {"result": text * multiplier, "count": len(text) * multiplier}
```

- **`__init__`** holds configuration. Inputs that change per run go in `run()`.
- **`run()` parameters** are the component's *input sockets*. Defaults make them optional.
- **`@component.output_types(...)`** declares *output sockets*. The return dict must match.

## Optional and variadic inputs

```python
from haystack import component
from haystack.core.component.types import Variadic
from typing import List

@component
class Joiner:
    @component.output_types(merged=List[str])
    def run(self, items: Variadic[List[str]]):   # accepts many connections into one socket
        merged = [x for sub in items for x in sub]
        return {"merged": merged}
```

Use `Optional[...]` with a default for inputs that may be absent. Use `Variadic[T]` when
multiple upstream components feed the same input.

## Dynamic / conditional output sockets

If outputs depend on configuration, set them in `__init__` with
`component.set_output_types`:

```python
@component
class Router:
    def __init__(self, routes: list[str]):
        component.set_output_types(self, **{r: str for r in routes})

    def run(self, value: str):
        return {self.pick(route): value}
```

## Serialization (`to_dict` / `from_dict`)

Implement these so pipelines can be saved/loaded to YAML. Use the provided helpers:

```python
from haystack import component, default_to_dict, default_from_dict

@component
class MyComponent:
    def __init__(self, model: str = "gpt-4o-mini"):
        self.model = model

    def to_dict(self):
        return default_to_dict(self, model=self.model)

    @classmethod
    def from_dict(cls, data):
        return default_from_dict(cls, data)
```

Most components don't need custom serialization unless they hold non-trivial init args.

## Common mistakes

- **Returning a value instead of a dict** — `run()` must return a `dict`, never a bare value.
- **Key mismatch** — `output_types(answer=str)` but returning `{"result": ...}`. Silent
  downstream failure.
- **Doing config in `run()`** — put fixed settings in `__init__`; keep `run()` for data.
- **Subclassing BaseComponent** — that is the deprecated 1.x API. Use `@component`.
- **Mutable default args** — use `None` + assign inside `run()`, not `[]`/`{}` defaults.
