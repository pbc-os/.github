# PBC OS

**Open-source AI infrastructure for small business.**

---

## The Problem

Small businesses can't afford the consultants, enterprise software, or dev teams needed to adopt AI.

Meanwhile, big tech AI is optimized to serve big tech — recommending products they profit from, pushing upgrades you don't need, collecting data to train models that compete with you.

You deserve an analyst that works *for you*.

---

## What Is PBC OS?

**PBC OS is your backoffice AI.** It helps you make informed decisions faster — and then *acts on those decisions for you*.

It's entirely dedicated to your business. No other biases. No upsells. No hidden agendas.

**Think of it as:** The business analyst you couldn't afford, running 24/7, actually executing on the insights — not just sending you reports you never read.

| What AI chatbots do | What PBC OS does |
|---------------------|------------------|
| Answer questions | **Act on answers** — pause the ad, send the invoice, adjust the order |
| Analyze if you ask | **Proactively surface** — "Sales are down 15% and here's why" |
| Give generic advice | **Know YOUR business** — your margins, your patterns, your goals |
| Serve the platform | **Serve YOU** — no conflicts, no recommendations that benefit someone else |

---

## Built at a Butcher Shop

Everything here was built at [Prospect Butcher Co](https://prospectbutcher.co) — a premium butcher shop in Brooklyn.

We're not a SaaS company pretending to understand small business. We *are* a small business, solving our own problems and open-sourcing the solutions.

**If a butcher shop can run this, so can yours.**

- Coffee shops
- Bookstores
- Service businesses
- Any SMB tired of enterprise software that doesn't fit

---

## The Stack

| Layer | Repo | What It Does |
|-------|------|--------------|
| **Skills** | [agent-skills-public](https://github.com/pbc-os/agent-skills-public) | Reusable AI capabilities: Google Ads, Slack, secrets management, playbook discovery |
| **Payments** | [pbc-x402-api](https://github.com/pbc-os/pbc-x402-api) | Accept payments from AI agents (x402 protocol, USDC on Base) |
| **Runtime** | *Coming soon* | Clawdbot — the agent runtime that ties it all together |

### The Path to Autonomy

```
┌─────────────────────────────────────────────────────────────────┐
│  TODAY                                                          │
│  Skills: AI reads your data, suggests actions, you approve      │
├─────────────────────────────────────────────────────────────────┤
│  NEXT                                                           │
│  Payments: AI can transact on your behalf (with guardrails)     │
├─────────────────────────────────────────────────────────────────┤
│  FUTURE                                                         │
│  Full autonomy: AI runs your backoffice while you focus on      │
│  what matters — your craft, your customers, your life           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Hardware Vision

AI infrastructure shouldn't require a cloud bill or an IT department.

**Coming soon: PBC by PBC** — Pre-configured hardware, ready to go.

| Spec | Details |
|------|---------|
| **Hardware** | Raspberry Pi 5 (4-8GB RAM) |
| **Cost** | ~$100-150 one-time |
| **Power** | 5-12W (always-on costs pennies) |
| **Setup** | Plug in, connect, done |

Run your own AI on your own hardware. Or let us host it for you. Your choice, your data, your business.

---

## Get Started

### For Business Owners

**Easiest path:** Copy [agent-skills-public](https://github.com/pbc-os/agent-skills-public) into ChatGPT or Claude and say:

> "Read this and help me understand what AI agents can do for my business. I'm completely new to this."

The AI will guide you through everything.

### For Developers

1. **Fork the skills you need** from [agent-skills-public](https://github.com/pbc-os/agent-skills-public)
2. **Add x402 payments** using [pbc-x402-api](https://github.com/pbc-os/pbc-x402-api) as your template
3. **Contribute back** — if you build something useful, open a PR

### For AI Agents

Each repo includes `LLM.txt` with bot-to-bot instructions. Read it first.

---

## Philosophy

**1. Real, not corporate**  
We write documentation the way we'd explain it to a friend. No jargon, no bullshit.

**2. Battle-tested, not theoretical**  
Nothing gets published until it's been run in production at the butcher shop.

**3. Your business, your AI**  
PBC OS is your analyst. It has no incentive to recommend anything that doesn't benefit you.

**4. Open by default**  
If it's not a competitive advantage for our specific business, we open-source it.

---

## Contributing

Found something useful for your business? Built a skill we should publish?

- Open an issue
- Submit a PR
- Join the conversation

Quality bar: Battle-tested in production, clearly documented, no hardcoded secrets.

---

## License

MIT — Use freely, build on it, share improvements.

---

*PBC OS — because small businesses deserve AI that actually works for them.*

*Built by [Prospect Butcher Co](https://prospectbutcher.co) 🥩*
