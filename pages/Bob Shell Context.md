id:: 6b1bc688-90d0-48ed-9527-21ab03feccaf

- ## Preface
  - [Bob Shell Context Window Management](https://bob.ibm.com/docs/shell/core-concepts/context-window-management)
  - Each session in Bob Shell has a context window — the token budget for that conversation. The limit is 270,000 tokens. Everything Bob loads counts against it.
- ## What fills the window
  - |   | Context Category |   | What it includes |   |
    |   | System prompt |   | Bob's core instructions for the session |   |
    |   | Tool definitions |   | Built-in tool schemas and connected MCP tool definitions |   |
    |   | MCP Tools |   | Instructions and descriptions for tools provided by connected MCP servers |   |
    |   | Rules |   | Custom instructions from project and mode rule files (for example, `AGENTS.md` or `.bob/rules-*`) |   |
    |   | Skills |   | Instructions from skills Bob loaded for the conversation |   |
    |   | Messages |   | Your prompts, Bob's replies, and tool activity in the conversation. This is the *transcript* counted as tokens. |   |
  - Command output and tool results count toward Messages. File contents do not get a separate line.
  - The token report includes two summary fields:
    - Reserved for model response: Tokens held back for Bob's next reply (typically 20,000).
    - Available space: Remaining free tokens.
  - Baseline overhead
    - Fixed categories use context before you begin working with Bob. Even a simple "Quickly say hi back." totals about 8,500 tokens. Most of that is **Tool definitions** (5,100), **System prompt** (1,500), **Rules** (830), and **Skills** (454). Only 590 is in **Messages**.
    - Bob re-sends the full overhead stack on every prompt. More MCP servers or loaded skills increase **MCP Tools**, **Tool definitions**, and **Skills** before you type.
- ## Monitoring Your Token Usage
  - Bob Shell reports token usage at the end of each exchange. The following table shows what influences each category:
    - |   | Context Category |   | What makes it grow |   |
      |   | System prompt |   | Loaded when the session starts. Stays flat during normal work. |   |
      |   | Tool definitions |   | Built-in tool schemas. Set when the session starts. Stays flat during normal work. |   |
      |   | MCP Tools |   | Connected MCP servers and enabled tools. Grows when you add servers or tools, not when you send prompts. |   |
      |   | Rules |   | Project and mode rule files (for example, `AGENTS.md`). Set when the session opens. |   |
      |   | Skills |   | Skills Bob loads for the session. Can increase if Bob activates a skill mid-conversation. |   |
      |   | Messages |   | Your prompts, Bob's replies, file reads, tool output, and command output. Grows with every turn and with repo exploration. |   |
    - In a short exchange, fixed categories often use most of the total. When you ask Bob to read files or run tools, **Messages** usually becomes the largest category.
    - **Available space** shrinks as any category grows. **Reserved for model response** is set aside for Bob's next reply. It is not part of the used total above it.