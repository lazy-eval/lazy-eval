# Puneet Singh

Staff Software Engineer at Careem in Dubai. I build the data platform that lets people and AI agents use data safely: Trino, a Cube semantic layer, dbt, and the GenAI products on top.

I write about what went wrong, and what I'd do instead, at **[lazyeval.ai](https://lazyeval.ai)**.

### Read

- [Your data platform works because people compensate for it. Agents won't.](https://lazyeval.ai/writing/agent-ready-data-platform/): seven checks for whether AI agents get the same numbers and permissions as people, a four-level readiness ladder, and a working demo.
- [Your strategy is a context file now](https://lazyeval.ai/writing/your-strategy-is-a-context-file-now/): what I'd put in a repository to help coding agents know the goal, pass review and decide when to stop.
- [I computed everything except the answer](https://lazyeval.ai/writing/kanvas-post-mortem/): a post-mortem of 24 days of agent-built software. Nine lessons, in order of damage.

### Code

- [agent-identity-demo](https://github.com/lazy-eval/agent-identity-demo): the demo from the agent-ready essay. One human sign-in, a five-minute token per step for one use case, and a policy check on every Trino query, with Keycloak, OPA and a small Go token broker. MIT licence.
- [north-star-for-agents](https://github.com/lazy-eval/north-star-for-agents): a sample north star file for a data warehouse agent, and a review check that uses it. The example for the context-file essay. MIT licence.
- [agent-guards](https://github.com/lazy-eval/agent-guards): the four guards from the Kanvas post-mortem, rewritten with no dependencies and 15 tests. Python, MIT licence.

### Elsewhere

[lazyeval.ai](https://lazyeval.ai) · [LinkedIn](https://www.linkedin.com/in/lazy-eval/) · [RSS](https://lazyeval.ai/feed.xml)
