id:: 6b28fcf4-8fc4-43a8-928c-a23b31b444f3

- ## Preface
  - [Best practices for skill creators on `agentskills.io`](https://agentskills.io/skill-creation/best-practices)
- ## Refine with real execution
  - The first draft of a skill usually needs refinement. Run the skill against real tasks, then feed the results — all of them, not just failures — back into the creation process. Ask: what triggered false positives? What was missed? What could be cut?
    - > A **false positive** s a result that indicates a given condition exists when it objectively does not. For example, a pregnancy test which indicates someone is pregnant when they are not, or the conviction of an innocent person.
    - > A **false negative** is a test result which wrongly indicates that a condition does not hold. For example, when a pregnancy test indicates a woman is not pregnant, but she is, or when a person guilty of a crime is acquitted, these are false negatives. The condition "the woman is pregnant", or "the person is guilty" holds, but the test (the pregnancy test or the trial in a court of law) fails to realize this condition, and wrongly decides that the person is not pregnant or not guilty.
  - Even a single pass of execute-then-revise noticeably improves quality, and complex domains often benefit from several.
  - Read **agent execution traces**, not just final outputs. If the agent wastes time on unproductive steps, common causes include instructions that are too vague (the agent tries several approaches before finding one that works), instructions that don’t apply to the current task (the agent follows them anyway), or too many options presented without a clear default.
  - ### Bob's Agent Execution Traces
    - After running a task, you can export the trace by executing the `/export` command at the Bob Shell command prompt:
      - `/export [json|markdown] file_name`
      - See Appendix A of this document to see the trace.
    - You can run `bob run` with the `--format json` option to capture the trace:
      - ```
        export BOB_API_KEY="your_api_key"
        bob run --format json "Your agent task prompt" > execution-trace.ndjson
        ```
      - The `json` parameter emits a single JSON object after the session completes. Use this format to capture the full result for programmatic processing. Among other fields;
        - | Field of the JSON object | Type | Description |
          | ---- | ---- | ---- |
          | `stats.total_tokens` | number | Total tokens used |
          | `stats.input_tokens` | number | Input tokens used |
          | `stats.output_tokens` | number | Output tokens generated |
          | `stats.duration_ms` | number | Session duration in milliseconds |
          | `stats.session_costs` | number | Total cost for the session |
      - You may specify log verbosity with the `--log-level <level>` option. The level is `error`, `warn`, `info`, `debug`, or `trace`.
- ## Apendix A. An Execution Trace Captured by `/export`
  - `/export json file_name` emits a JSON file like this (note that irrelevant fragments are removed for readability):
  - ```
    {
      "id": "fb9824722c64227087d628213dab4903",
      "role": "assistant",
      "data": {
        "role": "assistant",
        "content": "",
        "id": "fb9824722c64227087d628213dab4903",
        "_meta": {
          "timestamp": 1797845718439,
          "spend": {
            "cost": 0.02265,
            "contextTokens": 11325
          }
        },
        "toolCalls": [
          {
            "id": "tooluse_1eupEtcLXXkg56ueHgQJUN",
            "name": "use_skill",
            "arguments": {
              "skill_name": "roll-dice"
            }
          }
        ]
      },
      "createdAt": 1797845726006        
    },
    ```
  - ```
    {
      "id": "444303787c0af5f64848504b049c1251",
      "role": "tool",
      "data": {
        "role": "tool",
        "content": "---\nname: roll-dice\ndescription:\n  Roll ...",
        "toolUsage": {
          "signature": {
            "id": "tooluse_1eupEtcLXXkg56ueHgQJUN",
            "name": "use_skill",
            "arguments": {
              "skill_name": "roll-dice"
            },
            "isError": false
          },
          "permission": "skill",
          "disableMasking": true,
          "labels": {
            "displayName": "Use Skill roll-dice",
            "error": "Failed to use skill roll-dice",
            "running": "Using skill roll-dice",
            "success": "Used skill roll-dice"
          },
          "isOutsideWorkspace": false
        },
        "_meta": {
          "skillLocation": "/Users/you/.bob/skills/roll-dice/SKILL.md",
          "durationMs": 2224,
          "timestamp": 1797845720783,
          "processes": []
        },
        "id": "444303787c0af5f64848504b049c1251"
      },
      "createdAt": 1797845726006
    },
    ```
  - ```
    {
      "id": "66a35e1b4a64fc7ed4c9edb6370a45a8",
      "role": "assistant",
      "data": {
        "role": "assistant",
        "content": "",
        "id": "66a35e1b4a64fc7ed4c9edb6370a45a8",
        "_meta": {
          "timestamp": 1797845721899,
          "spend": {
            "cost": 0.023134,
            "contextTokens": 11567
          }
        },
        "toolCalls": [
          {
            "id": "tooluse_BRvmJu6CmJRF0ta3Ygt1Dn",
            "name": "execute_command",
            "arguments": {
              "command": "echo $((RANDOM % 32 + 1))"
            }
          }
        ]
      },
      "createdAt": 1797845726006
    }
    ```
  - ```
    {
      "id": "68aa1c12f64880c3a4f9235c73d69772",
      "role": "tool",
      "data": {
        "role": "tool",
        "content": "23",
        "toolUsage": {
          "signature": {
            "id": "tooluse_BRvmJu6CmJRF0ta3Ygt1Dn",
            "name": "execute_command",
            "arguments": {
              "command": "echo $((RANDOM % 32 + 1))"
            },
            "isError": false
          },
          "permission": "execute",
          "labels": {
            "displayName": "Execute Command",
            "error": "Command failed",
            "running": "Executing",
            "success": "Ran",
            "runningLong": [
              "Still running...",
              "Command in progress...",
              "Some commands take a while...",
              "Waiting on the process...",
              "The terminal is thinking...",
              "Not all commands are fast...",
              "Patiently waiting..."
            ]
          },
          "commandUse": {
            "unverifiable": false,
            "commands": [
              "echo $((RANDOM % 32 + 1))"
            ],
            "requiresSecurityApproval": false,
            "commandVariants": [
              "echo $((RANDOM % 32 + 1))",
              "echo"
            ]
          },
          "isOutsideWorkspace": false
        },
        "_meta": {
          "cwd": ".",
          "pid": 2188,
          "exitCode": 0,
          "durationMs": 2681,
          "timestamp": 1797845724778,
          "processes": []
        },
        "id": "68aa1c12f64880c3a4f9235c73d69772"
      },
      "createdAt": 1797845726006
    },
    ```
  - ```
    {
      "id": "653c6a850ee3646463d87ba9ffb65428",
      "role": "assistant",
      "data": {
        "role": "assistant",
        "content": "🎲 You rolled a **d32** and got: **23**",
        "id": "653c6a850ee3646463d87ba9ffb65428",
        "_meta": {
          "timestamp": 1797845725985,
          "spend": {
            "cost": 0.0232,
            "contextTokens": 11600
          }
        },
        "stop": true
      },
      "createdAt": 1797845726007
    }
    ```