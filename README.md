<a href="https://camilbenameur.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img alt="Camil Benameur. Software engineer in Lyon, France. I build software that uses AI, and I test that it holds up." src="assets/hero-light.svg" width="100%">
  </picture>
</a>

<br>

<br>

<a href="https://github.com/camilbenameur/sandmeter"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-sandmeter-dark.svg"><img alt="sandmeter: a sandbox for coding agents, built on Linux primitives (namespaces, cgroups v2, seccomp), that measures its own escapes against gVisor. Go." src="assets/card-sandmeter-light.svg" width="49%"></picture></a>
<a href="https://github.com/camilbenameur/guarded-messaging-agent"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-guarded-messaging-agent-dark.svg"><img alt="guarded-messaging-agent: an MCP server that lets an LLM read chats and draft replies, behind a send gate and a 15-case red-team eval. Python, MCP." src="assets/card-guarded-messaging-agent-light.svg" width="49%"></picture></a>
<a href="https://github.com/camilbenameur/gatehaul"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-gatehaul-dark.svg"><img alt="gatehaul: runs a coding agent's builds and tests in your own GitHub Codespaces, as jobs that outlive the session. Go, CLI, Apache-2.0." src="assets/card-gatehaul-light.svg" width="49%"></picture></a>
<a href="https://github.com/camilbenameur/remote-devbox-skill"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-remote-devbox-skill-dark.svg"><img alt="remote-devbox: agent coding sessions on your own Linux server, still running when your laptop is off. Shell, SSH, MCP." src="assets/card-remote-devbox-skill-light.svg" width="49%"></picture></a>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img alt="Stack: Go, Python, TypeScript, React, Docker, Linux, GitHub Actions, PostgreSQL, Claude, MCP" src="assets/stack-light.svg" width="100%">
</picture>

<br>


**Contact** · [LinkedIn](https://www.linkedin.com/in/camil-benameur-14a762194) · [camilbenameur.com](https://camilbenameur.com/#contact) · [Blog](https://blog.camilbenameur.com)


### About

Software engineer in Lyon, France. Go & Python, LLM-based products: MCP, guardrails, tests.

**Projects**

- [**ragbench**](https://github.com/camilbenameur/ragbench) (Python, prototype): cited question answering over French labour law, with retrieval measured per mode. recall@10 goes from 0.65 (lexical) to 0.86 (hybrid) on a 60-question test set; 15 of 15 unanswerable questions are refused.
- [**guarded-messaging-agent**](https://github.com/camilbenameur/guarded-messaging-agent) (Python, prototype): an MCP server that lets an LLM read chats and draft replies, with every send going through a gate (human approval, allowlist, rate limit). On 4 injections that had fooled Claude Haiku 4.5, over 20 runs: 0 sends with the gate, 16 without.
- [**sandmeter**](https://github.com/camilbenameur/sandmeter) (Go, prototype): a sandbox for code run by an AI agent, built on Linux primitives and compared with gVisor. 14 of 15 escape cases blocked natively; starts in 5.7 ms against 53.6 ms under gVisor (medians). Not audited.
- Merged fix in [deepset-ai/haystack-core-integrations#4414](https://github.com/deepset-ai/haystack-core-integrations/pull/4414): pgvector filters with empty lists in `in` and `not in`.

**Links:** [camilbenameur.com](https://camilbenameur.com) · [Blog](https://blog.camilbenameur.com) · [LinkedIn](https://www.linkedin.com/in/camil-benameur-14a762194)
