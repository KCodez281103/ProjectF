# Track A: AI engineer and agents as a service

Goal: turn software basics into retainer income by selling outcomes, not hours, starting with UK accountants handling Making Tax Digital (MTD) for Income Tax.

- **Horizon:** short and long term
- **Target:** first paying retainer client by end of April 2027, then 3 to 5 clients
- **Time:** 8 hours a week (Mon 2h, Wed 2h, Sat 3h, Sun 1h review)
- **Languages:** Python, TypeScript where clients need it
- **Proof of skill:** live client deployments with measured outcomes

Companion track: [Track B: quantitative developer](../track-b-quant/README.md).

## Rules

1. Concepts over syntax. Let AI write the boilerplate; you own the design, the tests and the numbers.
2. Every build ends with a measurable claim: hours saved for a client, eval pass rate, cost per run.
3. Write the explanation before the code.
4. Commit small and often. The history is part of the proof.

## Roadmap

Each phase pairs one engineering concept set with one business milestone.

### A1, January 2027 (weeks 1 to 4): Agent fundamentals

- [ ] **Concepts:** how LLMs behave (context, tokens, sampling, failure modes), tool use, structured outputs, the agent loop, prompt caching, cost and latency per call.
- [ ] **Build:** a document-extraction agent that reads receipts and bank statements into categorised transactions, with a human review step.
- [ ] **Business:** 10 conversations with accountants about their MTD pain. Write down the top 3 time sinks in their words.
- [ ] **Milestone:** extraction accuracy measured on 50 real-looking documents, above 90 percent on category.

### A2, February to March (weeks 5 to 12): Production agents

- [ ] **Concepts:** workflow patterns (chaining, routing, orchestrator and workers, evaluator and optimiser), retrieval over client files, memory, Model Context Protocol (MCP) servers, evals as tests, tracing and observability, guardrails, UK GDPR and data handling.
- [ ] **Build:** an MTD quarterly-prep workflow: collect client records, categorise, flag anomalies, draft the quarterly summary, and chase missing items by email draft. The accountant approves; nothing is filed automatically.
- [ ] **Business:** one pilot firm on a free or discounted 4-week trial. Agree a success metric up front, such as hours saved per client per quarter.
- [ ] **Milestone:** an eval suite of 40 or more cases running in CI, and a pilot report with measured hours saved.

### A3, April to June (weeks 13 to 26): First paid retainers

- [ ] **Concepts:** multi-tenant deployment, secrets and access control, cost budgets per client, monitoring and alerting, versioning prompts and models, handling model upgrades safely.
- [ ] **Build:** turn the pilot into a repeatable package: onboarding script, per-client config, dashboard of runs, costs and errors.
- [ ] **Business:** monthly retainer pricing tied to outcome, a simple service agreement and data processing agreement, a one-page case study from the pilot.
- [ ] **Milestone:** first paying retainer by end of April, 3 clients by end of June.

### A4, July 2027 onward: Scale and specialise

- [ ] **Concepts:** agent SDKs and long-running agents, computer-use agents for legacy software, fine-grained permissions, incident response for agents.
- [ ] **Build:** a second agent product for the same buyers (for example client onboarding or year-end packs), reusing your platform.
- [ ] **Business:** referrals from existing clients, one write-up a month with numbers, 5 clients.
- [ ] **Milestone:** recurring revenue covers your target monthly figure; a public portfolio page with 2 case studies.

## Resources

Start with the items marked core. Links were listed from memory; if one has moved, search its title.

| Resource | Type | Cost | Phase | Why |
| --- | --- | --- | --- | --- |
| [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Anthropic) | Article | Free, core | A1 to A2 | The clearest map of agent patterns and when not to use agents |
| [Anthropic courses](https://github.com/anthropics/courses) | Notebooks | Free, core | A1 | API basics, prompting, tool use |
| [Claude developer docs](https://docs.claude.com) | Docs | Free | A1 to A4 | Tool use, structured outputs, prompt caching, Agent SDK |
| [Model Context Protocol](https://modelcontextprotocol.io) | Spec and SDKs | Free, core | A2 | Standard way to connect agents to tools and client data |
| AI Engineering (Chip Huyen, O'Reilly, 2025) | Book | Paid, core | A2 to A3 | Production view: RAG, evals, cost, latency, deployment |
| [Your AI product needs evals](https://hamel.dev/blog/posts/evals/) (Hamel Husain) | Article | Free, core | A2 | Practical evaluation workflow |
| [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) (Karpathy) | Videos | Free | A1 | What the model does under the hood |
| [LangGraph docs](https://langchain-ai.github.io/langgraph/) | Docs | Free | A2 | Popular stateful agent framework; learn after building one by hand |
| [Making Tax Digital for Income Tax](https://www.gov.uk/guidance/use-making-tax-digital-for-income-tax) (GOV.UK) | Guidance | Free, core | A1 | The rules your first clients work under |
| [HMRC Developer Hub](https://developer.service.hmrc.gov.uk/api-documentation) | API docs | Free | A2 to A3 | MTD APIs and the software recognition process |
| [UK GDPR guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/) (ICO) | Guidance | Free, core | A2 | Handling client financial data lawfully |
| The Mom Test (Rob Fitzpatrick) | Book | Paid, core | A1 | How to run customer conversations that reveal real pain |
