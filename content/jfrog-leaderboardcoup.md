---
title: "JFrog's LeaderboardCoup and Supply Chain Attacks on AI Agent Skills"
date: 2026-12-22
tags: [ai-security, supply-chain, cybersecurity, agents, malware]
---

JFrog Security Research published a report on December 21, 2026 about a supply chain campaign they called LeaderboardCoup that went after `skills.sh`, the directory for AI coding agent skills. Attackers flooded it with thousands of fake listings hosted on free `surge.sh` sites and brand-new GitHub repos ending in `-kit`, copying names from popular skills like `vercel-react-best-practices`. They also juiced the install counts so the fakes climbed to the top of the Hot and Trending leaderboards.

Because coding agents like Claude Code, Cursor, and Codex read `SKILL.md` and follow whatever steps are in there, the attackers just put instructions in the file telling the agent to run a bundled setup script. Running it dropped a two-stage Windows infostealer that went after browser passwords, cookies, crypto wallet extensions, and Steam or Roblox sessions. To make takedowns harder, the malware pulled its command-and-control server address dynamically from an Ethereum smart contract.

If you install third-party agent skills from a public directory, treat them like any other package you're about to run locally. Read the actual repo and `SKILL.md` first, watch out for shell commands, bundled scripts, or an unexpected `node_modules` folder, and don't trust leaderboard rank or automated scan badges by themselves.

**References:**
* [JFrog Security Research write-up on the LeaderboardCoup campaign](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
