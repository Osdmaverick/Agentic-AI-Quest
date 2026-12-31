# Copilot instructions — Agentic AI Quest

## Purpose
Build a beginner-friendly educational browser game teaching agentic AI through scenarios, decisions, explanations and practical challenges.

## Architecture
- Vanilla HTML, CSS and JavaScript; no framework or build dependencies in the starter.
- `index.html` is the page shell, `styles.css` owns presentation, and `app.js` owns mission content and game state.
- Keep it runnable by opening `index.html` or using a simple local static server.

## Engineering rules
- Read existing code before changing it; prefer small focused changes.
- Add dependencies only when there is a clear benefit and explain the trade-off.
- Keep the experience responsive, keyboard accessible and usable on mobile.
- Use semantic HTML, visible focus states, accessible labels and safe DOM APIs.
- Do not insert untrusted content with `innerHTML`; use `textContent` or DOM construction.
- Never add API keys, secrets or private data to client-side code.
- Clearly label simulations; do not imply the prototype is connected to a live AI agent.
- Future tool-use features must apply least privilege and human approval for consequential actions.

## Learning quality
Teach goals, planning, tool selection, observations, memory/context, orchestration, evaluation and safety. Each challenge should have a defensible best answer and useful explanation. Avoid presenting agents as infallible.

## Open-source reuse
Before reusing Game-Anything or another project, inspect its current licence, dependencies and attribution requirements. Do not copy code or assets until compatibility is confirmed. Document upstream sources and modifications.

## Before finishing
Test all mission flows and score/progress behaviour. Check desktop and mobile layouts. Report files changed, tests performed and remaining limitations.
