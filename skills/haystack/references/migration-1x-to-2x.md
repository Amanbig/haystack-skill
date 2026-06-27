# Migrating Haystack 1.x → 2.x

If you see 1.x patterns, migrate them. The two versions are not compatible.

| Haystack 1.x (deprecated)              | Haystack 2.x (correct)                                   |
|----------------------------------------|----------------------------------------------------------|
| `from haystack import BaseComponent`   | `from haystack import component` + `@component`           |
| subclass `BaseComponent`               | decorate a plain class with `@component`                  |
| `def run(self, ...)` returns `(out, edge)` tuple | `run()` returns a `dict` matching `@component.output_types` |
| `pipeline.add_node(name, component, inputs=[...])` | `pipeline.add_component(name, component)` + `pipeline.connect(...)` |
| implicit input/output wiring           | explicit `connect("sender.socket", "receiver.socket")`   |
| `Pipeline.load_from_yaml(...)`         | `Pipeline.loads(yaml_str)` / `Pipeline.load(file)`        |
| `PromptNode` / `PromptTemplate`        | `ChatPromptBuilder` + a `*ChatGenerator`                  |
| `FARMReader`, `EmbeddingRetriever` (node) | dedicated 2.x components + matching retriever for the store |
| `Document(content=..., id=...)` (mostly compatible) | `Document(content=...)` — `meta` dict for metadata    |
| document store as a node               | document store is a plain object passed to retriever/writer |

## Mechanical migration steps

1. Replace `BaseComponent` subclass with `@component` + `@component.output_types`.
2. Change every `run()` to return a **dict** (keys = declared output types), not a tuple.
3. Replace `add_node(...)` graphs with `add_component(...)` + explicit `connect(...)`.
4. Replace `PromptNode`/`PromptTemplate` with `ChatPromptBuilder` + a chat generator.
5. Swap retrievers/readers for the 2.x component that matches your document store.
6. Update `run()` invocation to the nested dict shape:
   `pipeline.run({"comp": {"input": value}})`.

## Smell test

Any of these means the code is 1.x and needs migration: `BaseComponent`, `add_node`,
`load_from_yaml`, `PromptNode`, `PromptTemplate`, a `run()` returning a tuple, or
node wiring via an `inputs=[...]` argument.
