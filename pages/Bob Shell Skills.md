id:: 6b150ea3-6808-4890-8bcc-5e7088137afd

- ## Preface
  - [IBM Bob Shell Skills](https://bob.ibm.com/docs/shell/features/skills)
  - Skills are reusable instruction sets that teach Bob new workflows and specialized tasks. They are recipes that Bob follows to complete specific types of work in a consistent, repeatable manner.
- ## Creating a Skill
  - Create a folder inside `.bob/skills/` in your project root, or use `~/.bob/skills/` for global skills.
    - If both `<project>/.bob/skills` and `~/.bob/skills/` contain a skill with the same name, the project-level skill takes precedence.
    - Add a `SKILL.md` file inside that folder. The following diagram shows how project-level skills can be deployed:
      - ```
        <project>/
        └── .bob/
            └── skills/
                ├── <skill-name>/
                │   └── SKILL.md
                └── <skill-name>/
                    ├── SKILL.md
                    ├── checklist.md
                    ├── security-guide.md
                    └── scripts/
                        ├── analyze.sh
                        └── report-generator.py
        ```
    - Use the list picker `$` in the Bob Shell prompt to list skills:
      - ```
        Skills:
          NAME               DESCRIPTION                                LOCATION
        ❯ $roll-dice         Roll dice using a random number generato…  global
          $create-skill      Guide for creating a new Bob skill (SKIL…  built-in
          $create-mode       Guide for creating a new custom Bob mode…  built-in
          $configure-hooks   Add, update, remove, or troubleshoot Bob…  built-in
          $configure-mcp     Add a new MCP server or diagnose an exis…  built-in
          $build-mcp-server  Guide for building a custom MCP server f…  built-in
          $office-insights   Use when the user wants to read, edit, c…  built-in
          $init              Analyze codebase and create concise AGEN…  built-in
        ```
  - Approving skills
    - By default, Bob asks for your permission before activating a skill. This gives you control over when specialized workflows are applied.
    - To skip the approval prompt, add `"skill"` to `approval.allowed_permissions` in your `~/.bob/settings/settings.json`:
      - > "approval": {
        >     "allowed_permissions": ["skill"]
        > }
- ## `SKILL.md` format
  - The `SKILL.md` file uses YAML front matter followed by the skill instructions:
    - ```
      ---
      name: api-documentation
      description: Generate API documentation following OpenAPI standards
      ---
      
      Generate API documentation that includes:
      - Endpoint descriptions
      - Request/response schemas
      - Authentication requirements
      - Example requests and responses
      
      Follow the style guide in `api-style-guide.md`.
      Use the template in `api-template.md`.
      ```
  - Required fields:
    - `name`: The skill's name. Match it to the skill's folder name—Bob uses the folder name to identify and reference the skill. Folder names must be lowercase kebab-case (letters, numbers, and single hyphens), up to 64 characters; Bob skips folders with invalid names.
    - `description`: A clear summary that helps Bob decide when to activate this skill. If you omit it, Bob uses the first line of the instructions instead.
  - Instruction section:
    - Everything below the `---` delimiter becomes the instructions Bob receives when the skill is activated.