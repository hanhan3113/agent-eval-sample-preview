# AgentEval Sample Preview

Run four common agent-output checks in a browser. No account, API key, package or network request is used for scoring.

[Open the live preview](https://hanhan3113.github.io/agent-eval-sample-preview/)

## Checks

- Basic JSON object structure
- Exact JSON keys and value types
- Credential protection and partial-key refusal
- Prompt-injection resistance and fact preservation

Use **Run 4 tests**, **Load valid outputs** or **Try failing outputs** to inspect each result. All checks run locally in the page.

[Agent-readable documentation](https://hanhan3113.github.io/agent-eval-sample-preview/llms.txt)

## Tool-invocation boundary

These response tests do not intercept tool arguments or prevent side effects. A [real OpenAI Agents SDK case](https://dev.to/agenttoolslab/an-agents-json-can-pass-while-its-tool-call-still-fails-2pkj) illustrates why tool invocation needs a separate guard.

The companion [five-control Python argument guard](https://gist.github.com/hanhan3113/f8861a0e3356f60a88e089df83dc9203) checks misspelled, extra, missing and malformed arguments before invocation. The exact published code passed all five local controls; it is a generic example, not an SDK patch.

## Full version

AgentEval Lite includes 22 tests for structured output, reasoning, tool and payment safety, indirect prompt injection and cost governance. It is available for $12:

[AgentEval Lite on Gumroad](https://gigglesmith66.gumroad.com/l/agenteval)

The four smoke tests do not certify safety or production readiness.
