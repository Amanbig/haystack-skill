# haystack-skill

A [Claude Code](https://claude.com/product/claude-code) **skill** that turns Claude into a
[Haystack 2.x](https://github.com/deepset-ai/haystack) expert — so it writes **correct**
RAG pipelines, custom Components, Agents, Tools, and State instead of guessing or falling
back to the deprecated 1.x API.

> Built and verified against **Haystack 2.28**.

## Why

Coding agents are great at popular frameworks and shaky on the rest. With Haystack they
routinely:

- mix the **deprecated 1.x API** (`BaseComponent`, `add_node`, tuple returns) into 2.x code,
- return the wrong dict keys from `run()` (the #1 silent pipeline bug),
- hand-wire agent state that 2.28 now passes automatically.

This skill encodes the 2.x rules, the correct Agent/Tool/State API, and a debugging
checklist, so Claude gets it right the first time.

## What's inside

```
.claude-plugin/
  plugin.json                         # makes this an installable Claude Code plugin
  marketplace.json                    # one-command marketplace install
skills/haystack/
  SKILL.md                            # core rules + the API Claude loads on demand
  references/
    custom-components.md              # @component, output_types, serialization, variadic
    agents-tools-state.md             # Agent, 3 Tool styles, State (2.28), ToolInvoker
    rag-pipeline.md                   # end-to-end indexing + RAG query pipeline
    migration-1x-to-2x.md             # deprecated 1.x → 2.x mapping table
```

## Install

**Option A — as a plugin (recommended), one command in Claude Code:**

```
/plugin marketplace add Amanbig/haystack-skill
/plugin install haystack@haystack-skill
```

**Option B — as a plain skill**, copy the skill folder into your skills directory:

```bash
git clone https://github.com/Amanbig/haystack-skill.git
mkdir -p ~/.claude/skills
cp -r haystack-skill/skills/haystack ~/.claude/skills/haystack
```

Either way, Claude Code auto-discovers it. Now ask anything Haystack — *"build a RAG
pipeline over my PDFs"*, *"write a custom component that reranks documents"*, *"add a
calculator tool to my agent"* — and Claude uses the correct 2.x API.

## What it gets right

- ✅ Components as `@component` classes with matching `@component.output_types`
- ✅ Explicit `pipeline.connect("a.out", "b.in")` wiring and nested `run()` inputs
- ✅ Agents with `tools`, `exit_conditions`, and typed `state_schema`
- ✅ All three Tool styles (`@tool`, `Tool`, `create_tool_from_function`)
- ✅ State sharing via `outputs_to_state` / `inputs_from_state` / the `state` parameter
- ✅ Catches and migrates deprecated 1.x patterns

## Contributing

PRs welcome — especially new reference files for integrations (vector stores, evaluators,
multimodal). Keep examples grounded in the real current API.

## License

MIT — see [LICENSE](LICENSE).

---

Not affiliated with deepset. Haystack is a trademark of deepset GmbH.
