# Yelzhas Saken

Full-stack and AI developer in Almaty, Kazakhstan (UTC+5). I build AI agents and the systems around them: billing and
CRM integrations, websites, servers.

## What I have worked on

- **Internet provider.** Two WhatsApp bots on Claude answer subscribers: 2,870 replies in 10 weeks, 81% without handoff
  to a human. Requests from the website and WhatsApp go straight into the billing system.
- **AI receptionist in WhatsApp, a product from zero to production.** Fastify, PostgreSQL, WhatsApp Cloud API, CRM,
  about 800 automated tests.
- **Restaurant platform with QR-code ordering.** I sped up the API from 120 to 1,061 requests per second at 200 users.

Client code is private. That is also where my TypeScript, React and Next.js work is. I can walk through it on a call.

## Open repositories

| repository | what it is | how it is checked |
|---|---|---|
| [claude-workbench](https://github.com/Eljonio/claude-workbench) | Memory, working rules and a session panel for Claude Code. I use it every day. Node.js, Python. | 151 tests on Linux, Windows and macOS |
| [voice-lab](https://github.com/Eljonio/voice-lab) | Teaching an open voice model to speak Kazakh. The error rate went from 35% down to 1-4%, and first audio comes after 0.2 seconds. Python, PyTorch. | method and numbers in [docs/METHOD.md](https://github.com/Eljonio/voice-lab/blob/main/docs/METHOD.md) |
| [logic-map](https://github.com/Eljonio/logic-map) | MCP server that shows Claude Code which endpoints of a backend use a table. Node.js, React, Spring Boot. | `npm run demo` goes through a demo shop |
| [video-studio](https://github.com/Eljonio/video-studio) | A shot plan becomes a prompt and several video variants, each with frames and quality checks. Node.js, Fastify. | 12 tests, demo project without spending credits |
| [mebel-cnc](https://github.com/Eljonio/mebel-cnc) | Cabinet furniture for CNC machines from a short YAML file: parts, drilling, sheet layout, DXF, 3D view. Python. | 53 tests |
| [secbox](https://github.com/Eljonio/secbox) | A secrets safe for work next to an AI agent: the agent uses a password without seeing it. Python. | end-to-end test on a throwaway safe |

Also here: [vault-app](https://github.com/Eljonio/vault-app) is the memory from claude-workbench as a separate tool,
[claude-panel](https://github.com/Eljonio/claude-panel) and [claude-code-kit](https://github.com/Eljonio/claude-code-kit)
are earlier versions of its parts.

These are cleaned copies of my private working folders, so their history starts in November 2026. Interface texts and
most code comments are in Russian.
