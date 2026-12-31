# Learning Design

## Audience
Beginners, students, entrepreneurs and technology enthusiasts learning how agentic AI systems work.

## Learning model
Each mission presents a realistic scenario, a decision, immediate feedback and a short explanation. Correct decisions earn experience points; incorrect answers can be retried.

## Learning outcomes
Learners should be able to:
1. Explain the difference between a conversational response and a goal-directed agent loop.
2. Write a goal with constraints and measurable success criteria.
3. Match a tool to a task and inspect its output.
4. Describe roles, handoffs and coordination in a multi-agent workflow.
5. Explain why verification, least privilege and human approval matter.

## Mission map
| Mission | Concept | Practical judgement |
|---|---|---|
| Meet the Agent | Goal, model, context, tools, observation loop | Identify agentic behaviour |
| Give It a Goal | Planning and constraints | Write a bounded task |
| Equip It with Tools | Tool selection and permissions | Choose and verify a tool |
| Coordinate a Team | Delegation and orchestration | Design reliable handoffs |
| Verify the Work | Evaluation and safety | Apply human oversight |

## Simulation boundary
The initial version is a deterministic educational simulation. It does not call an LLM, browse the web, execute code, send messages or operate external tools. Any future live-agent integration must be explicitly disclosed and designed with secure credentials, limited permissions, auditability and human approval.

## Future expansions
- Branching scenarios with multiple acceptable strategies.
- A visual plan → act → observe → evaluate loop.
- Safe tool-permission challenges.
- Memory and context exercises.
- A capstone challenge where learners design an agent workflow.
- Optional real-model integration through a server-side backend, never by exposing API keys in browser code.
