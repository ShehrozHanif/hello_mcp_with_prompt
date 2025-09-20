
# Quick summary (one-liner)

`server.py` **defines reusable prompts** (`format` and `summarize`) and exposes them over MCP; `client.py` **asks the server what prompts exist** and **requests one** (with an argument) so a caller/LLM can use the returned messages.

---

## server.py — full walkthrough

```py
from pydantic import Field
from mcp.server.fastmcp import FastMCP
from mcp.server.fastmcp.prompts import base
from mcp.types import PromptMessage, TextContent
```

* `Field` is only used to add descriptions and enable automatic schema validation for prompt arguments.
* `FastMCP` is the server SDK entrypoint that registers prompts/resources/tools and exposes them over HTTP/stream.
* `base` contains helper message classes like `UserMessage` used to build the prompt’s message objects.
* `PromptMessage` and `TextContent` are alternative ways to build typed prompt messages (role + typed content).

```py
mcp = FastMCP("DocumentMCP", stateless_http=True)
```

* Creates an MCP server instance named `"DocumentMCP"`. `stateless_http=True` means the server is exposed over HTTP without requiring complex session state handling (simpler for inspector / direct client hits).

```py
docs = {
    "plan.md": "...",
    "spec.txt": "...",
}
```

* Local in-memory docs store used by examples; in real apps this could come from DB / filesystem / S3.

### Prompt: `format`

```py
@mcp.prompt(name="format", description="Rewrites the contents of the document in Markdown format.")
def format_document(doc_content: str = Field(...)) -> list[base.Message]:
    prompt = f"""Your goal is to reformat a document to be written with markdown syntax...{doc_content}..."""
    return [base.UserMessage(prompt)]
```

* `@mcp.prompt` registers a prompt template with MCP.
* The function accepts `doc_content` (document text). Pydantic `Field` adds a description to the prompt schema.
* It returns a **list of message objects** — here a single `UserMessage` that contains the instruction. The MCP server will serialize this into the `prompts/get` response.
* Important: this is *parameterized* — client provides `doc_content` and the server builds the message(s) with that content inserted safely.

### Prompt: `summarize`

```py
@mcp.prompt(name="summarize", description="Summarizes the contents of the document.")
def summarize_document(doc_content: str = Field(...)) -> list[PromptMessage]:
    prompt_text = f"""Your goal is to summarize...{doc_content}..."""
    return [PromptMessage(role="user", content=TextContent(type="text", text=prompt_text))]
```

* Equivalent purpose but uses `PromptMessage` and `TextContent` types to construct the returned messages. The result shape will be the same semantically — messages ready to be fed to an LLM.

```py
mcp_app = mcp.streamable_http_app()
```

* Exposes the MCP server as an ASGI app (Starlette/FastAPI style) so a client can call `prompts/list` and `prompts/get` via JSON-RPC POSTs.

---

## client.py — full walkthrough

```py
import requests
url = "http://localhost:8000/mcp/"
headers = {"Accept": "application/json,text/event-stream"}
```

* Simple sync HTTP client using `requests`. It posts JSON-RPC bodies to the MCP endpoint.

```py
def get_body(method: str, params: dict = {}, id: int = 1):
    return {"jsonrpc": "2.0", "method": method, "id": id, "params": params}
```

* Builds JSON-RPC request structure.

### List prompts

```py
response_list = requests.post(url, headers=headers, json=get_body("prompts/list", id=1))
print("\nList Prompts:", response_list.text)
```

* Calls `prompts/list`. The server will return a JSON-RPC response with `result.prompts` — an array of prompt metadata (name, title/description, arguments schema). Example result:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "prompts": [
      { "name": "format", "description": "Rewrites ...", "arguments": [ /* schema */ ] },
      { "name": "summarize", "description": "Summarizes ..." }
    ]
  }
}
```

### Get a specific prompt (with arguments)

```py
response_read = requests.post(
  url,
  headers=headers,
  json=get_body("prompts/get", {
    "name": "format",
    "arguments": {"doc_content": "Agentic AI is a new paradigm..."}
  }, id=2)
)
print("\nRead Prompt:", response_read.text)
```

* Calls `prompts/get` asking the server to render/fill the `"format"` prompt with the `doc_content` value. The server runs `format_document()` and returns the `messages` list. Example response:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "description": "Rewrites the contents of the document in Markdown format.",
    "messages": [
      { "role": "user", "content": { "type": "text", "text": "Your goal is to reformat... Agentic AI is a new paradigm..." } }
    ]
  }
}
```

* The client prints the raw JSON. Next step typically: parse `result.messages` and send them to an LLM API (OpenAI/Anthropic/etc.) as the conversation input.

---

## Why do prompts in MCP? (simple explanation)

* **Prompts are reusable, server-side templates.** You (server author) craft high-quality instructions once. Clients and users request them rather than writing ad-hoc prompts.
* **They standardize behavior.** Teams get consistent outputs (same instructions used across users).
* **They can be parameterized** (doc content, doc\_id, options), so they remain flexible.
* **They separate concerns:** server authors handle prompt engineering; clients only need to ask and run.

---

## What the client/server combination achieves

1. **Discovery**: client lists available prompt templates (`prompts/list`).
2. **Generation**: client requests a filled prompt (`prompts/get`) with arguments.
3. **Execution**: client takes returned `messages` and sends them to an LLM to get final output.
4. **Repeatability**: same prompt + same args → predictable LLM behavior.

Practical flow:
`client` → `prompts/get` → `server` builds `messages` → `client` -> `LLM API` (send messages) → `LLM returns content` → `client` can optionally call server `tools` (e.g., `edit_document`) to apply changes.

---

## Expected JSON shapes (quick cheat)

* `prompts/list` → `result.prompts` (array of metadata)
* `prompts/get` → `result.messages` (array of messages like `{ role: "user"|"assistant"|"system", content: { type: "text", text: "..." } }`)

---

## Edge cases, gotchas & security

* **Long `doc_content`** can exceed LLM token limits — consider truncation or chunking.
* **Prompt injection**: if `doc_content` contains malicious instructions, it could confuse the LLM. Sanitize or treat inserted data as content, not instructions (or wrap inside fenced tags as you do).
* **Validation**: Use `Field` and pydantic validation to enforce argument types and lengths.
* **Rate limiting**: prompts/get could be expensive if used heavily; consider caching rendered messages.
* **Serialization differences**: confirm the MCP SDK serializes `base.UserMessage` and `PromptMessage` into the same shape the client expects.
* **Trust boundary**: don’t accept untrusted raw files to be injected into system prompts without escaping.

---

## Practical improvements / suggestions

* **Client parsing**: instead of printing `response.text`, parse `response.json()` and extract `result.messages`. Example:

```py
data = response_read.json()
messages = data["result"]["messages"]
# send messages to LLM API
```

* **Send to LLM**: show sample pseudo-code:

```py
llm_api.send(messages)            # where messages are server-returned messages
```

* **Add metadata** to prompts (title, capabilities) in decorator so `prompts/list` returns richer info.
* **Cache rendered prompts** on client for repeat requests.
* **Add example prompt tests**: unit-test `format_document` with sample doc\_content to ensure consistent output.
* **Add argument validation** (max length) to prompt Field definitions.
* **Consider role separation**: return `system` message for formatting rules plus `user` message for content — gives LLM stronger instruction precedence.

---

## How to test locally (step-by-step)

1. Start server:

   ```bash
   uvicorn server: mcp_app --reload --port 8000
   ```

   (or `uv run uvicorn server:mcp_app --reload` depending on project)
2. Run `client.py`. Expect two prints:

   * `List Prompts:` JSON with prompt metadata
   * `Read Prompt:` JSON with `messages` (the filled prompt)
3. Take `messages` and send to an LLM (manually or via code) to see final formatted markdown or summary.

---

## One-minute memory trick (story)

* **Server** = prompt chef (writes recipes).
* **Client** = waiter (asks for a recipe with the ingredients you pass).
* **LLM** = cook (uses the recipe & ingredients to produce the dish).
* **Result** = consistent, high-quality dish every time.

---








<br><br><br>
# Another Form Of Version


## 🔎 Step-by-Step Explanation

### 1. **Server Side (server.py)**

The **MCP Server** is like a “prompt factory.”
It defines **two reusable prompts**:

* **`format` Prompt** → Takes a document’s content and rewrites it in **Markdown format** (adds headers, bullet points, etc.).
* **`summarize` Prompt** → Takes a document’s content and returns a **short, concise summary**.

👉 These prompts are defined using:

```python
@mcp.prompt(...)
```

That means they are reusable, structured instructions that can be requested anytime.

Finally, the server is turned into a **web app** (`mcp_app = mcp.streamable_http_app()`), so clients (like your `client.py`) can talk to it over HTTP.

---

## 2. **Client Side (client.py)**

The **MCP Client** is like a “prompt user.”
It communicates with the server via JSON-RPC calls over HTTP.

It does two things:

1. **List Available Prompts**

   ```python
   response_list = requests.post(url, json=get_body("prompts/list"))
   ```

   👉 Asks the server: *“What prompts do you have?”*
   The server replies with:

   * `format`
   * `summarize`

2. **Get a Specific Prompt**

   ```python
   response_read = requests.post(url, json=get_body(
      "prompts/get", {"name": "format", "arguments": {"doc_content": "..."}}
   ))
   ```

   👉 Asks the server: *“Please apply the `format` prompt on this text.”*
   The server replies with a **structured prompt message** ready to be sent to an AI model.

---

# 💡 Why Do We Need This?

Normally, if you ask an AI:

> “Make this text markdown.”

You might get inconsistent results.

But here:

* Prompts are **pre-engineered & tested** (by the server author).
* Users don’t have to be prompt-engineering experts.
* Every request follows the **same structure**, so results are **more reliable**.

---

# ✅ Advantages

1. **Consistency** → Same task, same structure every time.
2. **Reusability** → One prompt can be applied to many documents.
3. **Customization** → Prompts accept arguments (`doc_content` here).
4. **Separation of Concerns** →

   * Server = designs and stores prompts
   * Client = requests and applies them
5. **Scalability** → You can add more prompts (summarization, translation, code review, etc.) easily.

---

# 🌍 Real-World Impact

* In companies → Teams can **standardize workflows** (e.g., consistent summaries of reports).
* In AI apps → Reduces hallucinations and makes AI output **structured & predictable**.
* For developers → Saves time by **reusing high-quality prompts** instead of retyping them.

---

⚡ So in short:

* **Server.py** → Creates prompts.
* **Client.py** → Uses prompts.
* **Advantage** → Reliable, reusable, structured AI workflows.

---


![Prompt](propmt.png)