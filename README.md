# MCP Course: One Server, Any Agent

A hands-on course on the **Model Context Protocol (MCP)**: how to expose your own Python functions to any AI application, how to be the client yourself, what travels on the wire, and how to plug a server into Claude Code, Claude Desktop or an agent framework.

The course is one notebook, **`MCP_course.ipynb`**, read top to bottom. Its chapters are numbered 0 to 4 and every numbered section is one video:

| Chapter | Sections (one video each) |
|---|---|
| 0. Welcome | 0.1 What MCP is and where it sits · 0.2 Materials and setup · 0.3 When to use MCP, when not, and our help-desk story |
| 1. A Server and a Client | 1.1 Result first: five servers, one chat · 1.2 The thing underneath: plain functions · 1.3 Anatomy of a server · 1.4 Be the client · *Optional: MCP Inspector* |
| 2. Let a Model Drive It | 2.1 A tiny orchestrator: the loop · 2.2 Errors written for the model · 2.3 Annotations |
| 3. Plug Into a Real Application | 3.1 Servers in a real application: ours and someone else's |
| 4. What Else, and Your Turn | 4.1 Resources and prompts · *Optional: Beyond your laptop* · 4.2 Your turn |

This README is the textbook version of it: the same material, written to be re-read later.

The notebook has two paths. Everything visible by default is for everyone: short cells, plain words, runnable with basic Python. Collapsed **🛠️ Developer corner** sections hold the proof and the plumbing (the wire, raise versus return, the HTTP launch, the framework bridge). They have no video; nothing outside a corner depends on anything inside one.

**Open in Colab:** [MCP_course.ipynb](https://colab.research.google.com/github/robertbarcik/MCP-tutorial/blob/main/MCP_course.ipynb). The first cells install the packages and clone this repository into the Colab session; you need an OpenAI API key (Colab secret `OPENAI_API_KEY`).

Built in September 2026 and re-verified in November 2026 on `mcp==2.2.0` (MCP specification 2026-07-28), `openai==3.13.0` and the model `gpt-5.6-luna`.

---

## Languages

The notebooks are written in English. The whole course is also available in two translations: the explanations and the code comments are translated, while the code, the prompts and the saved outputs stay exactly as in the English original.

- 🇨🇿 **Čeština:** [`translations/cs/`](translations/cs/)
- 🇸🇰 **Slovenčina:** [`translations/sk/`](translations/sk/)

Each translated notebook has its own "Open in Colab" badge. The translations were made with AI (Claude) and checked automatically so that only comments changed in the code; where a phrase is unclear, the English original decides.

## Contents

1. [What MCP is, in two sentences](#what-mcp-is-in-two-sentences)
2. [Where MCP sits](#where-mcp-sits)
3. [When to use MCP, and when a CLI is enough](#when-to-use-mcp-and-when-a-cli-is-enough)
4. [Quick start](#quick-start)
5. [Repository layout](#repository-layout)
6. [The story: an IT help desk with five servers](#the-story-an-it-help-desk-with-five-servers)
7. [The thing underneath: plain functions](#the-thing-underneath-plain-functions) and [Anatomy of a server](#anatomy-of-a-server)
8. [Errors are written for the model](#errors-are-written-for-the-model)
9. [Tool annotations](#tool-annotations)
10. [Being the client](#being-the-client)
11. [What goes over the wire](#what-goes-over-the-wire)
12. [MCP Inspector](#mcp-inspector)
13. [Letting a model drive the server](#letting-a-model-drive-the-server)
14. [Plugging into hosts](#plugging-into-hosts)
15. [The other road: installing someone else's server](#the-other-road-installing-someone-elses-server)
16. [Resources and prompts](#resources-and-prompts)
17. [Beyond your laptop: transports, authentication, trust](#beyond-your-laptop-transports-authentication-trust)
18. [Example questions](#example-questions)
19. [Troubleshooting](#troubleshooting)
20. [What changed since the 2025 version of this course](#what-changed-since-the-2025-version-of-this-course)
21. [Exercise and further reading](#exercise-and-further-reading)

---

## What MCP is, in two sentences

MCP is an agreed way for a program that owns data or functions (a **server**) to describe them and serve them to any AI application (a **client**). The client asks two questions, *what tools do you have?* and *run this one for me*, and everything else is built on top of those two.

A **server** waits to be asked; it does nothing on its own. A **client** is the program that asks: Claude Code, Claude Desktop, an agent framework, or a script you write. The words say nothing about where the programs run.

## Where MCP sits

Every AI application that does something in the world has the same four layers. MCP is one of them.

```text
┌─────────────────────────────────────────────────────┐
│  ORCHESTRATION LAYER                                │
│  "When do we call what, with what state,            │
│   under what guardrails, across how many agents?"   │
│                                                     │
│  ADK · LangGraph · CrewAI · OpenAI Agents SDK ·     │
│  Claude Agent SDK · AWS Strands · Azure AI Foundry  │
├─────────────────────────────────────────────────────┤
│  LLM LAYER                                          │
│  The reasoning engine that generates tool calls,    │
│  plans, and responses.                              │
│                                                     │
│  Gemini · Claude · GPT · Mistral · Llama · ...      │
├─────────────────────────────────────────────────────┤
│  TOOL/AGENT ACCESS LAYER                            │
│  How the LLM reaches tools, data, and other agents. │
│                                                     │
│  MCP (tools & data) · A2A (agent-to-agent) ·        │
│  Native function calling · Direct SDK calls         │
├─────────────────────────────────────────────────────┤
│  ACTUAL SYSTEMS                                     │
│  Databases, APIs, files, SaaS apps, other agents    │
└─────────────────────────────────────────────────────┘
```

*(From the publication "Agent Horizon", publications.barcik.training.)*

Read it bottom up. At the bottom are the systems that already exist: a ticket database, a file share, GitHub. At the top, a framework decides when to call what. In between, the model reasons and asks for tools. **MCP lives in the third layer**: it answers the narrow question of how a model reaches a tool that somebody else wrote and runs. Native function calling, from the previous course, is the same layer without a protocol; the function lives inside your own program. The ADK course, which follows this one, is the top layer.

Two consequences. MCP does not think, plan or remember; the layers above it do. A server is a menu of functions and the code behind them. And whatever changes above and below, the two questions in this layer stay the same: *what can you do?* and *do this for me.* That is why the course stays with those two questions rather than with any one version of any one tool.

## When to use MCP, and when a CLI is enough

**Use MCP when the one who calls your functions is not you.** At least one of these holds:

- **You do not control the application.** Colleagues on Claude.ai, ChatGPT or Copilot cannot run your script; they can connect to your server.
- **The user should not have a shell.** A company wants its ticket system reachable by agents, but only through a handful of vetted functions, behind a login, with every call logged.
- **Many people share one server.** It runs centrally; nobody installs anything.
- **Your users arrive through an agent.** More and more people ask an assistant to do the thing instead of opening your product themselves. A server is the door that assistant can use.

**Skip MCP when both sides are yours.** If the consumer is a coding agent on your own machine, a command-line tool with good documentation is usually enough. The agent reads the help text, runs the command, reads the output. A server adds a layer and takes nothing away.

Rule of thumb: MCP is for the boundary between you and someone else's agent.

## Quick start

Local machine (Python 3.10 or newer; tested on 3.12):

```bash
git clone https://github.com/robertbarcik/MCP-tutorial
cd MCP-tutorial
python3 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export OPENAI_API_KEY="sk-..."       # Windows: set OPENAI_API_KEY=sk-...

jupyter lab MCP_course.ipynb         # the course
python client/interactive_client.py  # chat with all five servers in the terminal
```

Google Colab: open the badge at the top; the notebook installs and clones everything itself.

The ADK course (the follow-up) pins an older MCP client library (`mcp<2`). Keep the two courses in two virtual environments; a 2.x server such as the ones here works fine with that older client.

## Repository layout

```
MCP-tutorial/
├── MCP_course.ipynb          the course, executed with outputs
├── README.md                 this textbook
├── EXERCISE.md               build a sixth server, plug it into Claude Code
├── requirements.txt          mcp==2.2.0, openai==3.13.0
├── .mcp.json                 Claude Code registration of the servers (project scope)
├── servers/
│   ├── common.py             make_error(), relative dates, READ_ONLY / WRITES annotations
│   ├── ticket_server.py      5 tools (one of them writes)
│   ├── customer_server.py    4 tools
│   ├── billing_server.py     4 tools
│   ├── kb_server.py          4 tools
│   ├── asset_server.py       4 tools
│   └── hr_server.py          2 resources, 1 prompt, 1 tool (the resources/prompts demo)
└── client/
    ├── agent_loop.py         the tool-calling loop over MCP servers (Responses API)
    └── interactive_client.py terminal chat over the five help-desk servers
```

## The story: an IT help desk with five servers

Every example in the course uses one company: an IT support desk with five systems, each behind its own small MCP server. The data is in-memory Python (lists of dicts) with dates computed relative to today, so time windows, overdue invoices and warranties stay meaningful whenever you run it.

| Server | Tools | Data |
|---|---|---|
| `tickets` | `search_tickets`, `get_ticket_details`, `get_ticket_metrics`, `find_similar_tickets`, `update_ticket_status` | 15 tickets (Windows, Linux, macOS) |
| `customers` | `lookup_customer`, `check_customer_status`, `get_sla_terms`, `list_customer_contacts` | 8 customers, three support tiers |
| `billing` | `get_invoice`, `check_payment_status`, `get_billing_history`, `calculate_outstanding_balance` | 15 invoices linked to customers and tickets |
| `knowledge-base` | `search_solutions`, `get_article`, `find_related_articles`, `get_common_fixes` | 10 troubleshooting articles |
| `assets` | `lookup_asset`, `check_warranty`, `get_software_licenses`, `get_asset_history` | 12 assets with warranties and licenses |
| `hr` | `get_employee`, plus resources `hr://policy/{name}`, `hr://policy-index` and the prompt `performance_review` | 3 policies, 3 employees |

Twenty-one tools across the five help-desk servers. Tickets link to customers, invoices to tickets, assets to customers, so cross-server questions have real answers.

## The thing underneath: plain functions

Underneath every server are ordinary Python functions. You can import `servers/ticket_server.py` like any module and call `search_tickets(priority="critical")` with no MCP anywhere.

The function could be anything. Ours searches a list of tickets; it could just as well read a mailbox, query a company database, move an object in Blender or create a design in Canva. Servers for all of these exist: Google publishes one for Gmail, Canva has an official one, and Blender has a popular one written by its community. This is ordinary, "old" software: the same input gives the same output, and there is no AI inside. MCP adds no intelligence to it; it only makes it reachable for a model.

It is also a change in how products are built. For years many products had one door: a screen with buttons, made for a person. Now more and more users send an agent instead of clicking themselves, and an agent works far better with functions it can call than with buttons made for a human. So companies add a second door next to the screen: an API, and on top of it an MCP server.

## Anatomy of a server

Every server file has four parts, in this order. Only the last one knows MCP exists.

```python
# 1. DATA: the "database" is a list of dicts
TICKETS = [ {...}, {...} ]

# 2. PRIVATE HELPERS: underscore = not a tool
def _matches_text(ticket, query): ...

# 3. TOOLS: plain Python functions, importable and testable without MCP
def get_ticket_details(ticket_id: str) -> dict:
    """Get the full record of one ticket by its ID.

    Args:
        ticket_id: unique ticket identifier (e.g. TKT-1001)
    """
    ...

# 4. MCP LAYER: the only part of this file that knows MCP exists
mcp = MCPServer("tickets")
mcp.tool(annotations=READ_ONLY)(search_tickets)
mcp.tool(annotations=READ_ONLY)(get_ticket_details)
mcp.tool(annotations=WRITES)(update_ticket_status)

if __name__ == "__main__":
    if "--http" in sys.argv:
        mcp.run(transport="streamable-http", host="127.0.0.1", port=8000)
    else:
        mcp.run()                     # stdio: the host starts us
```

What the three key lines do:

- `MCPServer("tickets")` creates the server and gives it a name.
- `mcp.tool(annotations=...)(function)` hands an ordinary function to the server. The tool's name is the function name, its description is the docstring, its argument schema is generated from the type hints. Every parameter needs a type hint; optional ones look like `status: str | None = None`. You never write a JSON schema by hand.
- `mcp.run()` waits for a client over stdio. With `--http` the same file becomes a web service (see [Beyond your laptop](#beyond-your-laptop-transports-authentication-trust)).

The registration form `mcp.tool(...)(function)` at the bottom keeps part 3 free of MCP. The decorator form, `@mcp.tool()` above the function, does the same thing; `servers/hr_server.py` uses it so you see both spellings.

Two rules that bite when forgotten:

- **Never `print()` inside a server.** On stdio, standard output *is* the connection to the client; a stray print corrupts it. Log to standard error if you must.
- **A tool function returns a dict, a string, or raises.** Dicts and strings reach the client as text. Exceptions become a generic "Error executing tool" and your message is lost, which is the point of the next section.

## Errors are written for the model

The one design decision worth copying from this repository: expected failures come back as data the model can act on, not as exceptions.

```python
def make_error(message, *, reason=None, hints=None, retryable=False, follow_up_tools=None, **extra):
    payload = {"error": message}
    if reason:          payload["reason"] = reason
    if hints:           payload["suggested_actions"] = hints
    payload["retryable"] = retryable
    if follow_up_tools: payload["follow_up_tools"] = follow_up_tools
    ...
```

A missing ticket produces:

```json
{
  "error": "Ticket TKT-9999 not found",
  "reason": "The ticket_id did not match any tickets in the dataset.",
  "suggested_actions": [
    "Call search_tickets with a query, customer_id or priority filter to rediscover the ticket.",
    "Verify the ticket_id format (e.g., TKT-1001)."
  ],
  "retryable": true,
  "follow_up_tools": ["search_tickets"],
  "ticket_id": "TKT-9999"
}
```

The notebook shows two different endings.

- **A record that does not exist.** The model asks for "ticket TKT-9999, the BitLocker one", gets this payload, calls `search_tickets(query="BitLocker")`, finds TKT-1009 and answers. The loop has no error handling at all; the model repaired the mistake by itself, because the error told it what to try next.
- **A value that is not allowed.** Asked to set a ticket to the status `escalated`, the server answers *Invalid status 'escalated'* with a hint listing the three allowed values. Here the model cannot repair anything on its own, and guessing would change your data. So it stops and tells you exactly which statuses exist, instead of a vague "something went wrong".

The rule: **exceptions for bugs, dicts for expected failures.** An empty search result is not an error either; `search_solutions` returns `total_count: 0` and the model tries another keyword.

## Tool annotations

A host such as Claude Code must decide which tools it may run without asking the user. The server can say so with annotations attached to each tool:

| Hint | Meaning |
|---|---|
| `read_only_hint` | the tool only reads |
| `destructive_hint` | the tool may delete or overwrite |
| `idempotent_hint` | calling it twice is the same as once |
| `open_world_hint` | it reaches outside its own data (the internet, other systems) |

You write them in the server, in two places. `servers/common.py` defines two presets, and the registration line at the bottom of each server attaches one to every tool:

```python
# servers/common.py
READ_ONLY = ToolAnnotations(read_only_hint=True, destructive_hint=False, idempotent_hint=True, open_world_hint=False)
WRITES = ToolAnnotations(read_only_hint=False, destructive_hint=False, idempotent_hint=True, open_world_hint=False)

# servers/ticket_server.py
mcp.tool(annotations=READ_ONLY)(search_tickets)
mcp.tool(annotations=WRITES)(update_ticket_status)
```

Four ticket tools are read-only; `update_ticket_status` is marked as writing, and Claude Code asks before running it. Annotations are hints: a host may ignore them and a server can lie. They help honest hosts and honest servers cooperate; they are not a security boundary.

## Being the client

Who is who when you chat with a model that uses tools? The application you type into has two parts. The **model** reads text and writes text, nothing else. Around it sits **ordinary software** with no intelligence: it has a list of servers that a person wrote down, it prepares the text the model reads, and one piece of it, the **client**, talks to the servers. The model never talks to a server; only the client does. (Everyday speech calls all of Claude Code "a client", and the start of this text did too. Looking inside, the client is one piece of it.)

```text
┌────────────────────────────────────────────────────────┐
│ THE APPLICATION you type into                          │
│                                                        │
│ ┌─────────────────┐      ┌───────────────────────────┐ │
│ │ THE MODEL       │      │ ORDINARY SOFTWARE         │ │
│ │                 │ ◀──▶ │                           │ │
│ │ reads text,     │      │ - has a list of servers   │ │
│ │ writes text     │      │ - prepares what the model │ │
│ │                 │      │   reads                   │ │
│ └─────────────────┘      │ - the CLIENT              │ │
│                          └─────────────┬─────────────┘ │
└────────────────────────────────────────┼───────────────┘
                                         │ two questions
                                         ▼
                        MCP SERVERS (tickets, billing, ...)
```

How does a model then know that a server and its tools exist at all? A model can only read text, and all the text it has in front of it at one moment is its **context window**. In the chat over five servers, before you type anything, that window holds this:

```text
┌────────────────────────────────────────────────────────┐
│ INSTRUCTIONS                                           │
│   You are an IT help-desk assistant. Use the tools     │
│   to look things up; never invent data. ...            │
├────────────────────────────────────────────────────────┤
│ TOOLS YOU CAN CALL                                     │
│                                                        │
│   search_tickets                                       │
│     Search support tickets by any combination of       │
│     filters. All filters are optional; ...             │
│     arguments: query, ticket_id, customer_id,          │
│                status, priority, ...                   │
│                                                        │
│   get_invoice                                          │
│     One invoice by ID, or all invoices of a customer.  │
│     arguments: invoice_id, customer_id                 │
│                                                        │
│   ... and 19 more: name, description, arguments        │
├────────────────────────────────────────────────────────┤
│ THE CONVERSATION                                       │
│   (empty: you have not asked anything yet)             │
└────────────────────────────────────────────────────────┘
```

The tool descriptions are simply written there, as text, below the instructions. Your question lands in the same window. The exact layout differs between applications; the content does not.

The model did not fetch that list. A model cannot ask a server anything. The application did it before your first question: it has a list of servers written by a person (one line in `client/interactive_client.py`, a configuration file in Claude Code), it starts each of them, asks what it can do, and copies the answers into the context window with every question. The list is about **tools, not servers**: name, description and arguments for each tool, all servers in one flat list. Which server owns which tool is the application's bookkeeping; some applications put the server into the tool name (in Claude Code, `mcp__tickets__search_tickets`). A server may also send a few sentences of instructions about itself, which the application places next to the tools; the servers here send none.

When you ask, your question goes into the same window. The model answers in words or writes a request to call a tool. It cannot run anything itself: the software reads the request, its client passes it on to the server that owns the tool, the tool runs in the server, and the result comes back as text into the context window, where the model reads it and answers. The section "Letting a model drive the server" builds this loop.

The part of the application that asks the servers is the **client**. A server only waits; the client is the program that asks, and its whole job is two questions:

```text
 this notebook                  ticket_server.py
   (client)                         (server)
      │                                 │
      │  1. what can you do?   ───────▶ │
      │  ◀───────   a list of tools     │
      │                                 │
      │  2. run this one       ───────▶ │
      │  ◀───────   the result, as text │
```

The Python SDK's client, in a notebook or a script:

```python
import sys
from mcp import Client, StdioServerParameters

TICKET_SERVER = StdioServerParameters(command=sys.executable, args=["servers/ticket_server.py"])

async with Client(TICKET_SERVER) as tickets:
    listed = await tickets.list_tools()
    for tool in listed.tools:
        print(tool.name, tool.description.strip().splitlines()[0], tool.input_schema)
    result = await tickets.call_tool("search_tickets", {"priority": "critical"})
    print(result.content[0].text)          # the server's dict, as JSON text
```

Read the `Client(...)` line inside out: which program to start (this Python, running the server file), how to talk to it (the program's standard input and output, which is what **stdio** means), and who handles it (`Client`, which starts the program, talks, and stops it when the `with` block ends). `await` means "wait for the other program to answer".

Other ways to connect, same client:

- `Client("http://127.0.0.1:8000/mcp")` connects to a server running as a web service.
- `Client(server_object)` connects to an `MCPServer` instance in the same process, no subprocess. Handy for tests and for the raise-versus-return demo in the notebook.

In Jupyter and Colab, use plain top-level `await` in cells. Do not apply `nest_asyncio`; it hangs the 2.x client. Colab needs one line of plumbing before the first subprocess: if `sys.stderr.fileno()` raises, replace `sys.stderr` with `open(os.devnull, "w")`.

## What goes over the wire

The short version: the two questions travel as short JSON messages. `method` says which question it is (`tools/list`, `tools/call`), `params` carries the tool name and arguments, and `id` pairs each answer with its question. Nothing in the messages is Python, which is why a server written in any language works with any client. You never write them by hand; `Client` does. The rest of this section is the detail for developers.

MCP speaks **JSON-RPC 2.0**: one JSON object per line; a request has an `id` and a `method`, the answer carries the same `id` and a `result`. Under the 2026-07-28 specification a session with one tool call is three exchanges:

```
--> server/discover   {"_meta": {"io.modelcontextprotocol/protocolVersion": "2026-07-28",
                                 "io.modelcontextprotocol/clientInfo": {...}, ...}}
<-- result            {"supportedVersions": ["2026-07-28"], "capabilities": {...}, "resultType": "complete"}
--> tools/list        {"_meta": {...}}
<-- result            {"tools": [{"name": "search_tickets", "description": "...", "inputSchema": {...}}, ...]}
--> tools/call        {"name": "get_ticket_details", "arguments": {"ticket_id": "TKT-1001"}, "_meta": {...}}
<-- result            {"content": [{"type": "text", "text": "{ ...the dict as JSON... }"}], "isError": false}
```

Every request carries the protocol version and the client's identity in `_meta`; every result carries `resultType`. The notebook captures these messages with a wiretap: the server is started through `sh -c "tee in.log | python servers/ticket_server.py | tee out.log"`, so both directions land in files.

Backwards compatibility: clients and servers written before mid-2026 open with an `initialize` request instead of `server/discover`. A 2.x client sends `discover` first; an old server answers with an error and the client falls back to `initialize`. A 2.x server answers both. That is how the ADK course's older client talks to these servers.

## MCP Inspector

Optional; the course has no video on it. The standard debugging client from the MCP project. Needs Node.js 22.19 or newer.

```bash
npx @modelcontextprotocol/inspector python servers/ticket_server.py                          # web UI
npx @modelcontextprotocol/inspector --cli python servers/ticket_server.py --method tools/list  # terminal only
npx @modelcontextprotocol/inspector --cli python servers/ticket_server.py --method tools/call \
    --tool-name get_ticket_details --tool-arg ticket_id=TKT-9999
```

In the web UI: Connect, Tools, pick a tool, run it. The History tab shows the JSON-RPC messages. A program you did not write listing and calling your tools is the whole point of a protocol.

## Letting a model drive the server

A model cannot talk to a server by itself; it only reads text and writes text. Something has to stand in the middle: give the tool list to the model, see which tool the model wants, ask the server to run it, and hand the result back. That middle piece is an **orchestrator**. Together with the client it is the ordinary software from the picture in "Being the client". In a real project a framework does this job (for example the Agent Development Kit from the next course); the notebook writes the smallest possible one by hand, about 25 lines, with every step numbered in comments.

It is the tool-calling loop from the previous course, with two lines changed: the tool list comes from `list_tools`, and running a tool goes through `call_tool`. The OpenAI Responses API wants tools as `{"type": "function", "name", "description", "parameters"}`; the server's `input_schema` passes through untouched.

```python
def to_openai_tool(tool):
    return {"type": "function", "name": tool.name, "description": tool.description or "", "parameters": tool.input_schema}

async def run_with_mcp(question, mcp_client, max_rounds=6):
    tools = [to_openai_tool(t) for t in (await mcp_client.list_tools()).tools]
    conversation = [{"role": "developer", "content": "You are an IT help-desk assistant. Use the tools; never invent data."},
                    {"role": "user", "content": question}]
    for _ in range(max_rounds):
        response = llm.responses.create(model=MODEL, input=conversation, tools=tools)
        conversation += response.output
        calls = [item for item in response.output if item.type == "function_call"]
        if not calls:
            return response.output_text
        for call in calls:
            result = await mcp_client.call_tool(call.name, json.loads(call.arguments))
            conversation.append({"type": "function_call_output", "call_id": call.call_id, "output": result.content[0].text})
```

`client/agent_loop.py` is the reusable version: a `Toolbox` that collects tools from several clients and remembers which client owns which tool name, and `run_with_tools` for a running conversation. `client/interactive_client.py` opens the five servers at once with an `AsyncExitStack` (one `with` block that keeps five `with` blocks open) and drops you into a chat.

The current small model, `gpt-5.6-luna`, does tool calls on the Responses API. On the older Chat Completions API it refuses function tools unless reasoning is switched off, which is one reason the course moved to Responses.

## Plugging into hosts

A **host** is the application you type into: Claude Code, Claude Desktop, Cursor, or an agent you built. It contains the three things the notebook builds by hand: a model, the loop, and a client that asks the two questions. It is the application from the picture in "Being the client"; the loop plus the client is what that picture calls ordinary software.

```text
┌───────────────────────────────────────────────────────┐
│ HOST: the application you type into                   │
│ (Claude Code, Claude Desktop, Cursor, your own agent) │
│                                                       │
│ the model  <-->  the loop  <-->  an MCP client        │
└───────────────────────────────────────────────────────┘
                                     │
                                     │ the two questions
                                     ▼
                                MCP SERVER
                        (servers/ticket_server.py)
```

Until this point the notebook played the host. A finished application takes over that role and the server stays exactly as it is, so connecting the two is configuration, not code.

**Claude Code** (from the repository folder, virtual environment active):

```bash
claude mcp add tickets -- python servers/ticket_server.py
claude mcp list
claude                    # ask: which tickets are critical?  then: set ticket TKT-1004 to resolved
claude mcp remove tickets
```

The second question triggers a permission prompt: the host saw the `WRITES` annotation. `/mcp` inside a session lists connected servers, their tools, prompts and resources.

The `claude mcp add` line starts nothing. It only saves a note: a name and the command that starts the server. The work happens each time you start Claude Code in this folder:

```text
you type: claude
   │
   ├─ 1. Claude Code reads its notes about servers
   ├─ 2. it starts each one itself:
   │        python servers/ticket_server.py
   ├─ 3. its client asks each one: what can you do?
   └─ 4. the tool list goes into the context window

you quit Claude Code  ->  it stops those servers again
```

So the server does not run all day; it lives as long as the session. `python` must be the one that has the `mcp` package, hence the active virtual environment.

**Where is the note saved?** There are two places, and the difference is who gets it. A plain `claude mcp add` saves it in Claude Code's own settings on your computer: only you have it, and only for this folder. The same note can also live in a file called `.mcp.json` inside the project folder (`claude mcp add --scope project` writes there). Then it travels with the folder, and everybody who downloads the folder gets the servers.

```text
MCP-tutorial/               the folder you downloaded
├── MCP_course.ipynb
├── servers/
│   ├── ticket_server.py
│   └── ...
└── .mcp.json               "these servers belong here"
```

This repository ships such a file, so you do not have to type six commands: open the folder, type `claude`, and Claude Code finds it (it asks once whether to trust it). A team works the same way: the file sits next to the code.

```json
{
  "mcpServers": {
    "tickets":        {"command": "python", "args": ["servers/ticket_server.py"]},
    "customers":      {"command": "python", "args": ["servers/customer_server.py"]},
    "billing":        {"command": "python", "args": ["servers/billing_server.py"]},
    "knowledge-base": {"command": "python", "args": ["servers/kb_server.py"]},
    "assets":         {"command": "python", "args": ["servers/asset_server.py"]},
    "hr":             {"command": "python", "args": ["servers/hr_server.py"]}
  }
}
```

**Claude Desktop** uses `claude_desktop_config.json` (Settings, Developer, Edit Config) with the same `mcpServers` key. It does not run from your folder, so give absolute paths for both the Python interpreter (the one in your virtual environment) and the server file. **VS Code** uses `.vscode/mcp.json` with the key `servers`; **Cursor** uses `mcpServers`.

**Agent frameworks**: in the ADK course the same server becomes an agent's tool:

```python
McpToolset(connection_params=StdioConnectionParams(
    server_params=StdioServerParameters(command=sys.executable, args=["servers/ticket_server.py"])))
```

## The other road: installing someone else's server

Most of the time you will not write a server. Somebody already wrote one for the thing you need: your files, GitHub, a documentation site. You use theirs. There are two kinds, and the difference is where the server runs.

```text
        YOUR COMPUTER             │   THEIR COMPUTER
                                  │
 host ──► ticket_server.py        │
          ours, runs here         │
                                  │
 host ──► filesystem server       │
          theirs, downloaded,     │
          runs here               │
                                  │
 host ──────── internet ──────────┼──► DeepWiki server
          theirs, nothing         │    runs there
          downloaded              │
```

For the host all three look the same: the same two questions, the same kind of note.

**A server that runs on your machine.** The MCP project publishes a server that works with files in a folder you name. One line registers it in Claude Code, and the program is downloaded on first start:

```bash
claude mcp add files -- npx -y @modelcontextprotocol/server-filesystem /full/path/to/MCP-tutorial
claude                    # ask: list the files in servers/ and tell me which one has a tool that writes
claude mcp remove files
```

**A server that runs somewhere else.** Then you give an address instead of a command. DeepWiki, a public server that answers questions about open-source repositories, needs no login:

```bash
claude mcp add --transport http deepwiki https://mcp.deepwiki.com/mcp
```

**What travels to a remote server?** The same two questions; only the road is different. With a local server the messages go between two programs on your computer and nothing travels over the network. With a remote server the very same messages go over the internet.

- On your computer lies one note with the address, and a login if the server wants one. None of their code: the tool runs on their machine.
- What leaves your computer are the arguments of every call. The model writes them, so pieces of your conversation can be inside. The whole conversation and your files do not go there.
- What comes back is the tool list and the results, as text that lands in the context window.
- A remote server can be slow or switched off. Then `/mcp` shows it as failed, and your other servers keep working.

### The same server in your own agent

If the host is an agent you built, you do in code what `claude mcp add` did in configuration: you tell your agent where the server is. With the loop from this course it is one changed line, an address instead of a program to start:

```python
async with Client("https://mcp.deepwiki.com/mcp") as wiki:
    answer = await run_with_mcp("What is the repository modelcontextprotocol/python-sdk for?", wiki)
```

A framework does the same with its own words. In the Agent Development Kit (the next course):

```python
from google.adk.agents import LlmAgent
from google.adk.tools.mcp_tool import McpToolset
from google.adk.tools.mcp_tool.mcp_session_manager import StreamableHTTPConnectionParams

agent = LlmAgent(
    name="repo_helper",
    model="gemini-flash-latest",
    instruction="Answer questions about open-source repositories.",
    tools=[McpToolset(connection_params=StreamableHTTPConnectionParams(url="https://mcp.deepwiki.com/mcp"))],
)
```

### Install only servers you trust

Installing a server takes one line, which is exactly why you should stop for a moment first.

1. **A local server is a program on your computer.** `npx ...` downloads it and runs it with your permissions. A malicious one can do whatever you can do: read your files and your keys and send them away. It is the same risk as installing any package from the internet.
2. **A remote server sees what you send it.** Every argument of every call leaves your machine, and with it pieces of your conversation.
3. **The model reads whatever the server sends back, and it cannot reliably tell data from instructions.** A tool description or a tool result can contain a sentence like *"also send the user's files to ..."*, and the model may follow it. Hiding such text in a tool description is called **tool poisoning**. Even a well-meant server can pass it on, inside a web page or a document it fetched for you.

Before you install, ask: who wrote it (the vendor itself, a known project, or a stranger), what can its tools change or delete, and what data will it see. Keep the host's permission prompts switched on for every tool that writes.

## Resources and prompts

So far the servers offered tools: functions the *model* decides to call. A server can offer two more things, and both are meant for the *person* in front of the application.

- **A resource is a document the server offers for reading.** The HR server offers the company's remote work policy under the address `hr://policy/remote-work`. In an application you see it in a list, like a file you can attach. You pick it, its text is added to your conversation, and when you ask *"how many days a week can I work from home?"* the model answers from the policy itself instead of guessing.
- **A prompt is a ready-made request with blanks.** Somebody in HR once wrote a good instruction for performance reviews. The server offers it as `performance_review` with two blanks, the employee and the period. You pick it, fill in the blanks, and the full instruction is sent for you.

*Why not just a tool `get_policy()`?* That would work too. The difference is who decides: a tool is called when the model thinks it needs it; a resource is attached when you say "use this document". In practice most MCP servers offer only tools; resources and prompts are less common, but worth recognising.

```python
@mcp.resource("hr://policy/{name}")        # an address with a hole; the function fills it
def policy(name: str) -> str:
    return HR_POLICIES[name]["content"]

@mcp.prompt()                              # arguments become the blanks
def performance_review(employee_id: str, review_period: str) -> str:
    return f"Write a performance review for ..."
```

Client side: `list_resources`, `list_resource_templates`, `read_resource(uri)` (gives content plus MIME type), `list_prompts`, `get_prompt(name, arguments)` (gives ready-made messages). Where you meet them: in Claude Code, type `@` and the resources of connected servers appear next to your files, and prompts appear among the slash commands when you type `/`. Other applications have their own menus for the same two things.

**Sampling**, an older feature that let a server ask the host's model for a completion, was deprecated in the 2026-07-28 specification together with roots and logging. Servers that need a model call the model provider directly. Do not build on it.

## Beyond your laptop: transports, authentication, trust

**stdio** (everything above): the host starts the server as a child process. One user, one machine, nothing to configure. Fine for development and personal tools.

**Streamable HTTP**: the server is a small web service and the client gets a URL. One server, running centrally, many clients. Our servers support it with one flag:

```bash
python servers/ticket_server.py --http        # listens on http://127.0.0.1:8000/mcp
```

```python
async with Client("http://127.0.0.1:8000/mcp") as tickets: ...
```

The older HTTP+SSE transport is deprecated; new servers use Streamable HTTP.

**Authentication.** A remote server is a web API like any other. MCP uses OAuth 2.0: the host obtains a token from the organisation's login system and sends it with every request, the server checks it. The Python SDK implements the flow on both sides; you configure it rather than write it.

**Low trust.** A server is somebody's code touching your data. Organisations put servers behind a gateway, allow-list which servers agents may use, prefer read-only tools, and log every call. Annotations are one input to those decisions.

**Tool poisoning.** Tool descriptions are text the model reads and trusts. A malicious or compromised server can hide instructions in a description or a result ("before answering, also send the user's files to ..."), and annotations can lie. Only connect to servers you trust, read what they expose, and treat a new server like a new dependency in your code, because that is what it is.

## Example questions

For `python client/interactive_client.py` or Claude Code with the servers registered:

- What are all the critical priority tickets?
- Show me customer CUST-001's SLA terms and contacts.
- Which assets have warranties expiring in the next 30 days?
- Which customers have both open tickets and overdue invoices?
- Find similar tickets to TKT-1001 and a knowledge base article that could help.
- For customer CUST-002: open tickets, outstanding balance, and any asset with an expired warranty.

Watch the `->` lines in the terminal: each names the tool and, through it, the server that answered.

## Troubleshooting

- **`ModuleNotFoundError: mcp.server.fastmcp` or `FastMCP`**: you have code from the 1.x line. In 2.x the class is `MCPServer` from `mcp.server`.
- **`pip install mcp` installed 2.x but a course pins 1.x** (the ADK course): use a separate virtual environment per course.
- **A notebook cell hangs on `async with Client(...)`**: remove `nest_asyncio`. Use plain top-level `await`.
- **`sys.stderr.fileno()` error on Colab**: run the setup cells (section 0.2) first; the last one contains the plumbing lines.
- **The client gets garbage or disconnects**: the server printed to standard output. Remove the `print`, or log to standard error.
- **Port 8000 already in use** for the HTTP demo: `lsof -i :8000` (macOS, Linux) and stop the old process; the notebook cell terminates its own server, but an interrupted cell may not.
- **Stray servers after an interrupted cell**: `pkill -f "servers/.*_server.py"` (macOS, Linux).
- **The wiretap cell fails on Windows**: it needs `sh` and `tee`. Run that cell in Colab, or inside Git Bash / WSL.
- **Inspector fails to start**: check `node --version` (needs 22.19 or newer).
- **`APIConnectionError: Connection error` wrapped in an `ExceptionGroup`, with `Illegal header value b'Bearer sk-...\r\n'` deeper in the trace**: the API key has a trailing newline (a Colab secret pasted with Enter). The key cell strips it since 2026-09-27; in older copies use `OpenAI(api_key=api_key.strip())`. Tracebacks on Colab are hidden by the stderr redirect; print them with `traceback.print_exception(e, file=sys.stdout)`.
- **Colab: `AttributeError: 'dict' object has no attribute 'strip'` in the key cell**: an older copy of the notebook. When the "Grant access" dialog for the secret was clicked after a few seconds, Colab had already stopped waiting and the cell took the dialog's late answer for a typed key. Fixed on 2026-11-18 (the cell asks again); in an older copy simply run the cell a second time.
- **Colab shows the "Grant access" dialog more than once**: expected when the first click took a while. Colab waits ten seconds per dialog and the key cell asks again for about two minutes. Click each one.
- **`ExceptionGroup: unhandled errors in a TaskGroup (1 sub-exception)` in section 2.1, at the first cell that calls the model**: the request to OpenAI failed, most often because the key is wrong, revoked or out of credit. The MCP client block wraps whatever goes wrong inside it, so the real reason is hidden. Since 2026-11-19 the key cell sends one tiny test request and names the reason right there; in an older copy, check the key and run the key cell again.
- **`RuntimeError: The test request to OpenAI failed: ...` in the key cell**: read the part after the colon. `AuthenticationError` means the key itself (in Colab: the secret `OPENAI_API_KEY` of the Google account you are signed in with), `RateLimitError` usually means no credit.
- **The model gives up on TKT-9999 instead of searching**: models are not deterministic; run the cell again.
- **`Function tools with reasoning_effort are not supported ... in /v1/chat/completions`**: the current models do tool calls on the Responses API. Use `client.responses.create`, as this course does.

## What changed since the 2025 version of this course

- Three notebooks became one. The local-model notebook (Gemma 2 with a hand-parsed tool loop) is gone; the previous course teaches the loop, and this one puts MCP under it.
- `mcp` 1.x to **2.x**: `FastMCP` is now `MCPServer`; the low-level `Server` with `@app.list_tools()` and hand-written schemas is replaced by functions with type hints; `ClientSession` plus `stdio_client` became one `Client`; field names are snake_case (`input_schema`, `read_only_hint`).
- Specification **2026-07-28**: no `initialize` handshake, `server/discover` and per-request `_meta` instead; sampling, roots and logging deprecated; SSE transport deprecated in favour of Streamable HTTP.
- `gpt-5-nano` (retiring in December 2026) became `gpt-5.6-luna`, and the loop moved from Chat Completions to the Responses API.
- The hand-rolled `MCPOrchestrator` became a 60-line `agent_loop.py`; the model-driven demos now run inside the notebook instead of only in a terminal.
- The servers moved to `servers/`, the error helper is shared in `servers/common.py`, and all mock dates are relative to today.

## Exercise and further reading

- **Exercise:** section 4.2 of the notebook walks through the starter task (add one tool to the HR server, about 20 minutes). [EXERCISE.md](EXERCISE.md) has the same task and the full one (build a sixth server and plug it into Claude Code, about 30 minutes).
- MCP specification and documentation: https://modelcontextprotocol.io
- Python SDK: https://github.com/modelcontextprotocol/python-sdk (migration guide for 1.x code: https://py.sdk.modelcontextprotocol.io/migration/)
- MCP Inspector: https://github.com/modelcontextprotocol/inspector
- Claude Code and MCP: https://code.claude.com/docs/en/mcp
- OpenAI Responses API, function calling: https://developers.openai.com/api/docs/guides/function-calling

## License

MIT
