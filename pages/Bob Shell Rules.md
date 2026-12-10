id:: 6b1a48db-26e5-407e-8c49-7f05feef2d89

- ## Preface
  - [Custom rules](https://bob.ibm.com/docs/shell/configuration/bobshell-custom-rules) influence how Bob Shell responds to your requests in the terminal environment, aligning output with your specific preferences and project requirements. You can control coding style, documentation approach, and decision-making processes.
  - Bob Shell supports two rule scopes that determine where your rules apply:
    - **Global rules**: Apply automatically across all your projects
    - **Workspace rules**: Apply only within your current project
  - Bob Shell combines rules from multiple sources in this order:
    - Global rules (`~/.bob/rules/`)
    - Workspace rules (`<project>/.bob/rules/`)
- ## Bob Shell Rules
  - ### Global Rules
    - Use global rules for personal or organization-wide standards.
    - ```
      ~/.bob/
      └── rules/              # Global rules
          └── coding-style.md
      ```
  - ### Workspace Rules
    - Use workspace rules for project-specific requirements.
    - Workspace rules can override global rules.
    - ```
      <proejct>/
      ├── AGENTS.md           # Workspace rule for every mode
      └── .bob/
          ├── rules/              # General rules
          │   └── coding-style.md
          └── rules-agent/        # Agent mode rules
              └── typescript.md
      ```
    - Bob Shell loads `AGENTS.md` file as workspace rules for every mode.
    - Workspace rules can override global rules.
  - ### Rule Priority
    - Bob Shell combines rule from multiple sources in this order:
      1. global rules (`~/.bob/rules`)
      2. workspace rules
        1. mode-specific rules (`<project>/.bob/skills/rules-<mode-slug>/*.md`)
        2. `<project>/AGENTS.md`
        3. general workspace rules (`<project>/.bob/skills/rules/*.md`)
    - File behvior
      - **Recursive reading**: Bob Shell reads all files in rules directories, including subdirectories
      - **Alphabetical order**: Files process in alphabetical order by filename
      - **Automatic filtering**: Excludes cache files (`.DS_Store`, `*.bak`, `*.cache`, `*.log`, `*.tmp`, `Thumbs.db`)
      - **Symbolic links**: Supported with maximum depth of 5
      - **Empty files**: Silently skipped
- ## `AGENTS.md` in Bob Shell
  - [Start a project in Bob Shell](https://bob.ibm.com/docs/shell/tutorials/start-a-project)
  -