id:: 6b1510da-16d1-4414-934e-755b3d60ece0

- [Configuring Bob Shell](https://bob.ibm.com/docs/shell/configuration/configuring)
  - Bob Shell stores settings in two locations:
    - | Scope | File |
      | ---- | ---- |
      | User (all workspaces) | `~/.bob/settings/settings.json` |
      | Project (current workspace) | `<workspace>/.bob/settings/settings.json` |
    - CLI flags always override file values for the current session.
    - You can also change settings interactively with the `/settings` slash command inside `bob chat`.
  - Settings (Bob Shell 2.0.6)
    - | Bob Shell Settings Schema | Settings | Default | Description |
      | ---- | ---- | ---- | ---- |
      | `session.maxTurns` | Max Turns | 100 | Maximum agentic turns per session (0 = unlimited). |
      | `enableFileMentions` | Enable File Mentions | false | Allow @file and @folder mentions to include file content in prompts. |
      | `session.mcp` | Enable MCP Tools for new tasks | true | When disabled, new tasks will not include configured MCP server tools. Existing tasks keep their current tool set. |
      | `session.subagents` | Enable Subagents | true | Allow spawning subagents during a session. |
      | `experiments.webFetch` | Enable Web Fetch | false | When enabled, new tasks can fetch and read content from public HTTP and HTTPS URLs. |
      | `approval.outsideWorkspaceAllowed` | Allow outside workspace tool requests | false | When enabled, read and write file tools can request access to files outside your workspace directory - you will still be asked to approve each request unless auto-approved per tool group. |
      |  `security.folderTrust.enabled` | Folder Trust | true | Prompt to configure trust level before starting Bob Shell in an unfamiliar folder. Requires restart to take effect. |
      | `logging.logLevel` | Log Level | "info" | Verbosity of log output. |
      | `tasks.retentionDays` | Task Retention (days) | 30 | How long tasks are kept. Set to 0 to disable cleanup. |
      | `locale` | Language | auto (system) | Display language, such as "en". |
      | `telemetry.enabled` | Enable Telemetry | true | Telemetry is required for Bobalytics collection to function. Disabling this will prevent usage data from being sent. |
      | `bobShell.autoUpdate` | Enable auto-updates | true | Enable automatic updates of Bob Shell. |
      | `bobShell.vimMode` | Vim Mode | false | Enable vim key-bindings in the input prompt. |
  - My favorite settings
    - `enableFileMentions`: `true`
    - `locale`: `en`