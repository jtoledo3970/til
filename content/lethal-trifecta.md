---
title: "The Lethal Trifecta: Three Capabilities That Make AI Agents Dangerous"
date: 2026-06-18
tags: [ai-security, agents, prompt-injection, cybersecurity, llm]
---

Today I learned about the **lethal trifecta**—a term coined by Simon Willison for the three capabilities that make an AI agent seriously vulnerable to prompt injection attacks when combined in the same workflow:

1. **Access to private data** — emails, local files, internal docs, credentials, or private repositories.
2. **Exposure to untrusted content** — web pages, incoming emails, GitHub issues, or third-party documents where an attacker can hide instructions.
3. **The ability to communicate externally** — sending emails or messages, calling external APIs, or fetching URLs that can carry stolen data out.

Because LLMs process system instructions and untrusted data in the same context window, they still can't reliably tell them apart. If an agent holds all three capabilities at once, a hidden instruction buried inside an external web page or email can trick the model into reading your private data and exfiltrating it out through the external channel.

The key defense isn't hoping a clever system prompt blocks every injection—it's breaking at least one leg of the trifecta. Keep untrusted inputs isolated from sensitive data, or cut off (and gate behind explicit human approval) any path that lets the agent send data outside.

**Reference:**
* [The lethal trifecta for AI agents (Simon Willison)](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
