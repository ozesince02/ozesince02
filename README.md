### Hi, I'm Pulkit

I build backend systems that run in production, including a budgeting platform UNICEF uses for immunization planning. 2.5 years in, based in India, open to relocation.

[LinkedIn](https://www.linkedin.com/in/hashtechpulkit/) · [Email](mailto:hashtechpulkit@gmail.com) · [LeetCode](https://leetcode.com/u/ozesince02/) · [onemorefold.com](https://onemorefold.com)

**At Avalon Information Systems** I joined as a fresher, and within two years I owned two products end to end:

- **Two multi-tenant products, one live in 4+ countries**, on Django, FastAPI, Next.js and Kubernetes. They include a plan-cloning system that copies 15+ related tables in one atomic transaction.
- **Single sign-on from scratch**: OpenID Connect with signed requests, cookie sessions behind a Backend-for-Frontend, and token rotation.
- **3 shared libraries** (ticketing, email, in-app help) now used by other projects across the company.

---

### [One More Fold](https://github.com/ozesince02/onemorefold) · a habit tracker I built and run

<a href="https://onemorefold.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/onemorefold-dark.png">
    <img alt="One More Fold: a month grid of habit ticks, a goal bar for each habit, and a streak counter, styled as folded paper cards" src="assets/onemorefold-light.png">
  </picture>
</a>

Live at [onemorefold.com](https://onemorefold.com) with about 10 active users. Every tick is a fold toward a paper crane. It has accounts and sync, reminders even when the app is closed, and buddies and gangs. Row-level security on every table, and CI on every pull request. *JavaScript · Supabase · Cloudflare Workers · Three.js*

### [Prism](https://github.com/ozesince02/LLM-Gateway) · an LLM gateway

```mermaid
flowchart TD
    A([Request]) --> B[Key, rate limit and budget OK?]
    B -- no --> X[Rejected]
    B -- yes --> C[Pick a cheap or strong model]
    C --> D[Similar prompt seen before?]
    D -- yes --> E[Cached answer, $0]
    D -- no --> F[Provider A]
    F -- down or failing --> G[Provider B]
    F --> H([Answer, cost logged])
    G --> H
```

One endpoint in front of several model providers. It checks every request, sends easy prompts to a cheaper model, answers repeat questions from a semantic cache, and fails over when a provider goes down. 147 tests, zero lost updates under 50 concurrent writes, and 26 written design decisions. *FastAPI · PostgreSQL · Redis · sentence-transformers*

**Also:** a Kafka-style [log storage engine](https://github.com/ozesince02/log-storage-engine) in Java (in progress), and [agentscape](https://github.com/ozesince02/agentscape), a 3D camp where my Claude Code agents work.

---

**How I work:** I build with AI pair programming. It writes more of the code, so I spend my time on architecture, infrastructure, security and the product, and I own every line that ships.

**Stack:** Python · Django · FastAPI · Celery · PostgreSQL · Redis · Next.js · TypeScript · Kubernetes · Docker · Oracle Cloud · Cloudflare

**Learning now:** AWS, Kubernetes networking and Rust.
