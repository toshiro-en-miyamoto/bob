id:: 6b1512aa-726d-4e94-91ed-118083f37026

- ## Preface
  - [IBM Bob Shell Slash commands](https://bob.ibm.com/docs/shell/features/slash-commands)
  - Slash commands provide several key benefits:
    - **Workflow automation**: Turn complex multi-step processes into single commands
    - **Team standardization**: Share commands across your team for consistent practices
    - **Context preservation**: Include project-specific context in every command
    - **Quick access**: Fuzzy search and autocomplete for instant command discovery
  - All available subcommands come from the following sources:
    - | Slash Command Type | Source | Purpose |
      | ---- | ---- | ---- |
      | Built-in commands | Bob Shell | Core Bob Shell functionality, such as `/mode`, `/compact`, and `/settings` |
      | Custom commands (project) | `<workspace>/.bob/commands` | Project-created workflow automation for specific tasks |
      | Custom commands (user) | `~/.bob/commands` | User-created workflow automation for specific tasks |
      | MCP prompts | Configured MCP servers | Prompts exposed by MCP servers |
- ## Using Slash Commands
  - Type `/` in Bob Shell to see a unified menu containing the following types of commands:
    1. **Unified menu**: Built-in commands, MCP prompts, and workflow commands such as `/create-pull-request` appear together:
      1. ```
        /mode                 Switch the active mode
        /compact              Compact the context window
        /create-pull-request  Create a pull request
        ```
    2. **Autocomplete**: Start typing to filter commands (e.g., `/sam` shows `sample-command-name`)
    3. **Fuzzy search**: Find commands even with partial matches
  - **About modes**
    - Use /mode to open the mode picker and switch between the built-in Agent, Plan, and Ask modes, or your custom modes. `/mode` does not take an argument, and modes do not appear as separate slash commands. Custom workflow commands cannot change the active mode.
  - Slash commands work identically across both Bob Shell and Bob IDE. This means:
    - Commands created in one environment can be used in the other.
    - The same command syntax and behavior applies in both environments.
    - Team-shared commands work consistently regardless of which interface team members use.
- ## Build-in Commands
  - Built-in slash commands (Bob Shell v2.0.9)
    - | Built-in command | Description |
      | ---- | ---- |
      | `/help` | Or `/`. Show all available slash commands. |
      | `/clear` | Or `/new`, `/task`. Start a new task. |
      | `/compact` | Or `/compress`. Intelligently compact the context window to free up space. |
      | `/copy` | Copy an item from conversation history to the clipboard. |
      | `/export` | Export the current task to a file in JSON or Markdown format. |
      | `/editor` | Open the current prompt in your preferred terminal editor. The editor is resolved from `$VISUAL`, `$EDITOR`, or `vi`. When you save and close the editor, the text is loaded back into the prompt. |
      | `/hooks` | Open the hooks management dialog. The dialog lists all configured global and workspace hooks with their event type, matcher, scope, status, and command. Toggle individual hooks on or off. |
      | `/mode` | Switch the active mode (opens a picker). |
      | `/permissions` | Or `/trust`. View and change this folder's trust level. |
      | `/resume` | Or `/history`. Browse and resume a previous conversation. |
      | `/settings` | View and edit Bob Shell settings. |
      | `/mcp` | Manage configured MCP servers. |
      | `/manage-secrets` | Manage secrets used in MCP server configurations. |
      | `/processes` | View all running shell processes across tasks. |
      | `/skills` | Insert a skill reference into the prompt. |
      | `/init` | Initialize Bob in the current workspace. |
      | `/status` | Or `/info`. View session status, usage, and version information. |
      | `/team` | Select a team. Shown only when you have more than one team profile. |
      | `/vim` | Toggle vim key-binding mode on or off. |
      | `/terminal-setup` | Configure your terminal for multiline input (Option+Enter). macOS only. |
      | `/logs` | Open the latest log file with the system viewer. |
      | `/docs` | Open Bob Shell documentation in your browser. |
      | `/bug` | Submit a bug report. |
      | `/exit` | Or `/quit`, `/close`. Exit the CLI. |
  - `/manage-secrets` command allows you store sensitive values (such as API keys) and reference them in MCP server configurations without hardcoding them.
    - | Subcommand | Usage | Description |
      | ---- | ---- | ---- |
      | `set` | `/manage-secrets set KEY VALUE` | Store a secret value |
      | `list` | `/manage-secrets list` | List all stored secret keys |
      | `rm` | `/manage-secrets rm KEY` | Remove a stored secret |
    - > **Remark**: Bob API keys your create for Bob Shell should be specified by the `BOB_API_KEY` environment variable, rather than stored as a managed-secret.