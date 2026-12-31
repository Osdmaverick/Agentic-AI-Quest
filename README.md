# Agentic AI Quest

An interactive educational game for learning agentic AI, AI agents, tool use, planning, memory, collaboration, and responsible automation.

**Project:** TechLiberateNigeria, powered by Osdmaverick™

## Project status
Early prototype. The first milestone is a browser-based learning game that teaches agentic AI concepts through guided missions. This prototype is a simulation: it does not connect to live AI models or execute external tools.

## Learning missions
1. Meet the Agent — distinguish a conversational assistant from an agentic system.
2. Give It a Goal — define outcomes, constraints, and success criteria.
3. Equip It with Tools — understand tool selection, permissions, and tool results.
4. Coordinate a Team — explore planning, delegation, and handoffs.
5. Verify the Work — test results, handle failures, and keep a human in control.

## Run locally
No build tools or dependencies are required.
1. Clone this repository.
2. Open the project folder.
3. Open `index.html` in a modern browser.

Alternatively run `python -m http.server 8000` and visit http://localhost:8000.

## Project structure
- `index.html` — application structure
- `styles.css` — responsive visual design
- `app.js` — mission content, interactions, and progress
- `.github/copilot-instructions.md` — shared AI coding guidance
- `docs/learning-design.md` — learning goals and game design

## Framework research
We are evaluating [Game-Anything](https://github.com/HKUDS/Game-Anything) as a possible framework/reference. Before integrating or copying code or assets, review its current licence, dependencies, architecture, and attribution requirements. The initial prototype is intentionally independent while that review is pending.

## Development principles
- Reuse proven open-source capabilities when their licences permit.
- Do not copy code, assets, or branding without checking rights and attribution.
- Keep the learning experience beginner-friendly and mobile-responsive.
- Make the difference between simulated agent behaviour and real AI execution explicit.
- Require human approval for consequential actions in future real-agent exercises.

## Roadmap
- [x] Create project scaffold and first playable learning prototype
- [ ] Test the prototype on desktop and mobile
- [ ] Review Game-Anything and document a reuse decision
- [ ] Add more interactive agent-planning scenarios
- [ ] Explore optional real-model integration with safe tool permissions
- [ ] Publish a hosted demo

## Contributing
Start with the learning-design document and Copilot instructions. Keep changes small, explain educational intent, and test interactions before submitting a pull request.
