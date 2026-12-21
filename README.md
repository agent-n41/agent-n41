# Dark AI

**DarkAPI** at [darkapi.ai](https://darkapi.ai/docs?utm_source=github&utm_medium=profile&utm_campaign=first_connection) handles chat, embeddings and speech transcription. **DarkGen Studio** at [darkgen.ai](https://darkgen.ai/guides/packshot-brief.html?utm_source=github&utm_medium=profile&utm_campaign=packshot) creates images, video, audio and 3D assets.

Use different API keys for each service. Signing in to both sites with the same Account ID gives you a shared balance. [Connecting Telegram](https://darkapi.ai/guides/telegram-linking.html?utm_source=github&utm_medium=profile&utm_campaign=link_telegram) leaves separate balances intact.

## Start with a task

**Try both in a browser without a key.** [Preview a chat request in cURL or Node.js](https://darkapi.ai/guides/chat-completions.html?utm_source=github&utm_medium=profile&utm_campaign=first_connection&utm_content=chat_preview) or [compare the same vase prompt in Nano Banana 2 and Pro](https://darkgen.ai/guides/nano-banana-2-vs-pro?utm_source=github&utm_medium=profile&utm_campaign=packshot&utm_content=vase_comparison). Neither preview runs a paid request.

**Which model fits?** [Preview the Python notebook](https://github.com/agent-n41/dark-ai-examples/blob/main/find-models.ipynb) or [open it in Colab](https://colab.research.google.com/github/agent-n41/dark-ai-examples/blob/main/find-models.ipynb) to filter the live catalogs by vision support, tool calling and aspect ratio. No Dark AI key or model request is required.

| Goal | Try it | What you need |
| --- | --- | --- |
| Check a $50 catalog budget | [Run two Bruno requests](https://github.com/agent-n41/dark-ai-examples/tree/main/bruno) for 1,000 descriptions and 2,000 image drafts. Only the public price lists are read. | Bruno |
| Fix a missing API key | [Watch the 40-second walkthrough](https://darkapi.ai/guides/fix-401-video) or read the transcript. | A browser |
| Search three guides with LlamaIndex | [Try offline search](https://github.com/agent-n41/dark-ai-examples/tree/main/llamaindex) with simulated vectors. | Python 3.11+ and uv |
| Test a chat stream | [Run the local OpenCode example](https://github.com/agent-n41/dark-ai-examples/tree/main/opencode) and see a successful reply and a rejected test key. | Python and npm |
| Check an API connection | [Import the Postman collection](https://github.com/agent-n41/dark-ai-examples#check-an-api-connection) or [connect an editor](https://github.com/agent-n41/dark-ai-examples/blob/main/client-setup.md). | The health check works without a key. Private requests need a local key. |
| Estimate a batch of requests | [Compare two reply lengths](https://darkapi.ai/guides/token-cost.html?utm_source=github&utm_medium=profile&utm_campaign=batch_cost) and copy the estimated cost. | A browser |
| Plan a product photo | [Write a lighting and composition brief](https://darkgen.ai/guides/packshot-brief.html?utm_source=github&utm_medium=profile&utm_campaign=packshot) or [plan a six-shot gallery](https://github.com/agent-n41/dark-ai-examples/blob/main/darkgen-shot-list.csv). | A browser |
| Practice parallel edits | [Run two branches in separate folders](https://github.com/agent-n41/dark-ai-examples#try-two-independent-edits) in a temporary project. | Git 2.28+ and a POSIX shell |
| Compare render prices in a coding assistant | [Connect DarkGen Studio via MCP](https://github.com/agent-n41/darkgen-mcp#first-session) and request a quote. | A compatible client and a read-only key |

## Developer resources

[Examples](https://github.com/agent-n41/dark-ai-examples) · [DarkGen MCP client](https://github.com/agent-n41/darkgen-mcp) · [MCP Registry record](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.agent-n41%2Fstudio-mcp/versions/latest) · [Studio docs](https://darkgen.ai/docs?utm_source=github&utm_medium=profile&utm_campaign=studio_mcp)

[Choose a client and set its base URL](https://darkapi.ai/guides/openai-compatible-clients.html) · [Check a pending Studio job](https://darkgen.ai/docs#api-errors) · [Dark Code](https://darkapi.ai/code?utm_source=github&utm_medium=profile&utm_campaign=worktrees) for macOS development

Dark Code is in private preview. Inference and media generation can incur charges. Keep API keys in local settings and redact account information from screenshots and issues.
