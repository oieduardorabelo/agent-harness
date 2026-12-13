# Agent harness: how an LLM becomes an agent

LLM alone does only one thing: text in, text out. It can't read your files, run your tests, or open a PR.
The **harness** is the program around the LLM that makes this possible. Claude Code is one example.

Simple way to think:

- **LLM** = the brain. It decides what to do.
- **Harness** = the body. It does the thing, and tells the brain what happened.

Diagrams made with [Excalidraw CLI](https://www.npmjs.com/package/@excalidraw/cli). Sources in [`diagrams/`](diagrams/).

## 1. The big picture

![Big picture](diagrams/01-big-picture.svg)

Main parts of the harness:

| Part | What it does |
| --- | --- |
| Agent loop | The heart. Keeps calling the LLM until it stops asking for tools. |
| Context builder | Puts together everything the LLM sees: system prompt, `CLAUDE.md`, memory, chat history, tool list. |
| Permissions + hooks | Checks each tool call before it runs. Can allow, deny, or ask you. Hooks are your own scripts that run before/after tools. |
| Tool runner | Actually runs the tool: read file, edit file, run shell, call MCP server. |

Important: **the LLM never touches your machine**. It only *asks* for a tool call (a small JSON). The harness decides if it runs, and sends the result back.

## 2. The agent loop

![Agent loop](diagrams/02-agent-loop.svg)

This is the whole trick. In pseudo code:

```python
messages = [user_prompt]

while True:
    reply = llm(system_prompt, tools, messages)
    messages.append(reply)

    if not reply.tool_calls:
        show(reply.text)
        break  # done, wait for user

    for call in reply.tool_calls:
        if allowed(call):
            result = run_tool(call)
        else:
            result = "denied by user"
        messages.append(result)
```

Some notes:

- One prompt from you can trigger **many** LLM calls. Each tool result is a new turn.
- Denied tool is not an error. LLM gets "denied" as result and tries another way.
- The LLM is stateless. Every call sends the full history again. The "memory" of the chat is just this list.

## 3. What goes in the context window

![Context window](diagrams/03-context-window.svg)

Every request to the LLM has these pieces, in order:

1. **System prompt** – rules, tone, info about your env (OS, folder, git status).
2. **Tool definitions** – name, description and JSON schema for each tool. This is how LLM knows what tools exist.
3. **`CLAUDE.md` + memory** – your instructions for the project and for you. Harness loads it automatically.
4. **Chat history** – all past messages, tool calls and tool results.
5. **New user message**.

Context window has a limit. When it gets almost full, harness does **compaction**: summarize old history so the work can continue.
This is why big tool outputs (huge files, long logs) are expensive. They eat the window.

## 4. Tools, the hands of the agent

Built in tools in Claude Code, for example:

- `Read`, `Write`, `Edit` – files
- `Bash` – shell, git, tests, build
- `Grep` / `Glob` – search code
- `Agent` – start a subagent with fresh context for a side task
- `WebFetch` / `WebSearch` – internet

Plus **MCP servers**: external programs that add more tools (Gmail, Drive, Jira, your own API). Harness just adds their tool definitions to the list. For the LLM, MCP tool and built in tool look the same.

## 5. Why the harness matters

Same LLM, different harness = very different agent. The harness decides:

- what the model **sees** (context)
- what the model **can do** (tools)
- what the model **is allowed** to do (permissions)
- **when to stop** (loop rules)

Better model helps. But a good harness is what makes it useful in real work.

## Re-render diagrams

```sh
cd diagrams
for f in 01-big-picture 02-agent-loop 03-context-window; do
  excalidraw diagram $f.json --out $f.excalidraw
  excalidraw render $f.excalidraw --out $f.svg
done
```
