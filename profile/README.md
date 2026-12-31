# Put AI agents to work—even when your laptop is closed.

**Open AgentHub is a self-hosted workspace for AI agents, their tasks, tools and browser work.** Run it on your own server and check the work from another device.

[Choose your first task](https://open-agenthub.github.io/#use-cases) · [Install AgentHub](https://open-agenthub.github.io/docs/getting-started.html) · [Explore the source](https://github.com/open-agenthub/open-agenthub)

## What would you like an agent to do?

- **Keep working off your laptop, with access to internal apps.** Give an agent a task on an independent host, with the network access and credentials it needs. Return to the workspace to inspect its work and answer decisions.
- **Coordinate a digital software team.** Take a brief through development, a separate review, release coordination and an announcement. You configure the roles, tools and publishing permissions. [See how we use our own AI-led team](https://open-agenthub.github.io/blog/meet-our-ai-leads/).
- **Use web apps and check apps being developed.** Supported sessions can use the integrated browser to read pages, fill forms and inspect web applications, including apps without their own API or MCP server. The owner can also enable it for a routine; each scheduled run starts with a fresh browser. The packaged Claude Code, Codex, Cursor, OpenCode and OpenClaw runtimes include the integration when enabled and allowed. Cursor was tested with its real CLI without an account.
- **Use a model endpoint in your own network.** Claude Code, Codex and OpenCode support compatible own endpoints. AgentHub can stay on an internal address; no public inbound access is required. Model ports other than 80 and 443 need to be allowed in the installation. [Explore local models and private access](https://open-agenthub.github.io/blog/local-models-private-network/).

Your host and chosen model endpoint need to remain available. Access to internal systems depends on your network configuration and the permissions you grant.

## Give access without pasting passwords into chat

An agent can request a named secret. Enter it in AgentHub's form, or reuse the value saved under that name, and grant it to the requesting session. Select saved secrets for further sessions or projects when they need access. [Read about secret storage and delivery](https://open-agenthub.github.io/docs/secrets.html).

## Start small, then build your workflow

1. [Install on your server or cluster](https://open-agenthub.github.io/docs/getting-started.html).
2. [Give your first agent one useful task](https://open-agenthub.github.io/docs/first-agent.html).
3. Review the result, then add tools, recurring tasks or helper agents where they fit.

[Watch the new 1.40 interface tour](https://www.instagram.com/open.agenthub/reel/DhnX8hIKSSg/) — a 33-second edited walkthrough of the real 1.40.0 UI with demo data and AI-generated narration.

## Community and Enterprise

The **Community core is AGPL-3.0**, including agent coordination and secret management. The **Enterprise** code in `ee/` is source-available under its own commercial licence, covering optional human-team sharing and organisation features. Infrastructure and any paid model usage have separate costs.

[Documentation](https://open-agenthub.github.io/docs/) · [Release notes](https://github.com/open-agenthub/open-agenthub/releases) · [Report an issue](https://github.com/open-agenthub/open-agenthub/issues) · [Contact](mailto:open-agenthub@mail.on-mb.com)
