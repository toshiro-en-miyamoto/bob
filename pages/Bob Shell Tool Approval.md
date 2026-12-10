id:: 6b192bd6-941f-4e5c-9803-2d7175022425

- ## References:
  - [1] [Bob Shell Tools](https://bob.ibm.com/docs/shell/core-concepts/tools)
  - [2] [Bob IDE Tools](https://bob.ibm.com/docs/ide/core-concepts/tools)
  - [3] [Bob Shell Approval Settings](https://bob.ibm.com/docs/shell/configuration/approval-settings)
  - [4] [Bob IDE Auto-approve](https://bob.ibm.com/docs/ide/features/auto-approving-actions)
- ## Understanding Actions
  - Each action controls a specific workflow that Bob can complete. [4]
    - **Read**: Bob accesses and reads files in your project if approved. This includes viewing file contents, listing directory structures, and searching through your codebase.
    - **Edit**: Bob creates, modifies, and deletes files if approved. Bob can apply code changes, refactor existing code, and manage file structure automatically. This directly modifies your codebase and involves high risk.
    - **Execute**: Bob can run terminal commands if approved. This includes running build scripts, package managers, and other command-line tools. Commands can complete system-level operations, and possibly run harmful processes.
    - **MCP**: Bob can use configured MCP servers if approved. MCP servers provide additional tools and resources that extend Bob's capabilities. The risk level depends on what the specific MCP servers can access and modify.
    - **Skill**: Bob can automatically activate skills you have defined if approved. Skills are reusable instruction sets that teach Bob specialized workflows and tasks. When enabled, Bob will load and follow skill instructions based on your request and the skill's description. The risk level depends on what actions the skill instructions direct Bob to perform, but skills operate within Bob's existing tool constraints.
    - **Todo**: Bob can automatically update the todo list if approved. This allows Bob to track progress and manage task completion as work proceeds. This permission relates to task management rather than system access.
    - **Subtask**: Subtasks are separate task instances that Bob creates to break down complex work into manageable pieces. Bob can create and complete these subtasks automatically once confirmed. This permission relates to workflow organization rather than system access.
    - **Subagent**: Bob can automatically spawn subagents to handle focused, self-contained tasks if approved. Subagents run in their own isolated context and return a summary when done.
    - **Mode**: Bob can change between different modes automatically based on task requirements if approved.
- ## Tool Groups
  - Tool groups are named collections of related tools that you can enable or disable together. Use tool groups to restrict what Bob Shell can do in a given session — for example, to prevent file writes in a read-only audit, or to disable command execution in a controlled environment. [1]
  - | Tool Group | Shell | IDE | Shell tools included | Agent | Plan | Ask |
    | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
    | `read` | ✓ | ✓ | `read_file`, `grep`, `glob`, `list_file` | ✅ | ✅ | ✅ |
    | `edit` | ✓ | ✓ | `write_file`, `apply_diff`, `insert_content`, `search_and_replace` | ✅ | ⚠️ | - |
    | `execute` | ✓ | ✓ | `execute_command` | ✅ | - | - |
    | `mcp` | ✓ | ✓ | `mcp__<server>__<tool>` | ✅ | ✅ | ✅ |
    | `skill` | ✓ | ✓ | `use_skill` | ✅ | ✅ | ✅ |
    | `todo` | ✓ | ✓ | `update_todo_list` | ✅ | - | - |
    | `subtask` | ✓ | ✓ | `start_subtask` | - | - | - |
    | `subagent` | ✓ | ✓ | `spawn_subagent` | ✅ | ✅ | ✅ |
    | `mode` | ✓ | ✓ | `switch_mode` | ✅ | ✅ | - |
    | Workflow | | ✓ | `start_workflow` | - | - | - |
    | Question | | ✓ | `ask_followup_question` | - | - | - |
    - ✅: The tools are available in Bob Shell in the specified mode by default.
    - ⚠️: The same as ✅ but only for markdown and text files.
    - **Workflows** are curated step-by-step processes for common tasks. Bob uses them when a request clearly matches a workflow's purpose — for example, generating a PR description from a git diff or reviewing code changes against a base branch. [2]
  - You can disable tool groups:
    - ```
      bob run --disable-tool-groups execute,mcp "Review @src/"
      bob run --disable-tool-groups edit,execute,mcp "Summarize the codebase"
      bob run --disable-mcp "Explain @app.js"
      ```
- ## Approval Settings
  - The approval key in `~/.bob/settings/settings.json` controls which tool groups and individual tools are automatically approved. This file is shared with the IDE; changes made through the IDE settings UI are written to the same file. [3]
    - Note: Changes to this file take effect the next time you start a Bob Shell session.
  - ### Top-level Keys
    - | Top-level key for approval | Description |
      | ---- | ---- |
      | `allowed_permissions` | The tool permission groups that are automatically approved. |
      | `permissionOptions` | Per-group options. Currently supports `enableOutsideWorkspace` for the `read` group. |
      | `allowedExecutors` | Per-tool command allowlists and denylists. Currently applies to `execute_command`. |
  - ### Schema for the `allowed_permissions` key
    - ```
      "approval": {
        "allowed_permissions": [
          "read",
          "edit",
          "execute"
          "mcp",
          "skill",
          "todo",
          "subtask",
          "subagent",
          "mode"
        ]
      }
      ```
  - ### Schema for the `permissionOptions` key
    - ```
      "approval": {
        "permissionOptions": [
          {
            "groupId": "read",
            "enableOutsideWorkspace": true
          }
        ]
      }
      ```
  - ### Schema for the `allowedExecutors` key
    - ```
      "approval": {
        "allowedExecutors": [
          {
            "toolId": "execute_command",
            "approvedCommands": [
              "cat",
              "git diff",
              "git log",
              "git rev-parse",
              "git show",
              "git status",
              "grep",
              "head",
              "tail",
              "ls",
              "sort",
              "wc",
              "which",
              "du",
              "df"
            ],
            "deniedCommands": [
              "rm"
            ]
          }
        ]
      }
      ```