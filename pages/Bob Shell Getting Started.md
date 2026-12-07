id:: 6ac78d6a-9fc6-49a2-a8e7-4b2d32e62d73

- ## Preface
  - Bob Shell brings IBM Bob's AI coding assistant directly to your command line, enabling you to build, debug, and understand code through natural language conversations — interactive or fully headless.
- ## Installing Bob Shell
  - From version 2.0.8, Bob Shell is delivered through the public registry as the [`@ibm/bob` package](https://www.npmjs.com/package/@ibm/bob).
  - Prerequits
    - Node.js 24+
      ```
      ~ % brew install node
      ~ % node --version
      v26.11.0
      ```
  - Install the `@ibm/bob` package globally from the public npm registry with your package manager of choice. `npm`, `yarn`, and `pnpm` are supported.
    - ```
      ~ % npm install -g npm@latest
      ~ % npm install --registry=https://registry.npmjs.org/ \
                      --allow-scripts=@officecli/officecli -g @ibm/bob
      ```
  - For Bob Shell version 2.0.8 or later (installed as `@ibm/bob`), run the uninstall command for your package manager:
    - ```
      ~ % npm uninstall -g bobshell
      ```
    - After uninstalling Bob Shell, you can optionally remove configuration files and data:
      - ```
        ~ % rm -rf ~/.bob
        ```
      - This permanently deletes your Bob Shell settings and any saved data.
  - To update Bob Shell installation:
    - ```
      ~ % npm install -g npm@latest
      ~ % npm update --registry=https://registry.npmjs.org/ \
                     --allow-scripts=@officecli/officecli -g @ibm/bob
      ```
  - Check to see if Bob Shell is latest and working:
    - ```
      ~ % bob --version
      2.1.0
      
      ~ % bob chat
      ```
- ## [Authentication](https://bob.ibm.com/docs/shell/getting-started/install-and-setup#authentication)
  - Bob Shell uses the same login entry point as all other Bob clients: `bob.ibm.com/login`. When you first run Bob Shell, or after your session expires, Bob opens your browser to this page.
    - Choose from 2 authentication methods, depending on your use case.
      | Method | Use case | Requirements |
      | ---- | ---- | ---- |
      | **SSO / IBMid** | Interactive sessions | Valid IBMid or corporate SSO account, browser access |
      | **API key** | Automation, CI/CD pipelines, non-interactive environments | API key from the Bob web portal, environment variable |
  - ### SSO / IBMid authentication (default)
    - When Bob Shell needs to authenticate, it opens `bob.ibm.com/login` in your browser. Enter your IBMid email address and click Continue to be routed to the right identity provider automatically.
      - If your organization has configured SSO, you are redirected to your company's login page.
      - Otherwise, you are redirected to IBMid.
    - After completing authentication in your browser, return to Bob Shell. Your session is established automatically.
    - Authentication tokens (OAuth) is stored in `~/.bob/settings/auth-secrets.json`:
      - ```
        {
          "bob.telemetry.sessionId": "nnnnnnn-nnnn-nnnn-nnnn-nnnnnnn",
          "bob.auth.tokens-https://api.<region>.bob.ibm.com":
          "{
            \"token\":\"<....secrets....>\",
            \"userId\":\"<your IBMid>\",
            \"expiresAt\":<nnnnnnnn>
          }"
        }
        ```
  - ### API key authentication
    - [Starting a non-interactive session](https://bob.ibm.com/docs/shell/getting-started/start-bobshell-non-interactive#starting-a-non-interactive-session) (`% bob run`) requires a valid API key set as the `BOB_API_KEY` environment variable. Interactive SSO or IBMid tokens from `bob chat` are not reused for non-interactive sessions. If `BOB_API_KEY` is not set, `bob run` exits with an authentication error.
    - API key authentication is ideal for automation, CI/CD pipelines, and non-interactive environments where browser-based authentication is not available.
      - Create an API key with **Scope** set to **Inference** in the Bob web portal.
      - After generating the key, download it or copy the key value.
      - Set the `BOB_API_KEY` environment variable with your API key value:
        - ```
          echo 'BOB_API_KEY="your-api-key-value"' >> ~/.zshrc
          ```
      - Run Bob Shell with your API key set:
        - ```
          bob run "your prompt"
          ```
    - **Requirement**: If your API key is of type general (rather than Inference), you must also pass `--team-id <team-id>` when running Bob Shell.
- ## IBM Bob API keys
  - [API keys](https://bob.ibm.com/docs/ide/account/api-keys#api-key-types) are scoped to both the user and the subscription instance. Individual users can create, list, and revoke their own API keys. Subscription instance admins can list and revoke API keys for all users in their instance.
  - You can create two kinds of API key:
    - | API key type | Scope and usage |
      |---|---|
      | General | Scoped to your subscription instance and usable across multiple services. For inference requests, you must also include the team ID header. |
      | Inference | Scoped to a specific subscription instance and team, and limited to inference requests only. No additional instance or team headers are required. |
  - Use API keys when you need to:
    - Authenticate Bob Shell in non-interactive sessions
    - Run Bob in CI/CD pipelines or scheduled automation
    - Avoid browser-based sign-in for scripted workflows
    - Authenticate inference requests with either a general or inference API key
  - Create an API key
    - Go to [IBM Bob site](https://bob.ibm.com/) and log in.
    - Choose a team if you have one you belong to.
    - Open your subscription instance:
      - ![2026-10-08-22-22-52](../assets/6ac797de-2c1d-4ef3-92db-b449641a7de9.png)
    - Navigate to the API key management section:
      - ![2026-10-08-22-26-15](../assets/6ac7997d-58f2-42cc-be0d-2a084c4a3b3d.png)
    - Create API key:
      - ![2026-10-09-15-31-47](../assets/6ac88a30-2183-4621-b019-779a9fc39e2c.png)
    - On creating an API Key:
      - ![2026-10-09-15-38-18](../assets/6ac88bd8-ca44-4285-968c-0775900f0c39.png)
  - ### Why the inference API key?
    - Prompt to Google Gemini
      - > IBM Bob what can you not do with inference api keys
      - Unlike a general API key, an inference API key cannot:
        - **Perform general account or administrative management**: You cannot use an inference key to manage, create, list, view details of, or revoke other API keys across users or subscription instances.
        - **Bypass team or instance scoping boundaries outside its designated scope**: It is locked down to inference requests on the specific subscription instance and team it was generated for.
        - **Require or accept extra team headers**: Unlike general API keys (which may require passing `--team-id <team-id>` when running Bob Shell), inference keys are pre-scoped, meaning they cannot be dynamically reassigned across multiple arbitrary teams without matching the key's explicit scope.
        - **Be viewed again after creation**: Just like other keys, once generated via IBM Bob Docs, the plain-text value cannot be retrieved or viewed a second time from the dashboard.
    - Prompt to Google Gemini
      - > IBM Bob why is inference api key necessary
      - In IBM Bob, an Inference API key is necessary to authenticate and authorize programmatic or automated requests sent to the AI model gateway without requiring an interactive, browser-based sign-in.
      - The primary reasons this specific key is required include:
        - **Non-Interactive Automation**: It allows you to run Bob Shell in non-interactive sessions, execute background scripts, or trigger AI features within CI/CD pipelines.
        - **Bypassing Browser Logins**: Scripted workflows cannot prompt a user to manually log into a web browser. The API key securely passes credentials via environment variables (`BOB_API_KEY`) or runtime arguments.
        - **Scoped Security Restrictions**: Unlike general-purpose API keys, an Inference API key is strictly limited to inference requests only. This limits your security exposure because even if the key is compromised, it cannot be used to modify account configurations or access administration panels.
        - **Streamlined Header Routing**: When you use a specialized Inference API key, it is already pre-scoped to your subscription instance and team. This means your code does not need to pass an explicit team ID header with every payload, simplifying your development setup compared to a general key.
    - Prompt to Google Gemini:
      - > IBM Bob the inference request vs other requests
      - The core distinction between an inference request and other types of requests (often categorized under general administrative or state-altering requests) comes down to scope, authorization, and network headers.
        - | Key Dimension | Inference Request | Other / General Requests |
          |---|---|---|
          | Primary Scope | Restricts actions strictly to model inferencing (e.g., text generation, code completions, chat responses). | Broadly handles workspace, administrative, or platform operations (e.g., listing keys, billing, managing configs). |
          | Context Boundaries | Scoped strictly to a specific subscription instance and team. | Requires explicit, broader tenant or global organization headers to modify high-level resources. |
          | Header Requirements | No additional instance or team headers are required at the payload level. | Typically demands explicit routing/instance headers to ensure cross-tenant separation. |
          | API Key Type | Can use either a general API key or a dedicated inference-only API key. | Requires a general / administrative API key; inference-restricted keys will be denied. |
          | Automation Profile | Optimized for headless, non-interactive sessions (like CI/CD pipelines or automated Bob Shell review scripts). | Designed for interactive browser-based sessions or workspace setups. |
      - Key Technical Differences
        - Security Isolation via Tailored API Keys
          - **Inference Request**: If a developer or a pipeline utilizes an inference-scoped key, the request can only query LLM endpoints via the model gateway. It cannot delete project data, read account billing details, or revoke other tokens.
          - **Other Requests**: Admin operations like listing active keys for all users in the instance or revoking tokens require an administrative key.
        - Stateless Execution vs. Stateful Workspace Adjustments
          - **Inference Requests** are designed to pass a payload (like prompt context, file @mentions, or diff files), receive token generation from the foundation model, and immediately delete the payload from the processing pod to ensure data security.
          - **Other Requests** modify system state, such as updating your workspace settings, toggling tool auto-approval rules, or storing permanent architectural markdown documentation inside your repository.
-