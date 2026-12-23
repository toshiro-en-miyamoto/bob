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
    1. **Unified menu**: Built-in commands such as `/compact`, MCP prompts, and workflow commands such as `/create-pull-request` appear together.
    2. **Autocomplete**: Start typing to filter commands (e.g., `/sam` shows `sample-command-name`)
    3. **Fuzzy search**: Find commands even with partial matches
  - About modes:
    - Use `/mode` to open the mode picker and switch between the built-in Agent, Plan, and Ask modes, or your custom modes. `/mode` does not take an argument, and modes do not appear as separate slash commands. Custom workflow commands cannot change the active mode.
    - Since 2.1.0, you can use Shift+Tab to cycle through modes.
  - Slash commands work identically across both Bob Shell and Bob IDE. This means:
    - Commands created in one environment can be used in the other.
    - The same command syntax and behavior applies in both environments.
    - Team-shared commands work consistently regardless of which interface team members use.
- ## Build-in Commands
  - Built-in slash commands (Bob Shell v2.2.0)
    - | Built-in slash command | Description |
      | ---- | ---- |
      | `/help` | Show all available commands |
      | `/hooks` | Manage configured hooks |
      | `/init` | Analyze codebase and create concise AGENTS.md files for AI assistants |
      | `/clear` | Start a new task |
      | `/copy` | Copy an item from conversation history to the clipboard |
      | `/compact` | Compact conversation context |
      | `/undo` | Undo your last prompt and the file changes made since |
      | `/rollback` | Roll back the conversation to an earlier prompt |
      | `/exit` | Exit the CLI |
      | `/export` | Export the current task to a file in JSON or Markdown format |
      | `/resume` | Browse and resume previous conversations |
      | `/team` | Select team |
      | `/manage-secrets` | Manage secrets for MCP configurations |
      | `/processes` | View all running Shell processes across tasks |
      | `/mcp` | Manage configured MCP servers |
      | `/mode` | Switch the active mode |
      | `/editor` | Set external editor preference |
      | `/vim` | Toggle vim key-binding mode on/off |
      | `/skills` | Insert a skill reference into the prompt |
      | `/status` | View Bob Shell task status, along with usage and version information |
      | `/login` | Login to your Bob account using browser or API key |
      | `/docs` | Open Bob Shell documentation in your browser |
      | `/logs` | Open the latest log file with system viewer |
      | `/bug` | Submit a bug report |
      | `/settings` | View and edit Bob Shell settings |
      | `/permissions` | View and change this folder's trust level |
      | `/sandbox` | Manage sandbox network allowlist and domain settings |
      | `/terminal-setup` | Configure your terminal for multiline input (Option+Enter) |
      | `/logout` | Logout from your Bob account |
      | `/review` | Review your branch and uncommitted changes against the remote |
  - `/manage-secrets` command allows you store sensitive values (such as API keys) and reference them in MCP server configurations without hardcoding them.
    - | Subcommand | Usage | Description |
      | ---- | ---- | ---- |
      | `set` | `/manage-secrets set KEY VALUE` | Store a secret value |
      | `list` | `/manage-secrets list` | List all stored secret keys |
      | `rm` | `/manage-secrets rm KEY` | Remove a stored secret |
    - > **Remark**: Bob API keys your create for Bob Shell should be specified by the `BOB_API_KEY` environment variable, rather than stored as a managed-secret.