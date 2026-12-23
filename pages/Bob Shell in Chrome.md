id:: 6b2a10d9-fd27-4f51-adc5-c014bab89b88

- ## Preface
  - Asked Google:
    - > I'd like to let Bob Shell to operate sites in macOS Chrome browser with Playwright MCP Bridge.
- ## Bob Shell in Chrome with Playwright Extension
  - To connect Bob Shell on macOS to your active Chrome browser using the Playwright MCP Bridge, install the official Chrome extension and configure `@playwright/mcp` with the `--extension` flag. See [Playwright an github—Connecting to Chrome browser via extension](https://playwright.dev/mcp/configuration/browser-extension#connect-via-browser-extension).
  - ### Install the Playwright Extension in Chrome
    - (Note: Microsoft recently renamed "Playwright MCP Bridge" to Playwright Extension in the Chrome Web Store. See [Kane CLI at TestMu AI](https://www.testmuai.com/blog/playwright-mcp-bridge/).
    1. Open Google Chrome on your Mac and install the official Playwright Extension.
    2. Pin the extension icon to your Chrome toolbar so you can easily view connected clients and manage active tabs.
  - ### Configure `mcp.json` for Bob Shell
    - Add the Playwright MCP server to your global Bob Shell configuration at `~/.bob/settings/mcp.json` (or `.bob/mcp.json` in a specific project folder):
      - ```
        {
          "mcpServers": {
            "playwright": {
              "command": "npx",
              "args": ["-y", "@playwright/mcp@latest", "--extension"]
            }
          }
        }
        ```
    - Note: If you previously added `chrome-devtools` to `mcp.json`, remove or comment it out so Bob Shell doesn't confuse the two browser toolsets.)
  - ### Connect and Select Your Tabs
    1. Restart bob in your side-panel terminal so it loads the new MCP server.
    2. Run `/mcp` inside Bob Shell to verify `playwright` is listed and connected.
    3. Ask Bob Shell to perform a browser action—for example:"Take a snapshot of my open page and summarize the main points."
    4. Chrome will automatically open a Connect approval page. Select the specific tabs (or tab group) you want Bob Shell to control and click Allow.
  - ### Optional: Skip the Approval Prompt with an Extension Token
    - If you don't want Chrome to ask for permission every time you start a new Bob Shell session, you can bind them with a profile token:
      1. Click the Playwright Extension icon in Chrome's toolbar to open its status page.
      2. Copy the `PLAYWRIGHT_MCP_EXTENSION_TOKEN` string shown on that page.
      3. Add it to your `mcp.json` under an `env` block: See [Issue 1571](https://github.com/microsoft/playwright-mcp/issues/1571).
        - ```
          {
            "mcpServers": {
              "playwright": {
                "command": "npx",
                "args": ["-y", "@playwright/mcp@latest", "--extension"],
                "env": {
                  "PLAYWRIGHT_MCP_EXTENSION_TOKEN": "paste-your-token-here"
                }
              }
            }
          }
          ```
  - macOS & Multi-Profile Tips
    - Multiple Chrome Profiles: By default, the extension attaches to the last-used Chrome profile that has the extension installed. To target a specific profile, add `--profile-dir-name=Profile 1` (or `Default`) to the `args` array.
    - Tab Isolation: Unlike DevTools `--autoConnect`, Playwright Bridge only gives Bob Shell access to the tabs you explicitly select and any new tabs Bob opens in its tab group—keeping your other open tabs isolated. See [2](https://playwright.dev/docs/getting-started-mcp).