# Geetam Bhardwaj

Agentic AI full-stack engineer in Gurugram, India. I build AI agents that do real work: the agent, the MCP tools it calls, the screen where a person approves each change, and the queues, evals and tracing behind it.

[geetam.dev](https://geetam.dev) · [LinkedIn](https://www.linkedin.com/in/gb369rtl/) · gb369rtl@gmail.com

## Agent projects

Each repo has tests, a README and a RESULTS.md that says what was measured and what wasn't.

| Project | What it does | Try it |
|---|---|---|
| [Issue to PR](https://github.com/gb369rtl/issue-to-pr) | A coding agent that turns a GitHub issue into a draft pull request | [GitHub Action](https://gb369rtl.github.io/issue-to-pr/) |
| [Deep Research](https://github.com/gb369rtl/deep-research) | A research agent that checks each cited claim against its sources | [deep-research.geetam.dev](https://deep-research.geetam.dev/) |
| [Trajectory Gate](https://github.com/gb369rtl/trajectory-gate) | A CI gate that replays agent tool calls against approved runs | [trajectory-gate.geetam.dev](https://trajectory-gate.geetam.dev/) |
| [Agent Tracer](https://github.com/gb369rtl/agent-tracer) | Agent tracing with a budget check before every call | [Trace viewer](https://gb369rtl.github.io/agent-tracer/) |
| [Voice Desk](https://github.com/gb369rtl/voice-desk) | A voice support agent that goes quiet when the caller talks | [voice-desk.geetam.dev](https://voice-desk.geetam.dev/) |
| [Browser Agent](https://github.com/gb369rtl/browser-agent) | A browser agent that reports done only on evidence | [browser-agent.geetam.dev](https://browser-agent.geetam.dev/) |
| [Cited Answers](https://github.com/gb369rtl/cited-answers) | Document answers with every quote checked in code | [cited-answers.geetam.dev](https://cited-answers.geetam.dev/) |

The hosted apps share one small server, so one may show "Starting" or "busy" for up to about a minute. Voice Desk is the slowest to start.

## Work

In my current role I build an agent pipeline that reads vendor email, finds the matching approval record and proposes the update. Each step gets only the MCP tools it needs, the tools only read, and every write waits for a person to approve it. Before this I led the team building a self-hosted office suite, and earlier I built MERN apps, Elastic Stack logging and semantic search.

Python · TypeScript · LangGraph · MCP · FastAPI · NestJS · React · PostgreSQL · Redis · Docker · AWS
